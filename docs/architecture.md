# Codex CLI Architecture Overview

本文件用于帮助快速理解当前工程（Codex CLI）的功能与架构，包含 C4 模型、UML 模型，以及核心流程/时序图。

## Scope / 范围

- 主要覆盖 Rust 实现（`codex-rs`），这是当前维护的主实现。
- 兼顾以下模块的定位与作用：
  - `codex-cli`（Legacy TS CLI）
  - `shell-tool-mcp`（Shell MCP server 打包）
  - `sdk/typescript`（TypeScript SDK）
  - `docs/`（配置与使用文档入口）

## Functional View / 功能视角

- **交互式 CLI**：默认进入 TUI，提供本地代码代理体验。
- **非交互模式**：`codex exec` 用于脚本或自动化。
- **App Server**：`codex app-server` 通过 stdio JSONL/JSON-RPC 服务 IDE/SDK 客户端。
- **MCP 支持**：CLI 可作为 MCP 客户端（连接外部 MCP servers），也可启动自己的 MCP server。
- **Sandbox/安全**：支持 macOS Seatbelt / Linux Landlock / Windows 限制令牌；Shell MCP 通过 execve 拦截决策。
- **可选 Proxy**：`responses-api-proxy` 用于特权账号隔离 API key。

## Architecture View / 架构视角

### Key Building Blocks

- **`codex-rs/cli`**：多工具 CLI 入口，负责解析子命令与路由。
- **`codex-rs/core`**：核心业务逻辑，组织模型调用、工具执行、会话/线程与沙箱管理。
- **`codex-rs/tui` / `tui2`**：交互式界面。
- **`codex-rs/exec`**：非交互执行入口。
- **`codex-rs/app-server`**：IDE/SDK 通过 JSONL/stdio 访问 Codex。
- **`codex-rs/exec-server` + `shell-tool-mcp`**：Shell MCP 服务器与 Bash execve 拦截器。
- **`sdk/typescript`**：SDK 通过 stdin/stdout 驱动 CLI，并提供线程 API。

### Data & State

- 配置：`~/.codex/config.toml`
- 会话：`~/.codex/sessions`
- 线程/回合核心抽象：Thread → Turn → Item

---

# PlantUML Notes / 渲染说明

- 本文所有图形为 **PlantUML**。
- C4 图依赖 **C4-PlantUML**；若渲染器无法联网，请将 `!includeurl` 替换为本地 C4-PlantUML 路径。

---

# C4 Model

## C4 Context

```plantuml
@startuml
!includeurl https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Context.puml

Person(user, "开发者", "终端/IDE 使用者")
System(codex, "Codex CLI (Rust)", "本地代码代理")
System_Ext(model, "模型提供方", "Responses API")
System_Ext(repo, "本地仓库", "Git 工作目录")
System_Ext(mcp, "MCP Servers", "外部工具/资源")
System_Ext(sandbox, "OS Sandbox", "Seatbelt/Landlock/Windows")
System_Ext(ide, "IDE/SDK 客户端", "VS Code 扩展 / TypeScript SDK")
System_Ext(proxy, "Responses API Proxy", "可选权限分离代理")

Rel(user, codex, "输入任务/审批")
Rel(ide, codex, "JSONL/stdio 交互")
Rel(codex, model, "模型调用")
Rel(codex, repo, "读写文件")
Rel(codex, sandbox, "受限执行命令")
Rel(codex, mcp, "调用外部工具")
Rel(codex, proxy, "可选转发")
@enduml
```

## C4 Container

