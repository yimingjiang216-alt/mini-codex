# protocol crate：全项目的"词汇表"

> 文件：`codex-rs/protocol/src/lib.rs` + `protocol/src/protocol.rs` + 同目录各文件
> 地位：**所有模块交流的"普通话"**。定义了到处传的数据类型。
> 读代码顺序：先把这个 crate 的类型名混个脸熟，后面看哪都不慌。

---

## 为什么 protocol 单独是一个 crate？

想象一个公司：**core** 是生产部，**tui** 是前台，**app-server** 是客服。
它们要互相传消息，就得先说好"消息长什么样"。

如果数据类型定义在 core 里，tui 就得依赖 core（把整个大脑依赖进来）。
把类型抽出来放 `protocol`，**大家都只依赖这个轻量级词典，不依赖彼此**。

这是软件工程里最重要的设计原则之一：**依赖倒置 / 共享内核模式**。

```
     tui  ────依赖────┐
                      ├──→  protocol（轻量，只含数据类型）
     core ────依赖────┘
     app-server ──────┘
```

---

## lib.rs：模块地图

```rust
// 账号与认证
pub mod account;        pub mod auth;
// 标识符
pub use session_id::SessionId;     // 会话 ID
pub use thread_id::ThreadId;       // 线程 ID
pub use thread_id::RolloutId;      // 回放 ID
pub use response_item_id::ResponseItemId;  // 响应项 ID
// 工具
pub use tool_name::ToolName;       // 工具名（带命名空间）
pub mod tools → 在别处;  pub mod mcp;  pub mod dynamic_tools;
// 权限与安全
pub mod approvals;     pub mod permissions;   pub mod sandbox;
pub mod security_risk;  pub mod network_policy;
// 模型与配置
pub mod models;        pub mod openai_models;  pub mod config_types;
// 消息与事件（★ 核心）
pub mod protocol;      pub mod items;          pub mod turn_input;
pub mod user_input;    pub mod exec_output;    pub mod plan_tool;
// 其他
pub mod error;   pub mod environment;   pub mod realtime;
pub mod request_user_input;   pub mod request_permissions;
pub mod review_format;  pub mod shell_environment;  pub mod capabilities;
pub mod memory_citation;  pub mod mcp_policy;  pub mod mcp_approval_meta;
pub mod local_media;  pub mod num_format;  pub mod parse_command;
```

**最该先认识的五个类型**：
1. `ThreadId` —— 一次会话的唯一标识
2. `ToolName` —— 工具名（`namespace + name`）
3. `EventMsg` —— **所有事件的大集合**（下面详讲）
4. `TurnInput` —— 一轮对话的输入
5. `AskForApproval` —— 审批策略

---

## EventMsg（protocol.rs L1358）：整个系统的事件大全 ★★★

`EventMsg` 是一个**巨大的枚举**，列举了系统能产生的**所有事件**。
它是 core → 外界（TUI/app-server/SDK）通信的**统一语言**。

我按功能分组帮你整理（原顺序略有打乱，方便理解）：

### 1. 对话生命周期
| 事件 | 什么时候发 |
|---|---|
| `TurnStarted` | 一轮对话开始（旧名叫 `task_started`，注意 `#[serde(rename...)]`） |
| `TurnComplete` | 一轮对话完成 |
| `TurnAborted` | 一轮对话被中止（你按了 ESC） |
| `ShutdownComplete` | agent 要关了 |
| `TokenCount` | token 用量更新（界面右下角那个统计） |
| `ContextCompacted` | 上下文被压缩了 |
| `ThreadRolledBack` | 回滚（旧的，只用于回放） |

> **小白知识点**：
> ```rust
> #[serde(rename = "task_started", alias = "turn_started")]
> TurnStarted(TurnStartedEvent),
> ```
> `rename` = 序列化成 JSON 时用旧名（向后兼容）；`alias` = 反序列化时也认新名。
> **这是"平滑迁移"的经典手法**：老客户端还收得到老名字，新客户端两个名字都认。

### 2. 消息内容
| 事件 | 说明 |
|---|---|
| `AgentMessage` | AI 的完整一条消息 |
| `AgentMessageContentDelta` | **AI 的消息流式片段**（打字机效果） |
| `UserMessage` | 用户发的消息（也广播给前端） |
| `AgentReasoning` / `AgentReasoningRawContent` | AI 的推理过程 / 原始思维链 |
| `ReasoningContentDelta` | 推理的流式片段 |
| `PlanDelta` / `PlanUpdate` | 计划模式：计划更新 |

### 3. 命令执行（你看着 AI 跑命令的那些画面）
| 事件 | 说明 |
|---|---|
| `ExecCommandBegin` | 要执行命令了（界面显示命令） |
| `ExecCommandOutputDelta` | 命令输出的流式片段（实时滚动） |
| `TerminalInteraction` | 终端交互（往命令 stdin 输入了内容） |
| `ExecCommandEnd` | 命令跑完了 |
| `ExecApprovalRequest` | **问你：这条命令能跑吗？** |

### 4. 补丁（改代码）
| 事件 | 说明 |
|---|---|
| `PatchApplyBegin` | 要改文件了 |
| `PatchApplyUpdated` | 改动的最新 diff（右侧面板实时更新） |
| `PatchApplyEnd` | 改完了 |
| `ApplyPatchApprovalRequest` | **问你：能改这些文件吗？** |
| `TurnDiff` | 这轮总共改了啥 |

### 5. 工具与外部能力
| 事件 | 说明 |
|---|---|
| `McpToolCallBegin` / `End` | MCP 工具调用 |
| `WebSearchBegin` / `End` | 网络搜索 |
| `ImageGenerationBegin` / `End` | 图像生成 |
| `ViewImageToolCall` | AI 看了一张图片 |
| `McpStartupUpdate` / `Complete` | MCP 服务器启动进度 |
| `DynamicToolCallRequest` / `Response` | 动态工具（工具发现） |

