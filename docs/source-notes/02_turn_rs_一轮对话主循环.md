# turn.rs 逐段精读：一轮对话是怎么跑起来的

> 文件：`codex-rs/core/src/session/turn.rs`（3169 行）
> 地位：**整个 Codex 最核心的文件**。你看的这一行字、AI 改的每一行代码，都经过这里。
> 建议配合源码一起看，行号对得上当前 main 分支。

---

## 这个文件到底干什么的？

一句话：**它实现"一轮对话"的完整过程。**

你发一句话 → 拼请求 → 发给模型 → 模型流式返回 → 如果模型要用工具就执行工具 → 把结果喂回模型 → 再来一轮……直到模型说出最终答案。

这就是 **agent loop（智能体循环）**，所有 coding agent 的心脏。

---

## 全局地图：文件里的主要函数

先别急着看代码，记住这几个函数的名字和分工：

| 函数 | 行号 | 干什么 |
|---|---|---|
| **`run_turn`** | L163 | **总指挥**。一轮对话从这开始，串起所有步骤 |
| `run_hooks_and_record_inputs` | L846 | 跑事件钩子，把你的输入存档 |
| `turn_user_input` | L896 | 从输入里提取纯文本 |
| `required_mcp_servers_for_input` | L910 | 看你输入里 @ 了哪些 MCP 服务器 |
| `build_skills_and_plugins` | L1012 | 根据输入装配要注入的技能/插件提示词 |
| `build_prompt` | L1563 | **拼提示词**（system prompt + 历史 + 新输入） |
| `run_pre_sampling_compact` | L1278 | 发请求前，上下文太长就先压缩 |
| `run_auto_compact` | L1451 | 自动压缩 |
| **`try_run_sampling_request`** | L2499 | **★★★ 真正的主循环**：收模型流 → 分发工具 |
| `drain_in_flight` | L2446 | 等所有并行工具执行完 |
| `build_prompt` / `built_tools` | L1563/L1774 | 给主循环准备的"弹药" |

三个辅助结构体（L1885-L1955）：
- `PlanModeStreamState` —— "计划模式"下的流式状态
- `AssistantMessageStreamParsers` —— 解析 AI 正在输出的文字（markdown 分段）
- `ProposedPlanItemState` —— AI 提出的"计划"的状态

---

## run_turn（L163）：总指挥的 10 个步骤

这是整段代码的骨架。我把它翻译成人话：

```
run_turn(会话, 上下文, 用户输入, ...) {

  ① 守护者检查            ← 行为安全审查（guardian）
  ② 收 hook 结果          ← 上轮异步钩子跑完没？收回来
  ③ 建模型客户端会话       ← 准备跟模型服务器说话的通道
  ④ 预压缩                ← 上下文太长？先压缩（run_pre_sampling_compact）
  ⑤ 解析 @ 提及           ← 你输入里 @ 了哪些工具/MCP/插件？
  ⑥ 捕获 step 上下文      ← 把当前世界的状态拍个快照（文件、环境、配置）
  ⑦ 构建 skills/plugins   ← 该注入哪些技能提示词？
  ⑧ 构建 prompt           ← 拼出最终发给模型的提示词（build_prompt）
  ⑨ 构建工具表            ← 这一轮模型能用哪些工具？（built_tools）
  ⑩ 进入主循环             ← try_run_sampling_request
}
```

### 关键代码片段解读

**第 1 步：守护者检查（L195-L197）**
```rust
if crate::guardian::is_basic_session_source(&turn_context.session_source) {
    crate::guardian::check_pending_guardian_input(&sess, &turn_context).await?;
}
```
> 小白注：`guardian`（守护者）是一个安全审查机制。不是所有会话都启用——
> `is_basic_session_source` 判断这是不是"基础来源"（本地直接跑的会话）。
> 云端、MCP 触发的会话可能不需要。**这是"选择性启用的安全层"。**

**第 2 步：收 hook 结果（L200）**
```rust
drain_async_hook_results(&sess, &turn_context, /*before_user_prompt*/ true).await;
```
> 小白注：hook 是"事件钩子"——比如"用户发消息前，先跑一段自定义脚本"。
> 钩子可能是异步的（要跑一会儿），上轮轮子跑完的钩子结果，这轮开头收回来。
> `before_user_prompt = true` 表示"在用户消息正式记录之前"收。

**第 3 步：模型客户端（L205-L206）**
```rust
let mut client_session =
    prewarmed_client_session.unwrap_or_else(|| sess.services.model_client.new_session());
```
> 小白注：`prewarmed` = "预热好的"。为了快，Codex 会提前建好连接（预热），
> 没有预热连接就现场新建一个。**这是性能优化，不是重点。**

