# 工具系统精读：模型是怎么"动手"的

> 文件：
> - `codex-rs/core/src/tools/mod.rs`（148 行，目录页）
> - `codex-rs/core/src/tools/registry.rs`（工具注册表）
> - `codex-rs/core/src/tools/router.rs`（工具调度器）
> - `codex-rs/core/src/tools/handlers/*`（各个工具的具体实现）

---

## 先建立整体印象：工具系统的三层结构

```
      模型说："我要用 shell 工具跑 cargo test"
                    │
                    ▼
   ┌───────────────────────────────────────────┐
   │  ① Router（调度器）                        │
   │  - 把模型的输出翻译成 ToolCall 结构体        │
   │  - 查注册表：这工具是谁？该怎么执行？         │
   └───────────────────┬───────────────────────┘
                       ▼
   ┌───────────────────────────────────────────┐
   │  ② Registry（注册表）                      │
   │  - 一个 HashMap：工具名 → 工具实现           │
   │  - 工具启动时在这里"登记"                    │
   └───────────────────┬───────────────────────┘
                       ▼
   ┌───────────────────────────────────────────┐
   │  ③ Handler（具体实现）                      │
   │  - shell 工具：去沙箱里跑命令                │
   │  - apply_patch 工具：改文件                  │
   │  - MCP 工具：转发给外部 MCP 服务器            │
   └───────────────────────────────────────────┘
```

**这三层是所有插件系统的通用模式**：调度 → 查表 → 执行。看懂这个，市面上 90% 的插件系统你都看得懂。

---

## 一、mod.rs：工具模块的目录页

### 模块划分（L1-L25）

```rust
mod approvals;              // 审批：危险操作要不要问用户
pub(crate) mod call_trace;  // 调用链追踪（调试用）
mod catalog_parameters;     // 工具目录参数
pub(crate) mod code_mode;   // "代码模式"相关工具
mod control_tool_analytics; // 控制类工具的遥测
pub(crate) mod context;     // 工具运行时的上下文
pub(crate) mod events;      // 工具产生的事件
mod executed_tool_calls;    // 已执行调用的记录（防重复执行）
pub(crate) mod handlers;    // ★ 各个工具的具体实现
pub(crate) mod hook_names;  // hook 名字常量
pub(crate) mod hosted_spec; // 托管工具规格（云端定义的工具）
pub(crate) mod lifecycle;   // 工具生命周期管理
pub(crate) mod parallel;    // ★ 并行执行工具
pub(crate) mod registry;    // ★ 注册表
pub(crate) mod router;      // ★ 调度器
pub(crate) mod runtimes;    // 工具运行时（apply_patch / unified_exec / zsh_fork）
pub(crate) mod sandboxing;  // 工具的沙箱包装
pub(crate) mod spec_plan;   // 工具规格的计划构建
pub(crate) mod orchestrator;// 编排器（管理工具发现/推荐）
mod user_messaging;         // 给用户发消息
```

> **小白学一招**：Rust 的 `mod.rs` 就是这个模块的"目录页"。
> `mod xxx;` = 私有子模块；`pub(crate) mod xxx;` = 整个 crate 内可见；
> `pub mod xxx;` = 对外公开。**先读 mod.rs 建立地图，再逐个深入。**

### 核心导出（L27-L36）

```rust
pub use router::ToolRouter;   // ★ 对外暴露的核心类型
pub(crate) use approvals::ApprovalContext;
pub(crate) use executed_tool_calls::ExecutedToolCalls;
```
> `ToolRouter` 是这个模块对外的"门面"。外面的人只用它，不用关心内部细节。

### 三个工具函数

