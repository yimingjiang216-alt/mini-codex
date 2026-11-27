# config crate：配置系统是怎么工作的

> 文件：`codex-rs/config/src/`（约 60 个文件，核心是 `loader/mod.rs` 2011 行）
> 地位：决定"用哪个模型、什么权限、开什么功能"的地方。
> 你在 `~/.codex/config.toml` 里写的每一行配置，都在这里被读取、合并、生效。

---

## 一、核心概念：分层配置（Layered Config）

**Codex 的配置不是"一个文件"，而是"很多层叠起来"的。**

想象一摞透明纸，每张纸上写着一些配置。你从上往下看，**最上面那张纸的设置会盖住下面的**。

```
优先级高（盖住别人）
    │
    ├── SessionFlags（30）       ← 命令行参数 --config x=y（临时，本次有效）
    ├── Project（25）            ← 项目目录的 .codex/config.toml ★你项目自己的配置
    ├── User + profile（21）     ← ~/.codex/config.toml + 选中的 profile
    ├── User（20）               ← ~/.codex/config.toml ★你的全局配置
    ├── EnterpriseManaged（15）  ← 公司云配置
    ├── System（10）             ← 系统级配置（/etc/... 或 C:\ProgramData\...）
    ├── Mdm（0）                 ← MDM 移动设备管理推送的配置
    └── PackagedDefaults（-10）  ← 软件自带的默认配置
    │
优先级低（被盖住）
```

### 优先级的代码定义（`config_layer_source.rs` L33）

```rust
pub fn precedence(&self) -> i16 {
    match self {
        ConfigLayerSource::PackagedDefaults { .. } => -10,
        ConfigLayerSource::Mdm { .. } => 0,
        ConfigLayerSource::System { .. } => 10,
        ConfigLayerSource::EnterpriseManaged { .. } => 15,
        ConfigLayerSource::User { profile, .. } => {
            if profile.is_some() { 21 } else { 20 }   // ★ profile 优先级更高
        }
        ConfigLayerSource::Project { .. } => 25,
        ConfigLayerSource::SessionFlags => 30,
        ConfigLayerSource::LegacyManagedConfigTomlFromFile { .. } => 40,
        ConfigLayerSource::LegacyManagedConfigTomlFromMdm => 50,
    }
}
```

**这个设计的好处**（画线考试）：
1. **公司能统一管控**：管理员配 System/Enterprise 层，员工改不了
2. **项目可以有独立配置**：`项目/.codex/config.toml`，跟人走的项目配置
3. **临时覆盖很方便**：`codex --config model="o4-mini"` 只管这一次
4. **profile 是"配置的配置"**：一个 profile 就是一套预设（比如"工作模式""家里模式"）

> **小白理解 `Legacy*`**：`Legacy` = 遗留的。老版本配置格式，为了向后兼容留着。
> 优先级故意设最高（40/50），是为了"老配置必须强制生效"的迁移场景。
> **读源码看到 Legacy，就是"历史包袱，别管它"的意思。**

### 插入排序（`loader/mod.rs` L533）

```rust
fn insert_layer_by_precedence(layers: &mut Vec<ConfigLayerEntry>, layer: ConfigLayerEntry) {
    match layers.iter().position(|existing| existing.name.precedence() > layer.name.precedence()) {
        Some(index) => layers.insert(index, layer),   // 插在第一个优先级更高的前面
        None => layers.push(layer),                    // 没有更高的，放最后
    }
}
```
> 小白注：保持 layers **按优先级从低到高排序**，这样后面合并时从前往后扫，
> 后面的（高优先级）自然覆盖前面的。**"排序 + 顺序合并"是配置系统的标准实现。**

---

## 二、模块地图（`config/src/lib.rs`）