**第 4 步：预压缩（L209 起）**
```rust
if let Err(err) = run_pre_sampling_compact(&sess, &turn_context, &mut client_session, &cancellation_token).await {
    // ...一堆错误处理
}
```
> 小白注：模型记忆（context window）有限。对话太长就得**压缩（compact）**——
> 把旧消息总结成摘要，腾出空间。注意这里在**发请求之前**压缩，叫"预压缩"。
>
> **错误处理细节**：压缩失败时，用户输入还没存档，所以先调
> `run_hooks_and_record_inputs` 把输入存下来，**不能把用户的话弄丢了**。
> 这是工业级代码的严谨之处。第一遍读可以跳过所有 `if let Err` 分支。

**第 6 步：拍快照（L263 起）**
```rust
let first_step_context = sess.capture_step_context_with_required_mcp_servers(...).await
```
> 小白注：`StepContext`（步骤上下文）= **这一刻世界的完整状态快照**：
> 当前目录、环境变量、配置、可用工具、模型设置……
> 拍快照的目的：一轮对话里世界可能变（你切了目录），但模型看到的世界要一致。

**第 7 步：世界状态 + diff 根（L288 起）**
```rust
let (world_state, display_roots) = tokio::join!(
    sess.record_context_updates_and_set_reference_context_item(...),
    async { /* 算 diff 显示根目录 */ }
);
```
> 小白注：`tokio::join!` = **同时干两件事，都等完**。Rust 异步里很常见。
> - `world_state`：记录这次上下文更新，设一个"参考上下文项"
> - `display_roots`：算"等会儿显示文件改动 diff 时，以哪些目录为根"
> `CwdRelativeTurnDiffs` 是个 feature flag（实验开关），开了就用当前目录作根。

---

## build_prompt（L1563）：提示词是怎么拼的

```rust
pub(crate) fn build_prompt(
    sess: &Session,
    step_context: &StepContext,
    tools: &[ToolEntry],
    user_input: &[UserInput],
    injection_items: Vec<ContextualUserFragment>,
    ...
) -> CodexResult<Prompt>
```

发给模型的不是你那句话，而是一个**大包裹**，里面有：

```
Prompt = {
    系统提示词 (system prompt)      ← "你是一个 coding agent，规则如下……"
    + 历史消息 (history)            ← 之前聊过的（从 rollout/thread-store 读）
    + 技能/插件注入 (injections)    ← @ 的技能、激活的插件的说明
    + 工具定义 (tools)              ← 这轮你能用哪些工具、参数格式
    + 用户新输入 (user_input)       ← 你刚才说的话
}
```

> **小白重点**：`Prompt` 结构体定义在 `client_common.rs` 里。看到不熟悉的结构体，
> 一定去追它的定义，这是读 Rust 代码的基本功。

---

## try_run_sampling_request（L2499）：真正的主循环 ★★★

这是**整个文件、乃至整个项目**最值得读的 600 行。结构是：

```
try_run_sampling_request(...) {
    // ---- 准备阶段 ----
    记录遥测标签 (feedback_tags!)
    建推理追踪上下文 (inference_trace)
    开始计时 (begin_sampling)
    算推理强度 (reasoning_effort)

    // ---- 发请求 ----
    let stream = client_session.stream(prompt, ...);   // ← 流式连接建立
    //  ↑ 注意 .or_cancel(&preempt).or_cancel(&cancellation_token)
    //    = "可以被抢占/取消"，用户按 ESC 能打断

    // ---- 主循环 ----
    loop {
        let event = stream.next().await;   // ← 从流里取一个事件

        match event {
            ResponseEvent::Created        => 记下 response_id,
            ResponseEvent::OutputItemDone => 一个输出项完成了！
                ↓
                是工具调用吗？
                  ├─ 是 → 交给 ToolRouter 执行 → 执行完 needs_follow_up = true
                  └─ 否 → 渲染成文字显示给用户
            ...
        }
    }

    // ---- 收尾 ----
    drain_in_flight(...)   // 等并行的工具都跑完
    返回 SamplingRequestResult { needs_follow_up, last_agent_message }
}
```

### 逐句解读关键片段

**取消机制（L2577-L2588）**
```rust
let stream = client_session
    .stream(prompt, &model_info, ...)
    .or_cancel(&preempt)          // 被新输入抢占（ steering，改主意）
    .or_cancel(&cancellation_token) // 被 ESC 打断
    .await?;
```
> 小白注：`.or_cancel(x)` 是 codex 自己的扩展（在 `async-utils` crate），
> 给任何 Future 加上"可以被取消"的能力。**这就是你按 ESC 能让 AI 停下来的原理。**