**1. `flat_tool_name`（L51）—— 把命名空间工具名压平成字符串**
```rust
pub(crate) fn flat_tool_name(tool_name: &ToolName) -> Cow<'_, str> {
    if tool_name.is_default_namespace() {
        return Cow::Borrowed(tool_name.name.as_str());  // 默认空间：直接用名字
    }
    match tool_name.namespace.as_deref() {
        Some(namespace) => { /* 拼接 namespace + name */ }
        None => Cow::Borrowed(tool_name.name.as_str()),
    }
}
```
> 小白注：工具可以有命名空间（namespace），比如 MCP 工具叫 `myserver__search`。
> 老的 hook/遥测接口只认单个字符串，所以需要"压平"。
> **`Cow`** 是 Rust 的"写时复制"类型——能借用就借用（零拷贝），必须改才分配。
> 这是 Rust 性能优化的常见手法。

**2. `tool_user_shell_type`（L70）—— shell 类型转换**
> 把 `crate::shell::ShellType`（Codex 内部的 shell 类型）翻译成
> `codex_tools::ToolUserShellType`（工具 crate 认识的类型）。
> **为什么要在两个 crate 里定义两遍？** 解耦。core 不依赖 tools crate 的内部类型。

**3. `requested_tool_mode` / `effective_tool_mode`（L82 起）—— 工具模式**

```rust
pub(crate) fn requested_tool_mode(turn_context: &TurnContext, model_info: &ModelInfo) -> ToolMode {
    model_info.tool_mode.unwrap_or_else(|| {
        if turn_context.config.features.enabled(Feature::CodeModeOnly) {
            ToolMode::CodeModeOnly      // 只用代码模式
        } else if turn_context.config.features.enabled(Feature::CodeMode) {
            ToolMode::CodeMode           // 代码模式
        } else {
            ToolMode::Direct             // 直接模式（传统）
        }
    })
}
```
> 小白注：**工具模式（ToolMode）** 是个新设计。传统模式（Direct）下，
> 每个工具是独立的（shell 一个、apply_patch 一个）。
> **CodeMode** 下，工具被收进一个统一的"代码解释器"里执行，更接近 Claude 的模式。
> 这是当前 Codex 架构演进的方向，`effective_tool_mode` 还处理了"代码模式不可用时回退"。

---

## 二、registry.rs：工具注册表

### 核心数据结构（L294）

```rust
pub struct ToolRegistry {
    tools: IndexMap<ToolName, RegisteredTool>,  // 工具名 → 工具
    first_collision: Option<ToolName>,          // 第一个名字冲突
    pub(crate) tool_policy: Arc<ToolPolicy>,    // 工具策略（允许哪些工具）
}
```

> **小白知识点：`IndexMap`**
> 普通 `HashMap` 遍历顺序是随机的；`IndexMap` **保持插入顺序**。
> 工具表需要稳定顺序（传给模型时不能每次都变），所以用它。
>
> **`Arc<ToolPolicy>`**：`Arc` = 原子引用计数，多个地方共享同一份策略。
> 策略是全局一致的，不需要每个工具存一份。

### 注册工具的三种方式

```rust
// 1. 普通注册（信任的工具）
pub(crate) fn register_trusted(&mut self, runtime: Arc<dyn CoreToolRuntime>) { ... }

// 2. 指定可见性注册
pub(crate) fn register_trusted_with_exposure(&mut self, runtime, exposure: ToolExposure) { ... }

// 3. 插到最前面（优先级高）
pub(crate) fn prepend_trusted(&mut self, runtime: Arc<dyn CoreToolRuntime>) { ... }

// 4. 外部工具（插件/MCP 提供的）
pub(crate) fn register_external(&mut self, runtime: Arc<dyn CoreToolRuntime>) -> bool { ... }
```

**`register_trusted_with_exposure` 详解（L338）**
```rust
pub(crate) fn register_trusted_with_exposure(&mut self, runtime, exposure: ToolExposure) {
    let tool_name = runtime.tool_name().with_default_namespace();
    if !self.tool_policy.allows(&tool_name) {
        return;                     // ★ 策略不允许，直接不注册
    }
    match self.tools.entry(tool_name) {
        Entry::Vacant(entry) => {   // 名字没人用 → 注册成功
            entry.insert(RegisteredTool { runtime, exposure });
        }
        Entry::Occupied(entry) => { // 名字已存在 → 冲突！
            error_or_panic(format!("tool {tool_name} already registered"));
        }
    }
}
```
> **精华 1**：`tool_policy.allows(&tool_name)` 是**第一道安全闸门**。
> 配置里可以禁用某些工具，这里直接拦掉，模型根本看不到它。
>
> **精华 2**：`Entry::Vacant` / `Entry::Occupied` 是 Rust HashMap 的惯用写法，
> 一次查找同时完成"检查是否存在"和"插入"。
>
> **精华 3**：`with_default_namespace()` —— 工具名要规范化到默认命名空间。