```rust
// ★ 加载器（最重要）
pub mod loader;              // 分层加载逻辑
pub mod config_toml;         // config.toml 的数据结构（ConfigToml）
pub mod types;               // 公共类型
pub mod schema;              // JSON Schema（给编辑器自动补全用）

// 配置的各个"部分"
pub mod permissions_toml;    // 权限配置
pub mod profile_toml;        // profile（配置预设）
mod mcp_types;               // MCP 服务器配置
mod hook_config;             // hook 配置
mod skills_config;           // 技能配置
mod browser_use;             // 浏览器控制配置
mod computer_use;            // 电脑控制配置（computer use）
mod shell_environment_policy;// shell 环境变量策略
mod tui_keymap;              // TUI 快捷键
mod tui_rendering;           // TUI 渲染配置
mod tui_effects;             // TUI 特效

// 需求层（requirements，给企业/托管环境用的强制配置）
mod requirements_layers;     // 需求层栈
mod application_requirements;// 应用需求
mod mcp_requirements;        // MCP 需求
mod model_provider_requirements; // 模型供应商需求
mod requirements_exec_policy;// 执行策略需求

// 安全与信任
mod project_trust;           // 项目信任（这个项目目录可信吗？）
mod project_root_markers;    // 项目根目录标记
mod auth_policy;             // 认证策略
mod guardian;                // 守护者配置

// 编辑工具（给 `codex mcp add` 这类命令用的）
mod mcp_edit;                // 编辑 MCP 配置
mod plugin_edit;             // 编辑插件配置
mod marketplace_edit;        // 编辑市场配置

// 基础设施
mod merge;                   // ★ 配置合并算法
mod overrides;               // 命令行覆盖
mod constraint;              // 约束
mod fingerprint;             // 配置指纹（判断配置变没变）
mod strict_config;           // 严格模式校验
mod diagnostics;             // 配置诊断（哪配错了告诉你）
mod state;                   // 配置状态
```

---

## 三、加载流程（`loader/mod.rs`）

### 入口：`load_config_layers_state`（L145）

这是**配置加载的总入口**。简化后的逻辑：

```
load_config_layers_state(工作目录, 用户配置)
  │
  ├── 1. 找项目根目录（project_discovery）
  │     └─ 从当前目录往上找 .git / .codex 等标记
  │
  ├── 2. 按优先级加载每一层
  │     ├── PackagedDefaults   ← 安装包自带
  │     ├── Mdm                ← 注册表/MDM（Windows/macOS 不同实现）
  │     ├── System             ← 系统配置
  │     ├── EnterpriseManaged  ← 云配置
  │     ├── User               ← ~/.codex/config.toml
  │     ├── User + profile     ← 选中的 profile
  │     ├── Project            ← 项目/.codex/config.toml
  │     └── SessionFlags       ← 命令行参数
  │
  ├── 3. 每层解析成 ConfigLayerEntry，按优先级排序
  │
  ├── 4. 合并（merge.rs）
  │     └─ 从低到高，后者覆盖前者
  │
  └── 5. 校验 + 生成最终 Config
        └─ strict 模式下校验更严格
```

### 平台差异处理

```
loader/
├── mod.rs               ← 通用逻辑
├── macos.rs             ← macOS 特有（MDM 从 defaults 读）
├── windows.rs           ← Windows 特有（从注册表读）
├── local.rs             ← 本地文件读取
├── project_discovery.rs ← 找项目根
└── layer_io.rs          ← 层的读写 IO
```
> **小白学一招**：跨平台代码的常见组织——**把平台特有逻辑分文件放**，
> 用 `#[cfg(target_os = "windows")]` 条件编译选择。
> 比起在一个文件里写满 `if windows...else if mac...` 清晰得多。

看 mod.rs 里这两个函数就懂了：
```rust
#[cfg(target_os = "macos")]
fn system_requirements_toml_file() -> io::Result<AbsolutePathBuf> { ... }  // macOS 版

#[cfg(windows)]
fn system_requirements_toml_file() -> io::Result<AbsolutePathBuf> { ... }  // Windows 版
```
**同名函数，不同平台编译不同的版本。**

---

## 四、merge.rs：配置怎么合并

合并不是简单的"整个覆盖"，而是**深度合并（deep merge）**：

