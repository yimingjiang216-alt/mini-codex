# Session：一个会话在内存里长什么样

> 文件：
> - `codex-rs/core/src/session/mod.rs`（5183 行，会话门面）
> - `codex-rs/core/src/session/session.rs`（1928 行，Session 结构体定义）
> - `codex-rs/core/src/codex_thread.rs`（thread 生命周期）
> 地位：**core 里最大的模块**。一个会话所有状态的持有者。

---

## 一、Session 是什么？

你已经认识了 Thread（一次对话）和 Turn（一轮对话）。**Session 就是 Thread 在内存里跑起来的那个对象。**

```
Thread   （概念）一次对话           ← 存在硬盘上（rollout 文件 / 数据库）
Session  （运行时）对话的活体实例    ← 在内存里，持有所有状态
Turn     （动作）一轮交互            ← Session 里正在进行的事
```

**一个 Session 就像一个"员工"**：
- 有档案（配置、身份、权限）
- 有记忆（历史消息）
- 有正在进行的工作（active_turn）
- 有通信方式（事件队列）

---

## 二、Session 结构体（session.rs L58）

字段非常多，我分组解读：

### 1. 身份与通信
```rust
pub(crate) struct Session {
    pub(crate) thread_id: ThreadId,         // 我是哪个会话
    pub(crate) installation_id: String,     // 哪个安装实例
    pub(super) tx_event: Sender<Event>,     // ★ 对外发事件的通道
    pub(super) agent_status: watch::Sender<AgentStatus>,  // agent 状态广播
```
> **`Sender<Event>`**：Session 把所有发生的事变成 `Event` 发出去，
> 前端（TUI/SDK）通过接收这些事件来显示。**这就是观察者模式。**
>
> **`watch::Sender`**：tokio 的"监视通道"，只保留最新值。
> 适合"当前状态"这种"只关心最新"的数据（agent 在忙/闲）。

### 2. 核心状态
```rust
    pub(super) state: Mutex<SessionState>,           // ★ 主状态（加锁访问）
    pub(super) active_turn: Mutex<Option<ActiveTurn>>, // 正在进行的这一轮
    pub(crate) input_queue: InputQueue,               // 输入队列（排队中的消息）
```
> **`Mutex<T>`**：Rust 的互斥锁。Session 会被多个任务并发访问（你发消息、模型回数据、
> 定时器触发同时发生），共享状态必须加锁。
> **Rust 的 Mutex 自带数据，锁住才能拿到数据**——编译器保证不会"忘了解锁"。

### 3. MCP（外部工具）相关
```rust
    pub(super) mcp_refresh: McpRefresh,               // MCP 工具刷新
    pub(crate) mcp_tool_approval_metadata: ...,
    pub(super) mcp_elicitation_reviewer_handle: ...,
    pub(super) mcp_prewarm_tx: async_channel::Sender<()>,  // 预热信号
    pub(super) mcp_prewarm_task: std::sync::Mutex<Option<JoinHandle<()>>>,
```
> MCP 服务器启动慢，所以有 **prewarm（预热）** 机制：提前启动好，用的时候不用等。

### 4. 实时对话
```rust
    pub(crate) conversation: Arc<RealtimeConversationManager>,  // 语音/实时对话
    pub(crate) realtime_history: Option<Mutex<RealtimeHistoryState>>,
```

### 5. 并发控制
```rust
    /// Orders accepted settings commits and their persisted events with compaction checkpoints.
    /// Keep this separate from `state` so storage I/O does not block runtime state access.
    pub(super) thread_settings_persistence: Semaphore,
    /// Serializes rebuild/apply cycles for the running proxy
    pub(super) managed_network_proxy_refresh_lock: Semaphore,
```
> **`Semaphore`（信号量）**：控制"同时能有几个人干这件事"。
> 这里是**串行化**（只许一个）——防止并发改设置时互相踩踏。
>
> **注释的智慧**："把持久化锁和运行时状态锁**分开**，这样存硬盘的 IO 不会卡住状态访问"。
> **这是高并发编程的精华：减小锁粒度，避免 IO 持锁。**