```plantuml
@startuml
!includeurl https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Container.puml

System_Boundary(codex, "Codex CLI (Rust)") {
  Container(cli, "CLI 多工具入口", "Rust", "解析子命令/入口路由")
  Container(tui, "交互式 TUI", "Rust/Ratatui", "默认交互 UI")
  Container(exec, "Exec CLI", "Rust", "非交互模式执行")
  Container(appsrv, "App Server", "Rust", "JSON-RPC/JSONL over stdio")
  Container(mcpserver, "MCP Server", "Rust", "将 Codex 暴露为 MCP 工具")
  Container(core, "codex-core", "Rust", "代理核心逻辑/工具/配置/会话")
  Container(proxy, "responses-api-proxy", "Rust", "Responses API 授权代理")
  ContainerDb(store, "配置与会话", "文件", "~/.codex/config.toml, ~/.codex/sessions")
}
Container_Ext(models, "模型提供方", "Responses API")
Container_Ext(mcp, "外部 MCP Servers", "shell-tool-mcp 等")
Container_Ext(sandbox, "OS Sandbox", "Seatbelt/Landlock/Windows")

Rel(cli, tui, "默认进入交互模式")
Rel(cli, exec, "exec 子命令")
Rel(cli, appsrv, "app-server 子命令")
Rel(cli, mcpserver, "mcp-server 子命令")
Rel(tui, core, "调用")
Rel(exec, core, "调用")
Rel(appsrv, core, "调用")
Rel(mcpserver, core, "调用")
Rel(core, store, "读写")
Rel(core, models, "模型调用")
Rel(core, sandbox, "沙箱执行")
Rel(core, mcp, "MCP 调用")
Rel(cli, proxy, "内部子命令启动/使用")
@enduml
```

## C4 Component (codex-core)

```plantuml
@startuml
!includeurl https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Component.puml

Container_Boundary(core, "codex-core") {
  Component(agent, "Agent/Turn Orchestration", "agent/codex", "编排模型与工具")
  Component(thread, "Thread Manager", "thread_manager/rollout", "会话/历史持久化")
  Component(models, "Model Client", "models_manager/client", "模型调用与流式响应")
  Component(tools, "Tools", "tools/function_tool", "shell/apply_patch 等工具")
  Component(sandbox, "Sandboxing", "sandboxing/seatbelt/landlock/windows", "命令隔离")
  Component(mcp, "MCP Integration", "mcp/mcp_connection_manager", "MCP 客户端/桥接")
  Component(execpolicy, "Command Safety", "command_safety/exec_policy", "安全与策略校验")
  Component(config, "Config/Features/Skills", "config/features/skills", "配置与能力管理")
}
Rel(agent, models, "请求/接收模型流")
Rel(agent, tools, "触发工具调用")
Rel(tools, sandbox, "受限执行")
Rel(agent, mcp, "外部工具调用")
Rel(agent, thread, "读写会话")
Rel(agent, config, "读取配置")
Rel(agent, execpolicy, "安全检查")
@enduml
```

---

# Subsystem Deep Dive / 子系统深挖

## codex-core (L2 Component)

```plantuml
@startuml
!includeurl https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Component.puml

Container_Boundary(core, "codex-core") {
  Component(turn, "Turn Engine", "codex/codex_thread", "回合控制/生成节奏")
  Component(history, "Message History", "message_history", "上下文拼接/截断")
  Component(tool_router, "Tool Router", "tools", "工具调度")
  Component(exec_policy, "Exec Policy", "exec_policy", "执行安全检查")
  Component(shell_exec, "Shell Executor", "shell/user_shell_command", "命令执行/回放")
  Component(apply_patch, "Apply Patch", "apply_patch", "补丁应用")
  Component(model_client, "Model Client", "client/models_manager", "Responses API 调用")
  Component(mcp_bridge, "MCP Bridge", "mcp", "外部工具/资源桥接")
  Component(config, "Config Loader", "config/config_loader", "配置与特性开关")
}
Rel(turn, history, "读取/写入")
Rel(turn, model_client, "请求/响应")
Rel(turn, tool_router, "工具调用")
Rel(tool_router, exec_policy, "检查")
Rel(tool_router, shell_exec, "执行命令")
Rel(tool_router, apply_patch, "补丁写入")
Rel(tool_router, mcp_bridge, "外部工具")
Rel(turn, config, "读取配置")
@enduml
```

### Sequence: Tool Call Pipeline

```plantuml
@startuml
participant "模型" as Model
participant "codex-core" as Core
participant "工具路由" as Tools
participant "ExecPolicy" as Policy
participant "Shell Executor" as Shell
participant "OS Sandbox" as Sandbox

Model -> Core: tool call (shell/apply_patch/...)
Core -> Tools: dispatch
Tools -> Policy: check
alt allowed
  Tools -> Shell: exec
  Shell -> Sandbox: run command
  Sandbox --> Shell: output
  Shell --> Tools: result
  Tools --> Core: tool result
  Core --> Model: tool output
else denied
  Policy --> Tools: denied
  Tools --> Core: error result
  Core --> Model: tool error
end
@enduml
```

## codex-tui (L2 Component)