### 6. 用户交互（AI 反问你）
| 事件 | 说明 |
|---|---|
| `RequestUserInput` | AI 想问你问题 |
| `RequestPermissions` | 申请权限 |
| `ElicitationRequest` | elicitation（结构化问答） |
| `ExecApprovalRequest` / `ApplyPatchApprovalRequest` | 审批请求 |

### 7. 实时语音
| 事件 | 说明 |
|---|---|
| `RealtimeConversationStarted` / `Closed` | 语音会话开始/结束 |
| `RealtimeConversationRealtime` | 实时音频流 |
| `RealtimeConversationSdp` | WebRTC 信令 |
| `RealtimeTranscriptDelta` / `Done` | 语音转写 |
| `RealtimeConversationListVoicesResponse` | 支持的音色列表 |

### 8. 多智能体协作（Collab）
| 事件 | 说明 |
|---|---|
| `CollabAgentSpawnBegin` / `End` | 生子 agent |
| `CollabAgentInteractionBegin` / `End` | 跟子 agent 交互 |
| `CollabWaitingBegin` / `End` | 等子 agent |
| `CollabCloseBegin` / `End` | 关子 agent |
| `CollabResumeBegin` / `End` | 恢复子 agent |
| `SubAgentActivity` | v2 子 agent 活动 |

### 9. 系统/安全
| 事件 | 说明 |
|---|---|
| `Error` / `Warning` | 错误/警告 |
| `StreamError` | 模型流断了（会自动重试） |
| `GuardianAssessment` | 守护者审查结果 |
| `GuardianWarning` | 守护者发的警告 |
| `SafetyBuffering` | 输出被安全审查拦住，等结果 |
| `AuthRecoveryStarted` / `Completed` | 登录态恢复 |
| `ModelReroute` | 模型被换路由了（比如降级） |
| `ModelVerification` | 需要额外账号验证 |
| `TurnModerationMetadata` | 内容审核元数据 |
| `DeprecationNotice` | 用了快废弃的功能 |

### 10. 钩子与基础设施
| 事件 | 说明 |
|---|---|
| `HookStarted` / `HookCompleted` | 自定义钩子执行 |
| `SessionConfigured` | 配置已应用 |
| `EnvironmentConnected` / `Disconnected` | 执行环境连上/断了 |
| `ThreadGoalUpdated` | 长期目标更新 |
| `ThreadQueueChanged` | 消息队列变化 |
| `ThreadSettingsApplied` | 线程设置已应用 |
| `ItemStarted` / `ItemCompleted` | 通用项生命周期 |
| `RawResponseItem` / `RawResponseCompleted` | 原始模型响应 |
| `EnteredReviewMode` / `ExitedReviewMode` | 进入/退出审查模式 |

---

## 为什么要看这个枚举？（学习价值）

1. **它是产品功能的完整清单**。看完你就知道 Codex 能干嘛。
2. **它是理解"事件驱动架构"的最好教材**。
   系统各部分不直接互相调用，而是**发事件**，订阅者各自处理。
   这是高并发、可扩展系统的通用设计。
3. **所有前端（TUI/IDE/桌面 App）都是这套事件的消费者**。
   你做二次开发，就是"订阅这些事件，做自己的展示"。

**事件流的抽象**：`Event` 结构体（L1340）
```rust
pub struct Event {
    pub session_id: SessionId,   // 哪个会话
    pub id: u32,                 // 事件序号（单调递增）
    pub timestamp: ...           // 时间
    pub msg: EventMsg,           // ★ 具体内容
}
```
> `id: u32` 单调递增 —— 前端可以按序号重放、断线重连补齐丢失的事件。
> **流式系统设计的标准操作。**

---

## 其他高频类型速查

| 类型 | 在哪 | 是什么 |
|---|---|---|
| `TurnInput` | `turn_input.rs` | 一轮对话的输入（文本/图片/控制信号） |
| `UserInput` | `user_input.rs` | 用户输入的规范化形式 |
| `AskForApproval` | `protocol.rs` L986 | 审批策略枚举 |
| `SandboxPolicy` | `protocol.rs` L1072 | 沙箱策略 |
| `NetworkAccess` | `protocol.rs` L1056 | 网络访问策略 |
| `WritableRoot` | `protocol.rs` L1128 | 可写根目录 |
| `Op` | `protocol.rs` L590 | 操作枚举（编辑文件等） |
| `ResponseItem` | `models/` | 模型响应的一项（消息/工具调用/推理…） |
| `ExecToolCallOutput` | `exec_output.rs` | 命令执行输出 |
| `ToolName` | `tool_name.rs` | 工具名（namespace + name） |

---

## 读完这部分你应该能回答

1. **为什么 protocol 要单独抽出来？**
   → 让 tui/app-server/sdk 只依赖轻量类型，不依赖 core 大脑
2. **core 怎么通知前端"AI 在打字"？**
   → 发 `AgentMessageContentDelta` 事件
3. **事件为什么带单调递增的 id？**
   → 支持断线重连、按序重放
4. **老版本 JSON 里事件叫 `task_started`，新代码怎么兼容？**
   → `#[serde(rename = "task_started", alias = "turn_started")]`

---

## 动手实验

1. 在项目里全局搜 `EventMsg::`，看各个事件都在哪发、哪收
2. 开 `RUST_LOG=debug` 跑一次 Codex，看日志里的事件流
3. 自己写个小程序订阅 `Event`，把每轮的事件打印出来

---

下一篇：`06_config_配置系统.md`