```
底层:  { model: "gpt-5", sandbox: { writable_roots: ["/tmp"] } }
高层:  { sandbox: { writable_roots: ["/projects"], network: "allow" } }
合并:  { model: "gpt-5", sandbox: { writable_roots: ["/projects"], network: "allow" } }
```
- **标量**（字符串/数字/布尔）：高层覆盖低层
- **对象**：递归合并
- **数组**：一般是高层整体替换（不是拼接）

> 这是配置系统的经典取舍。**初学者知道"深度合并"这个词就行。**

---

## 五、项目信任（project_trust.rs）

**这是安全相关的重要设计**：

```rust
fn is_trusted(&self) -> bool { ... }
fn decision_for_dir(&self, dir: &AbsolutePathBuf) -> ProjectTrustDecision { ... }
fn disabled_reason_for_decision(&self, decision: &ProjectTrustDecision) -> Option<String> { ... }
```

> 小白注：**Codex 会问你"信任这个项目目录吗？"**。
> 如果不信任，沙箱会更严格（因为项目里的 `.codex/config.toml` 可能是恶意的——
> 比如你 clone 了一个别人的项目，它的配置可不能全信）。
>
> **这是"不可信输入"的防御**。GitHub 上随便 clone 的项目，配置文件也是攻击面。

---

## 六、配置诊断（diagnostics.rs）

```rust
mod diagnostics;  // 配置出问题时，给出人能看懂的错误信息
```
> 小白注：配置系统最容易写成"配错了就崩溃"。
> 好的配置系统会告诉你：**"第 3 行的 `modle` 拼错了，你是不是想写 `model`？"**
> `format_config_error_with_source`（在 lib.rs 里导出）就是干这个的。

---

## 七、你的配置存在哪？

| 平台 | 用户配置路径 |
|---|---|
| macOS/Linux | `~/.codex/config.toml` |
| Windows | `%USERPROFILE%\.codex\config.toml` |
| 项目级 | `<项目>/.codex/config.toml` |
| 系统级 | macOS: `/Library/Application Support/Codex/`；Windows: `C:\ProgramData\Codex\` |

`codex_home_symlink.rs`（macOS 专用）处理 `~/.codex` 是个符号链接的情况。

---

## 最常用的配置项（对照 `config_toml.rs`）

```toml
# 模型
model = "gpt-5-codex"
model_provider = "openai"          # 或 ollama / lmstudio / bedrock

# 权限与审批
approval_policy = "on-request"     # never / on-request / unless-trusted
sandbox_mode = "workspace-write"   # read-only / workspace-write / danger-full-access

# 沙箱
[sandbox_workspace_write]
writable_roots = ["~/projects"]

# MCP 服务器
[mcp_servers.my-server]
command = "npx"
args = ["-y", "@some/mcp-server"]

# 功能开关
[experimental]
...各种 feature flag
```

> **小白重点**：改配置最快的学习方式。把 `model` 换成别的，看行为怎么变。

---

## 读完这部分你应该能回答

1. **配置的优先级是怎样的？** → SessionFlags > Project > User+profile > User > Enterprise > System > MDM > Defaults
2. **为什么配置要分层？** → 企业管控 + 项目独立 + 用户自定义 + 临时覆盖，各司其职
3. **项目目录的 `.codex/config.toml` 优先级为什么比全局高？**
   → 项目特有配置应该覆盖全局默认，但不可信项目会被 trust 机制限制
4. **命令行 `--config x=y` 优先级最高吗？** → 是的（SessionFlags = 30），但只对本次有效

---

## 动手实验

1. `codex doctor` —— 看它报告你当前的配置和问题
2. 在项目里建 `.codex/config.toml`，看它怎么覆盖全局配置
3. 用 `codex --config model="xxx"` 临时改模型
4. 故意把配置写错，看 diagnostics 的错误提示好不好懂

---

## 下一步

核心模块的导读写完了。接下来可以：
- 看 `07_如何继续深入.md`（TODO）
- 或直接告诉我：**你想看哪个 crate / 哪个文件的详细注释？**
  我可以接着给任何文件写逐行注释。