### RegisteredTool 是什么？

从 L58-L185 的一堆方法可以看出，`RegisteredTool` 包装了工具运行时 `CoreToolRuntime`，
并附加了：
- `exposure`：可见性（对模型可见 / 只能内部调用）
- `hook` 相关：`pre_tool_use_payload`（执行前）、`post_tool_use_payload`（执行后）
- `create_diff_consumer`：实时消费工具参数的 diff（用于 UI 显示）
- `wait_until_ready`：等工具准备好（MCP 工具启动慢）

> **小白理解**：`CoreToolRuntime` 是一个 **trait（接口）**。
> 只要实现了这个接口，就能被注册成工具——不管是内置的还是插件的。
> **这就是插件系统的本质：定义一个接口，谁实现谁就是插件。**

---

## 三、router.rs：工具调度器（ToolRouter）

这是**最值得读**的一个文件，它把"模型的输出"变成"真正的动作"。

### `build_tool_call`（L248）—— 把模型输出翻译成工具调用 ★★★

```rust
pub fn build_tool_call(item: ResponseItem) -> Result<Option<ToolCall>, FunctionCallError> {
    match item {
        ResponseItem::FunctionCall { name, namespace, arguments, call_id, .. } => {
            let tool_name = ToolName::new(namespace, name).with_default_namespace();
            Ok(Some(ToolCall {
                tool_name,
                call_id,
                payload: ToolPayload::Function { arguments },
                encrypted_function_args,
            }))
        }
        ResponseItem::ToolSearchCall { call_id: Some(call_id), execution, arguments, .. }
            if execution == "client" => {
            // 工具搜索：模型想找一个合适的工具
            let arguments: SearchToolCallParams = serde_json::from_value(arguments)?;
            Ok(Some(ToolCall {
                tool_name: ToolName::plain("tool_search"),
                call_id,
                payload: ToolPayload::ToolSearch { arguments },
                ..
            }))
        }
        ResponseItem::CustomToolCall { name, namespace, input, call_id, .. } => {
            // 自定义工具（MCP 等）
            Ok(Some(ToolCall { tool_name: ToolName::new(namespace, name), .. }))
        }
        _ => Ok(None),   // 不是工具调用（是普通文字消息）
    }
}
```

> **这是理解 agent 的关键代码。** 模型返回的 `ResponseItem` 是一个枚举：
> - `FunctionCall` —— 调用内置函数工具
> - `ToolSearchCall` —— 搜索可用工具（工具太多时，模型先搜再调）
> - `CustomToolCall` —— 调用插件/MCP 工具
> - 其他 —— 普通文字，`Ok(None)`
>
> **翻译成统一的 `ToolCall`** 后，后面的执行逻辑就不用关心工具是哪来的了。
> **这是典型的"适配器模式"。**

### `dispatch_tool_call_*`（L304-L360）—— 分发执行

```rust
pub async fn dispatch_tool_call_with_code_mode_result(
    &self,
    session: Arc<Session>,
    step_context: Arc<StepContext>,
    cancellation_token: CancellationToken,    // 可取消
    tracker: SharedTurnDiffTracker,           // 追踪文件改动
    call: ToolCall,
    source: ToolCallSource,
) -> Result<AnyToolResult, FunctionCallError>
```
> 三个入口函数，最终都调 `dispatch_tool_call_with_code_mode_result_inner`：
> - 无状态版本
> - 带状态版本（`ToolCallState`，用于可中断/可恢复的调用）
>
> **参数解读**：
> - `cancellation_token`：用户可以随时取消工具执行
> - `SharedTurnDiffTracker`：这一轮 AI 改了哪些文件？UI 右侧的 diff 面板就靠它
> - `ToolCallSource`：这调用哪来的（模型主动 / hook / 用户）

