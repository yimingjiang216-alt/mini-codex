# client.rs：怎么跟模型服务器说话

> 文件：`codex-rs/core/src/client.rs`（2945 行）
> 地位：**Codex 与大模型之间的通信官**。所有发往 OpenAI 服务器的请求都从这里走。

---

## 这个文件管什么？

你发一句话给 Codex，Codex 不是直接 HTTP POST 一次就完了。真实情况复杂得多：

```
你的话 → 拼 prompt → 建连接 → 发请求 → 收流式响应 → 中途可能要重试
                                    ↑                  │
                                    └──── 工具结果，再发一次（复用连接）
```

`client.rs` 就是管这个的。核心是两个结构体：**`ModelClient`** 和 **`ModelClientSession`**。

---

## 一、两个核心结构体

### `ModelClient`（L265）：长生命周期的客户端

```rust
pub struct ModelClient {
    state: Arc<ModelClientState>,       // 共享状态
    agent_identity_policy: AgentIdentityAuthPolicy,  // agent 身份认证策略
    prompt_cache_key_override: Option<String>,       // 提示词缓存键（复用缓存省钱）
    codex_responses_headers: Option<Arc<CodexResponsesHeaders>>,
    event_sender: Option<Sender<ProtocolEvent>>,     // 发事件给前端
    http_client_factory: HttpClientFactory,          // 造 HTTP 连接的工厂
    restored_history: bool,
    request_contributors: Vec<Arc<dyn ModelRequestContributor>>,  // 请求扩展点
    executed_tool_calls: Option<ExecutedToolCalls>,  // 已执行的工具调用记录
}
```
> **生命周期**：`ModelClient` 活很久（一个 thread 期间都在）。
> 它是**工厂 + 配置容器**，不直接持有连接。

### `ModelClientSession`（L290）：一轮对话一个 ★

```rust
pub struct ModelClientSession {
    client: ModelClient,
    websocket_session: WebsocketSession,     // WebSocket 连接（懒加载，可复用）
    turn_state: Arc<OnceLock<String>>,       // ★ 会话粘性路由令牌
}
```

**它的文档注释特别值得读**（我翻译并解读）：

> "一个 turn（一轮对话）范围的一次流式会话。
> 它**懒加载**地建立 WebSocket 连接，并在**一轮内复用**。
> 还缓存了每轮的状态：
> - **上一次完整请求**：这样后续请求可以判断"这次是不是上次的增量扩展"，
>   是的话只发增量数据（省流量）
> - **`x-codex-turn-state` 粘性路由令牌**：同一轮的所有请求都要带上
>
> **每个 Codex turn 要建一个新的 ModelClientSession。**
> 跨轮复用会把上轮的路由令牌发到下一轮，**违反客户端/服务端契约，会导致路由 bug**。"

**这里的工程精华**（画线考试）：

1. **连接复用**：一轮对话里可能要发好几次请求（模型调工具 → 结果回来 → 再问模型）。
   每次都新建连接很慢，所以复用 WebSocket。

2. **粘性路由（sticky routing）**：服务器给你一个令牌，你每次请求都带着，
   服务器就能把你的请求路由到同一台机器（那台机器有你这轮的缓存，更快）。
   **这是分布式系统常见优化。**

3. **`OnceLock`**：Rust 的"只设置一次"的同步原语。
   令牌第一次从响应头拿到后就锁住，之后只读。**线程安全且零开销。**

4. **明确的生命周期边界**：注释明确警告"别跨轮复用"。
   **好代码的注释是在阻止未来的 bug。**

---

## 二、关键函数表

| 函数 | 行号 | 干什么 |
|---|---|---|
| `new` | L478 | 创建客户端（注入各种依赖） |
| `new_session` | L603 | ★ 为一轮对话创建 session |
| `summarize_memories` | L727 | 让模型总结记忆 |
| `force_http_fallback` | L648 | WebSocket 不行就降级成 HTTP |
| `create_realtime_call_with_headers` | L669 | 建实时语音连接 |
| `prompt_cache_key` | L575 | 算缓存键（命中缓存省钱省时） |
| `responses_session_id` | L591 | 会话 ID |
| `build_subagent_headers` | L779 | 子 agent 请求头 |
| `generate_attestation_header_for` | L832 | 生成证明头（安全审计） |

### 复用判定的精妙之处（L337）

```rust
// 这段注释本身就是教材：
// This is intentionally not a `PartialEq` implementation: request equality includes
// `input` and `client_metadata`, while websocket reuse compares input and late
// tool-result metadata separately.
// ... Keep the destructuring exhaustive so new request fields require an explicit
// reuse decision.
fn responses_request_properties_match(previous: &ResponsesApiRequest, current: &ResponsesApiRequest) -> bool {
    let ResponsesApiRequest {
        model: previous_model,
        instructions: previous_instructions,
        input: _,      // ← 故意忽略：输入单独比较
        ...
    } = previous;
```

**学三件事**：
1. **不自动 derive PartialEq**，而是手写匹配逻辑 —— 因为"相等"和"能复用"是两码事
2. **解构时写全所有字段**（不用 `..`），这样**将来加新字段时编译器逼着你做复用决策**
   → **用类型系统强制安全**，这是 Rust 的精髓
3. **注释说明意图**：为什么这里不简单比较

---

## 三、连接的生命周期

```
new_session()
    │
    ▼ （第一次发请求时）
stream()  ──→ 有缓存的 WebSocket 连接？
                ├── 有 → 复用（快）
                └── 没有 → 建新的
                            ├── WebSocket（首选，双向流）
                            └── 失败 → force_http_fallback → HTTP/SSE
    │
    ▼ （流式收响应）
一边收一边 parse → 发 EventMsg 给前端
    │
    ▼ （一轮结束）
连接留着，下个请求继续用
    │
    ▼ （新的一轮）
新建 ModelClientSession，旧令牌作废
```

---

## 四、相关的辅助 crate

| crate | 作用 |
|---|---|
| `http-client` | 底层 HTTP/WebSocket 客户端，连接池管理 |
| `responses-api-proxy` | 调试用的代理，能看到实际发的请求 |
| `model-provider` | 不同供应商的接入（OpenAI/Ollama/LMStudio/Bedrock） |
| `backend-client` | 后端服务客户端 |
| `codex-api` | Responses API 的封装 |

**`model_request.rs`（只有 51 行）**：
```rust
pub(crate) fn prepare(...)        // 请求预处理
pub(crate) fn intercept_stream(...) // 流拦截（调试/改写用）
```
> 小文件不代表不重要——它是请求发出前的最后一道加工。

---

## 读完这部分你应该能回答

1. **一轮对话里，发给模型的请求只有一次吗？**
   → 不是。模型调工具 → 工具结果回来 → 再问模型，是多次请求，**复用同一连接**。

2. **为什么用 WebSocket 而不是 HTTP？**
   → 双向流，服务器可以主动推数据，且能复用连接，省去反复握手。

3. **`x-codex-turn-state` 是什么？**
   → 粘性路由令牌。同一轮的所有请求都带上，服务器路由到同一台机器（有缓存）。

4. **为什么禁止跨轮复用 session？**
   → 会把上轮的路由令牌带到下轮，违反服务端契约，导致路由 bug。

---

下一篇：`08_session_会话管理.md`（session/mod.rs、codex_thread.rs）