### 6. 其他
```rust
    pub(super) features: ManagedFeatures,             // feature flags（会话期间不变）
    pub(crate) tool_policy: Arc<ToolPolicy>,          // 工具策略
    pub(super) isolation: SessionIsolation,           // 会话隔离
    pub(super) multi_agent_version: OnceLock<MultiAgentVersion>,
    pub(super) async_hook_results: Receiver<HookCompletedEvent>,  // 异步 hook 结果
    pub(crate) services: SessionServices,             // ★ 各种服务（模型客户端、DB…）
    pub(super) next_internal_sub_id: AtomicU64,       // 生成 submission ID
```
> **`OnceLock`** = 只设置一次；**`AtomicU64`** = 原子计数器（无锁并发）。
> **Rust 并发原语三件套：Mutex（互斥）、Atomic（原子）、OnceLock（单次初始化）。**

---

## 三、SessionConfiguration（session.rs L100）：会话的"档案"

```rust
pub(crate) struct SessionConfiguration {
    pub(super) provider: SharedModelProvider,      // 用哪个模型供应商
    pub(super) step_settings: Arc<StepSettings>,   // 步骤设置（模型、强度等）
    pub(super) environments: Vec<TurnEnvironmentSelection>,  // 执行环境
    pub(super) developer_instructions: Option<String>,  // 开发者指令（AGENTS.md 内容）
    pub(super) base_instructions: String,           // ★ 基础系统提示词
    pub(super) permission_profile_state: PermissionProfileState,  // 权限配置
    pub(super) codex_home: AbsolutePathBuf,         // Codex 数据目录
    pub(super) thread_name: Option<String>,         // 会话名
    pub(super) session_source: SessionSource,       // 来源：cli/vscode/exec/mcp…
    pub(super) history_mode: ThreadHistoryMode,     // 历史存储模式
    pub(super) forked_from_thread_id: Option<ThreadId>,  // 从哪个会话分叉来
    pub(super) parent_thread_id: Option<ThreadId>,  // 父会话（多智能体）
    ...
}
```

**这里能看到几个产品功能的设计**：
- **`session_source`**：Codex 记得你是从终端、VSCode、还是 exec 调用来的
- **`forked_from_thread_id`**：`codex fork` 命令的实现基础——复制一个会话
- **`parent_thread_id`**：多智能体——子 agent 知道自己的爹是谁
- **`developer_instructions`**：**就是 AGENTS.md 的内容**！你项目里的 AGENTS.md 会被读进来

---

## 四、Session 的关键方法（mod.rs）

### 创建：`spawn`（L511）

```rust
pub(crate) fn spawn(args: SessionSpawnArgs) -> BoxFuture<'static, CodexResult<(Arc<Self>, SessionIo)>> {
    Box::pin(async move {
        // ① 处理父级追踪（分布式追踪，W3C TraceContext）
        let parent_trace = match args.parent_trace { ... };
        // ② 建追踪 span
        let thread_spawn_span = info_span!("thread_spawn", ...);
        // ③ 真正创建
        Self::spawn_internal(args).instrument(thread_spawn_span).await
    })
}
```
> **`BoxFuture<'static>`**：返回一个"装箱的 future"。因为内部是异步的，
> 但 trait 里不能直接写 async fn，所以手动包一层。
>
> **`.instrument(span)`**：给这段异步代码打上追踪标记（OpenTelemetry），
> 出问题时能在监控里看到完整调用链。

`spawn_internal` 接收的 `SessionSpawnArgs` 有 **20 多个字段**——
说明创建一个会话需要准备很多东西：配置、认证、模型管理、环境、技能、插件、MCP…
**这就是"依赖注入"：所有外部依赖在创建时传进来，而不是在代码里全局 new。**

### 提交输入：`submit_turn_input`（L994）

```rust
pub(crate) async fn submit_turn_input(&self, ...) -> CodexResult<()>
```
> 你按回车后，消息最终到这里，被排入 `input_queue`，等 turn 循环处理。

### 取事件：`next_event`（L1053）