```plantuml
@startuml
!includeurl https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Component.puml

Container_Boundary(tui, "codex-tui") {
  Component(app, "App Loop", "app.rs", "状态管理与调度")
  Component(event_bus, "App Event Bus", "app_event.rs", "组件消息")
  Component(input, "Input & Composer", "bottom_pane/*", "输入/命令/补全")
  Component(render, "Renderer", "render/frames.rs", "布局与绘制")
  Component(chatview, "Chat View", "chatwidget", "消息渲染")
  Component(execview, "Exec View", "exec_command.rs", "命令执行输出")
  Component(notify, "Notifications", "notifications/", "完成提示/通知")
  Component(slash, "Slash Commands", "slash_command.rs", "命令解析")
  Component(editor, "External Editor", "external_editor.rs", "外部编辑器集成")
}
Rel(input, event_bus, "emit events")
Rel(event_bus, app, "dispatch")
Rel(app, render, "compose frames")
Rel(render, chatview, "draw")
Rel(render, execview, "draw")
Rel(app, notify, "trigger")
Rel(app, slash, "parse")
Rel(app, editor, "launch")
@enduml
```

### Sequence: UI Event Loop

```plantuml
@startuml
actor User
participant Input
participant Bus
participant App
participant Core
participant Render

User -> Input: keystroke/shortcut
Input -> Bus: AppEvent
Bus -> App: dispatch
App -> Core: submit input/command
Core --> App: state update/stream
App -> Render: render
Render --> User: UI refresh
@enduml
```

## codex app-server (L2 Component)

```plantuml
@startuml
!includeurl https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Component.puml

Container_Boundary(appsrv, "codex app-server") {
  Component(rpc, "RPC Server", "main.rs/lib.rs", "stdio JSONL/JSON-RPC")
  Component(msg_proc, "Message Processor", "message_processor.rs", "请求路由")
  Component(codex_proc, "Codex Processor", "codex_message_processor.rs", "对接 codex-core")
  Component(outgoing, "Outgoing Stream", "outgoing_message.rs", "事件/响应流")
  Component(config_api, "Config API", "config_api.rs", "配置读写")
  Component(models_api, "Models API", "models.rs", "模型枚举")
  Component(search, "Fuzzy File Search", "fuzzy_file_search.rs", "文件搜索")
  Component(bespoke, "Bespoke Events", "bespoke_event_handling.rs", "自定义事件")
}
Component_Ext(core, "codex-core", "Rust", "核心逻辑")

Rel(rpc, msg_proc, "JSON-RPC 请求")
Rel(msg_proc, codex_proc, "线程/回合")
Rel(codex_proc, core, "调用")
Rel(msg_proc, config_api, "配置")
Rel(msg_proc, models_api, "模型列表")
Rel(msg_proc, search, "搜索")
Rel(msg_proc, outgoing, "流式输出")
Rel(msg_proc, bespoke, "事件")
@enduml
```

### Sequence: App Server Turn

```plantuml
@startuml
participant Client
participant AppServer
participant Core
participant Model

Client -> AppServer: initialize
AppServer --> Client: initialized
Client -> AppServer: thread/start
AppServer --> Client: thread/started
Client -> AppServer: turn/start
AppServer -> Core: begin turn
Core -> Model: request
Model --> Core: streaming deltas
Core --> AppServer: item/turn events
AppServer --> Client: JSONL notifications
AppServer --> Client: turn/completed
@enduml
```

## shell-tool-mcp (L2 Component)

```plantuml
@startuml
!includeurl https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Component.puml

Container_Boundary(shellmcp, "shell-tool-mcp (Node)") {
  Component(launcher, "Launcher", "index.ts", "启动 MCP 服务")
  Component(platform, "Platform Detection", "platform.ts/osRelease.ts", "OS/Arch 识别")
  Component(bash_sel, "Bash Selection", "bashSelection.ts", "选择 patched Bash")
  Component(types, "Protocol Types", "types.ts/constants.ts", "配置/消息类型")
}
Container_Ext(execmcp, "codex-exec-mcp-server", "Rust binary", "shell MCP 服务")
Container_Ext(wrapper, "codex-execve-wrapper", "Rust binary", "execve 拦截/升级")
Container_Ext(bash, "Patched Bash", "vendor", "BASH_EXEC_WRAPPER 支持")

Rel(launcher, platform, "探测")
Rel(launcher, bash_sel, "选择")
Rel(launcher, execmcp, "spawn")
Rel(execmcp, wrapper, "决策通信")
Rel(wrapper, execmcp, "请求/响应")
Rel(execmcp, bash, "运行")
@enduml
```

