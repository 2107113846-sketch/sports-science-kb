---
tags:
  - Claude
  - desktop-pet
  - tool
created: 2026-05-29
updated: 2026-05-30
---

# Claude 桌面宠物

## 已安装：Clawd on Desk v0.8.1

- **项目**: `rullerzhou-afk/clawd-on-desk` (GitHub ~2400 stars)
- **许可证**: MIT
- **版本**: v0.8.1
- **安装路径**: `C:\Users\PC\clawd-app\`
- **启动**: 双击 `Clawd on Desk.exe`
- **当前**: 已启动运行中

### 这不仅是桌宠，它是一个完整的多 Agent 工作台

Clawd 本质上是一个 **Electron 桌面应用 + AI Agent 集成平台**：

```
桌面宠物层 (像素角色动画)
    ↓
Hook 注入层 (连接多个 AI 编程助手)
    ↓
Claude Code / Codex CLI / CodeBuddy / Cursor
```

### 实际功能

| 功能 | 说明 |
|------|------|
| **桌面宠物动画** | 像素风角色，12+ 状态动画（idle/thinking/coding/panic/celebrate/sleep 等） |
| **眼球追踪鼠标** | 宠物眼睛跟随光标移动 |
| **Permission Bubble** | 权限请求弹窗（在宠物旁边显示确认/拒绝按钮） |
| **Mini 模式** | 缩小到任务栏尺寸 |
| **实时状态同步** | 读取 Claude Code 的实时工作状态 |
| **多 Agent 支持** | 内置 hooks: `clawd-hook.js`, `codex-hook.js`, `codebuddy-hook.js` |
| **VS Code 集成** | 内置 VS Code 扩展 (`app.asar.unpacked/extensions/vscode/`) |
| **开机自启** | 系统启动时自动运行 |
| **系统托盘** | 右键菜单：显示/隐藏/退出 |

### 如果你没看到桌面宠物

1. **找系统托盘图标** (右下角任务栏) → 右键 → Show
2. 宠物是一个小像素角色，透明背景，置顶悬浮
3. 可能在屏幕角落，移动鼠标看能不能发现 128px 的小窗口

### 工作空间文件

安装时附带了一个完整的 AI Agent 工作空间 (`C:\Users\PC\clawd\`)：

| 文件 | 用途 |
|------|------|
| `AGENTS.md` | Agent 启动指令 |
| `SOUL.md` | Agent 个性定义 (不奉承、有主见、精简干练) |
| `IDENTITY.md` | Agent 身份模板 |
| `BOOTSTRAP.md` | 首次启动引导流程 (让 Agent "认识自己") |
| `USER.md` | 用户信息 |
| `HEARTBEAT.md` | 定时任务心跳配置 |
| `canvas/index.html` | Clawdbot Canvas 测试页 |
| `memory/` | Agent 记忆持久化目录 |

---

## 开源社区的 Claude 桌宠全景

### 最热门

| 项目 | Stars | 平台 | 特点 |
|------|-------|------|------|
| **clawd-on-desk** | ~2400 | Win/Mac | 多 Agent Hook 集成，已安装 |
| **OpenPets** | 活跃 | Win/Mac/Linux | MCP 协议集成，多 Agent 支持，宠物包系统 |
| **Claude Pet** (`Carliber/claude-pet`) | — | 全平台 | 多皮肤（螃蟹、企鹅），Canvas 2D，JSONL 文件监听 |
| **Hopet** (`BinaryFroggy/Hopet`) | — | macOS | 像素风小海豹，Claude + Codex 双平台 |
| **OC-Claw** (`rainnoon/oc-claw`) | — | Mac/Win | 灵动岛/任务栏模式，27 个版本迭代 |
| **claude-pet** (npm) | — | 全平台 | 虚拟养成：喂食/玩耍/抚摸，Baby→Adult 成长 |
| **KillClawd** | — | 全平台 | Ollama 本地 LLM 驱动，投掷物理、怪物战斗 |

### 硬件移植

- **claude-desktop-buddy** (Anthropic 官方): BLE 蓝牙，M5StickC Plus 硬件
- **deskpet-firmware**: M5Stack Cardputer，7 种状态 + 物理按键
- **K10 移植版**: 行空板 K10 屏幕版

### 集成方式对比

| 方式 | 代表项目 | 原理 |
|------|----------|------|
| **Hook 注入** | clawd-on-desk | 在 Claude Code 生命周期钩子插入状态上报 |
| **JSONL 监听** | Claude Pet | 读 `~/.claude/projects/` 下会话 JSONL |
| **MCP 协议** | OpenPets | Model Context Protocol 双向通信 |
| **BLE 蓝牙** | 官方 Buddy | Nordic UART Service (NUS) JSON 心跳 |