```rust
pub(crate) async fn next_event(&self) -> CodexResult<Event>
```
> **前端的主循环就是不停调这个**：取一个事件 → 显示 → 再取。
> `async` 的：没事件时会挂起等待，不耗 CPU。

### 常用方法表

| 方法 | 作用 |
|---|---|
| `submit` / `submit_with_id` | 提交一个操作 |
| `shutdown_and_wait` | 关闭会话并等待清理 |
| `agent_status` | 当前 agent 状态（忙/闲） |
| `mark_interrupted` / `is_interrupted` | 打断标记（你按了 ESC） |
| `flush_rollout` | 把内存里的对话刷到硬盘 |
| `get_total_token_usage` | 总 token 消耗 |
| `auto_compact_window_snapshot` | 自动压缩的上下文窗口状态 |
| `get_base_instructions` | 系统提示词 |
| `update_settings` | 更新会话设置 |
| `codex_home` | 数据目录 |

---

## 五、会话的输入队列（input_queue.rs）

```rust
pub(crate) input_queue: InputQueue,
```
> 你连续发好几条消息，或中途 @ 新工具，都先排队。
> **队列化是处理并发的标准手段**：把"同时到来的请求"变成"依次处理"。

---

## 六、SessionServices：会话依赖的服务集合

```rust
pub(crate) services: SessionServices,
```
里面装着：
- `model_client`：模型客户端（上篇讲的）
- `rollout_thread_trace`：对话录制
- `session_telemetry`：遥测
- `extensions`：扩展
- `auth_manager`：认证管理
- ……

> **设计模式**：把"会话用到的各种服务"打包成一个结构体，而不是散落在各处。
> 方便传递、方便测试（可以传 mock 版本）。

---

## 七、整体生命周期的代码路径

```
spawn()                                    ← 创建会话（mod.rs L511）
   ├─ 解析配置、注入依赖
   ├─ 建事件通道
   ├─ 启动 MCP 预热
   ├─ 加载历史（fork/resume 时）
   └─ 返回 Arc<Session>
        │
        ▼
submit_turn_input()  ← 你发消息（mod.rs L994）
   └─ 入队 input_queue
        │
        ▼
turn 循环（turn.rs run_turn）  ← 上上篇讲过
   └─ 处理一轮对话
        │
        ▼
next_event()  ← 前端不断取事件（mod.rs L1053）
        │
        ▼
shutdown_and_wait()  ← 关闭（mod.rs L1042）
   ├─ 刷盘 flush_rollout
   ├─ 停 MCP
   └─ 清理资源
```

---

## 读完这部分你应该能回答

1. **Thread 和 Session 什么关系？**
   → Thread 是持久化的一次对话；Session 是它在内存里运行的实例

2. **Session 怎么通知前端？**
   → 通过 `tx_event: Sender<Event>` 发事件，前端调 `next_event()` 收

3. **为什么持久化锁和状态锁要分开？**
   → 存盘 IO 慢，持锁会卡住状态访问；分开后 IO 不影响主流程

4. **AGENTS.md 的内容存在哪？**
   → `SessionConfiguration.developer_instructions`

5. **`codex fork` 是怎么实现的？**
   → 新建 Session，把 `forked_from_thread_id` 指向原会话，复制历史

---

## 阅读建议

`session/mod.rs` 有 5183 行，**不要从头读到尾**。建议：
1. 先扫 `pub(crate) fn` 的函数名（就像我上面列的表），建立地图
2. 按上面的生命周期路径，只读关键路径上的函数
3. 遇到 `services.xxx` 再去查 `SessionServices` 的定义

---

## 下一步

核心导读系列到这里就告一段落了。现在的你已经具备"地图感"。
接下来，**告诉我你想深入哪个文件**，我可以给任何文件写逐行级别的注释，比如：
- `codex_thread.rs`（thread 生命周期）
- `compact.rs`（上下文压缩）
- `apply-patch` crate（AI 改代码的底层实现）
- `tui` 的任何文件
- MCP / 插件 / 技能系统
- 或者任何一个你好奇的文件