### 其他实用方法

| 方法 | 作用 |
|---|---|
| `model_visible_specs` | 传给模型的工具规格（JSON Schema），模型照着这个决定怎么调 |
| `tool_supports_parallel` | 这工具能不能并行跑（比如 apply_patch 不能同时改同一文件） |
| `tool_runtime` | 按名字找工具的运行时 |
| `mcp_namespaces` | 列出所有 MCP 命名空间 |
| `requires_code_mode_worker` | 是否需要代码模式 worker |

---

## 四、handlers/：每个工具的实现

这是**最接地气**的目录，每个文件就是一个工具：

| 文件 | 工具 | 干什么 |
|---|---|---|
| `apply_patch.rs` | `apply_patch` | ★ **改文件**。AI 改代码全靠它 |
| `unified_exec.rs` | `shell` | ★ **执行命令**（统一执行接口） |
| `mcp.rs` | MCP 工具 | 转发给外部 MCP 服务器 |
| `plan.rs` | `plan` | 计划模式：AI 先说计划 |
| `request_user_input.rs` | `request_user_input` | AI 反问用户 |
| `request_permissions.rs` | `request_permissions` | 申请权限 |
| `view_image.rs` | `view_image` | 看图片 |
| `current_time.rs` | `current_time` | 当前时间 |
| `sleep.rs` | `sleep` | 等一会儿 |
| `multi_agents.rs` / `multi_agents_v2/` | 多智能体 | 生子智能体、通信 |
| `new_context_window.rs` | `new_context_window` | 开新上下文窗口 |
| `get_context_remaining.rs` | `get_context_remaining` | 查剩多少上下文 |
| `wait_for_environment.rs` | `wait_for_environment` | 等环境就绪 |
| `tool_search.rs` | `tool_search` | 搜可用工具 |
| `mcp_resource/` | MCP 资源 | 读 MCP 资源（类文件对象） |

> **建议阅读顺序**：先读 `unified_exec.rs`（最常用）→ `apply_patch.rs`（最有趣）
> → `request_user_input.rs`（最简单）→ 其他。

### apply_patch 的伴侣：`apply-patch` crate

`apply_patch.rs` 负责跟模型对接（接收参数、返回结果），
真正"解析 diff 并写文件"的逻辑在独立的 **`codex-rs/apply-patch/`** crate 里。
拆开是因为这块逻辑复杂且纯粹，单独测试更方便。

AI 输出的格式大致是：
```
*** Begin Patch
*** Update File: src/main.rs
@@ ... @@
-old line
+new line
*** End Patch
```
`apply-patch` crate 负责解析这种格式，精确定位文件位置，应用修改。

---

## 读完这部分你应该能回答

1. **模型想跑命令时，数据流是什么样的？**
   → 模型输出 `ResponseItem::LocalShellCall` → `build_tool_call` 翻译成 `ToolCall`
   → `dispatch_tool_call_*` → 查 registry → 调 handler → 在沙箱里执行

2. **工具是怎么"注册"的？**
   → 启动时各处调 `registry.add(handler)`，存进 `IndexMap<ToolName, RegisteredTool>`

3. **插件提供的工具为什么能和内置工具一起用？**
   → 都实现了 `CoreToolRuntime` trait，`register_external` 注册进同一张表

4. **为什么有些工具模型看不见？**
   → `tool_policy.allows()` 拦截 + `ToolExposure` 控制可见性

---

## 动手实验

1. 在 `registry.rs` 的 `register_trusted_with_exposure` 里打印工具名，
   启动一次 Codex 看注册了多少工具、都是啥
2. 在 `build_tool_call` 里打印收到的 `ResponseItem`，看模型实际输出什么
3. 自己写一个"hello world"工具：实现 `CoreToolRuntime` trait，注册进去

---

下一篇：`04_安全机制_safety_sandbox.md`