**两种"取消"的区别：**
```rust
if cancellation_token.is_cancelled() {
    return Err(CodexErr::TurnAborted);   // 用户 ESC：这轮彻底不干了
}
if preempt.is_cancelled() {
    drop(stream);
    client_session.drop_connection();
    return Ok(SamplingRequestResult { needs_follow_up: true, .. });  // 抢占：回头再继续
}
```
> **精华**：`preempt`（抢占）和你中途改主意有关——你发新消息时，
> 正在跑的这轮会被"抢占"，但它的结果会被接续到下一轮（`needs_follow_up: true`）。
> 这是 Codex 做得比较精细的地方，初学者理解到"有两种中断"就够了。

**主循环骨架（L2638 起）**
```rust
let outcome: CodexResult<SamplingRequestResult> = loop {
    let event = stream.next().await;      // 阻塞等下一个流事件
    // ...取消检查...
    match event {
        ResponseEvent::Created { response_id } => { ... }
        ResponseEvent::OutputItemDone(mut item) => {
            // ★ 一个输出项完成了。它可能是：
            //   - 一段 AI 的文字回答
            //   - 一个工具调用（shell / apply_patch / MCP...）
            //   - 一个推理（reasoning）摘要
            assign_missing_streamed_response_item_id(&mut item, ...);
            // ...按类型分发...
        }
        // ... 其他事件类型 ...
    }
};
```

**输出项类型（L2674 起）—— 这是理解 agent loop 的关键**
```rust
let call_id = match &item {
    ResponseItem::FunctionCall { call_id, .. }       // 自定义函数工具
    | ResponseItem::CustomToolCall { call_id, .. } => ...
    ResponseItem::ToolSearchCall { call_id, .. }      // 工具搜索
    | ResponseItem::LocalShellCall { call_id, .. } => ...  // 本地 shell
    ResponseItem::WebSearchCall { id, .. }            // 网络搜索
    | ResponseItem::ImageGenerationCall { id, .. } => ...  // 图像生成
    _ => None,
};
```
> 小白注：**模型不是"直接执行命令"，而是"输出一个结构化的工具调用请求"**。
> 比如模型想跑 `cargo test`，它不会在文字里写命令，而是返回：
> ```
> LocalShellCall { command: "cargo test", call_id: "call_123" }
> ```
> Codex 收到这个，去查注册表找到对应 handler 真正执行。
> **这个"模型只输出意图、由宿主执行"的设计，是所有 agent 的安全根基。**

---

## PlanModeStreamState / AssistantMessageStreamParsers（L1885-L1955）

三个小结构体，解决"流式输出"的问题：

- **`AssistantMessageStreamParsers`**：AI 的回答是一个字一个字流式来的，
  markdown 要边收边解析（代码块、列表），这个结构体管理每个 item 的解析器。
  ```rust
  fn parser_mut(&mut self, item_id: &str) -> &mut AssistantTextStreamParser  // 拿/建解析器
  fn drain_finished(&mut self) -> Vec<(String, ParsedAssistantTextDelta)>    // 取解析完的
  ```

- **`ProposedPlanItemState`**：计划模式下，AI 先输出"我打算这么干"（plan），
  等用户批准了才真干。这个结构体追踪 plan 的状态。
  ```rust
  async fn start(...)        // plan 开始
  async fn push_delta(...)   // 追加一个片段
  async fn complete_with_text(...)  // 完成
  ```

> 小白注：**计划模式（Plan Mode）** = AI 先出方案、你点头了它才动手。
> 对应你配置里的 `mode = "plan"`。这个设计是为了安全。

---

## drain_in_flight（L2446）：等并行的子弹飞完

```rust
async fn drain_in_flight(...)
```
> 小白注：工具可以**并行执行**（`FuturesOrdered` 是"保持顺序的并发任务队列"）。
> 一轮结束前，必须等所有在飞的工具调用都落地，否则会丢结果。

---

##读完这个文件你应该能回答

1. **用户按回车后，代码的第一站是哪？** → `run_turn`
2. **AI 是怎么"执行命令"的？** → 它输出 `LocalShellCall` 结构体，由 `ToolRouter` 查注册表执行
3. **上下文超了怎么办？** → `run_pre_sampling_compact` / `run_auto_compact` 压缩
4. **用户按 ESC 为什么能打断？** → `cancellation_token` + `.or_cancel()`
5. **AI 回答为什么能一个字一个字显示？** → SSE 流 + `AssistantMessageStreamParsers`

---

## 建议的动手实验

1. 在 `run_turn` 第一行打个断点/加 `println!("turn start")`，看它被调几次
2. 在 `OutputItemDone` 分支里打印 `item` 的类型，观察模型一轮里调了几个工具
3. 把 `build_prompt` 的结果打印出来，看真实的 system prompt 长啥样（**超有收获**）

---

下一篇：`03_tools_router_rs_工具调度.md`