### Sequence: MCP Command Decision

```plantuml
@startuml
participant CodexCLI
participant ShellMCP
participant Bash
participant ExecWrapper
participant Rules
participant Host

CodexCLI -> ShellMCP: shell tool call
ShellMCP -> Bash: start/exec
Bash -> ExecWrapper: execve intercept
ExecWrapper -> ShellMCP: decision request
ShellMCP -> Rules: match rules
alt allow
  Rules --> ShellMCP: allow
  ShellMCP --> ExecWrapper: Escalate
  ExecWrapper -> Host: run command
else prompt
  Rules --> ShellMCP: prompt
  ShellMCP --> CodexCLI: approval request
  CodexCLI --> ShellMCP: approve/deny
  ShellMCP --> ExecWrapper: Escalate/Deny
else forbidden
  Rules --> ShellMCP: forbidden
  ShellMCP --> ExecWrapper: Deny
end
ShellMCP --> CodexCLI: result/exit code
@enduml
```

## TypeScript SDK (L2 Component)

```plantuml
@startuml
!includeurl https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Component.puml

Container_Boundary(sdk, "Codex SDK (TypeScript)") {
  Component(client, "Codex Client", "codex.ts", "启动/管理 CLI")
  Component(thread, "Thread", "thread.ts", "会话封装")
  Component(exec, "Exec Runner", "exec.ts", "spawn CLI/进程管理")
  Component(events, "Event Parser", "events.ts", "解析 JSONL")
  Component(items, "Items", "items.ts", "结构化事件")
  Component(schema, "Output Schema", "outputSchemaFile.ts", "JSON Schema 输出")
  Component(options, "Options", "codexOptions.ts/*Options.ts", "配置与参数")
}
Container_Ext(cli, "codex binary", "Rust", "CLI 实际执行")

Rel(client, thread, "start/resume")
Rel(client, exec, "spawn")
Rel(exec, cli, "stdio JSONL")
Rel(exec, events, "raw stream")
Rel(events, items, "parse")
Rel(thread, exec, "run/runStreamed")
Rel(thread, schema, "output schema")
Rel(client, options, "配置")
@enduml
```

### Sequence: SDK runStreamed

```plantuml
@startuml
actor App
participant SDK
participant ExecRunner
participant CodexCLI
participant JSONLStream

App -> SDK: startThread()
SDK -> ExecRunner: spawn codex
App -> SDK: runStreamed(prompt)
SDK -> ExecRunner: send input
ExecRunner -> CodexCLI: stdin
CodexCLI --> JSONLStream: JSONL events
JSONLStream --> ExecRunner: read
ExecRunner --> SDK: event iterator
SDK --> App: yield events
@enduml
```

---

# UML Model

## Class Diagram (Thread/Turn/Item)

```plantuml
@startuml
class Thread {
  +id
  +preview
  +modelProvider
  +createdAt
}
class Turn {
  +id
  +status
}
class Item {
  +type
}
Thread "1" --> "*" Turn
Turn "1" --> "*" Item
@enduml
```

---

# Flow / Sequence

## App Server Lifecycle (Activity)

```plantuml
@startuml
start
:启动 codex app-server;
:initialize;
:initialized 通知;
:thread/start 或 thread/resume 或 thread/fork;
:turn/start;
:流式 item/turn 事件;
:turn/completed 或 turn/interrupt;
stop
@enduml
```

## Interactive Turn Sequence

```plantuml
@startuml
actor User
participant TUI
participant Core
participant Model
participant Tools
participant Sandbox
participant Repo

User -> TUI: input/approve
TUI -> Core: start turn
Core -> Model: request
Model --> Core: streaming output/tool calls
Core -> Tools: tool call
Tools -> Sandbox: run command
Sandbox -> Repo: read/write
Repo --> Sandbox: result
Sandbox --> Tools: output
Tools --> Core: tool result
Core --> TUI: item/turn events
TUI --> User: response & diff
@enduml
```

---

# Notes / 扩展建议

- 如需更进一步的组件级文档，可为 `codex-rs/tui2` 或 `codex-rs/exec` 单独补充 L2 Component。
- 如需协议级细化，可基于 app-server 的 JSON Schema 生成状态机图与 API 依赖图。
