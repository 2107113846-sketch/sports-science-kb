---
tags:
  - Claude
  - skills
  - tool
  - AI-agent
created: 2026-05-29
---

# Claude Code Skills 体系

## 什么是 Skill

Skill 是 Claude Code 的**专业能力模块**。每个 Skill 是一组预设的指令和知识，让 Claude 在特定领域自动切换到专家模式。

Skill 通过 `/skill-name` 或 `Skill` 工具调用，加载后 Claude 会按照该领域的专业流程工作。

## Skill 的两大来源

### 1. 内置 Skill（系统自带）

| Skill | 用途 |
|-------|------|
| `superpowers:brainstorming` | 任何创造性工作前必须使用 — 需求分析、设计探索 |
| `superpowers:test-driven-development` | TDD 开发流程 |
| `superpowers:systematic-debugging` | 系统化调试方法论 |
| `superpowers:writing-plans` | 编写实施计划 |
| `superpowers:executing-plans` | 执行已批准的计划 |
| `superpowers:verification-before-completion` | 完成前验证 |
| `superpowers:subagent-driven-development` | 子代理驱动开发 |
| `superpowers:dispatching-parallel-agents` | 并行子代理调度 |
| `superpowers:using-git-worktrees` | Git Worktree 隔离工作 |
| `superpowers:receiving-code-review` | 接收代码审查反馈 |
| `superpowers:requesting-code-review` | 请求代码审查 |
| `superpowers:finishing-a-development-branch` | 完成开发分支 |
| `superpowers:writing-skills` | 编写自定义 Skill |

### 2. OMC 扩展 Skill（oh-my-claudecode）

| Skill | 用途 |
|-------|------|
| `oh-my-claudecode:plan` | 结构化项目规划 |
| `oh-my-claudecode:debug` | OMC 会话诊断 |
| `oh-my-claudecode:ultrawork` | 超深度工作模式 |
| `oh-my-claudecode:ultraqa` | 超深度 QA 测试 |
| `oh-my-claudecode:verify` | 验证代码变更 |
| `oh-my-claudecode:skillify` | 将经验转为 Skill |
| `oh-my-claudecode:remember` | 持久化记忆管理 |

### 3. 我们安装的 Skill

| Skill | 用途 |
|-------|------|
| `council` | LLM Council 多模型辩论（来自 sherifkozman/the-llm-council） |

## Skill 的优先级规则

```
用户指令 > Skill 规则 > 系统默认行为
```

如果 CLAUDE.md 说"不要用 TDD"，而 Skill 说"必须用 TDD"，遵循用户指令。

## 如何使用 Skill

### 方式一：斜杠命令
```
/council          → 启动 LLM Council
/brainstorming    → 启动头脑风暴
/plan             → 启动规划模式
```

### 方式二：描述触发
当你的任务描述匹配 Skill 的触发条件时，Claude 会自动调用。

### 方式三：显式调用
```
"用 LLM Council 来辩论这个问题"
```

## Skill 的安装位置

```
项目级: .omc/skills/<skill-name>/
全局级: ~/.omc/skills/
系统级: ~/.claude/skills/
```

## 关键 Skill 的触发条件

- **brainstorming**: 任何创建功能、构建组件、添加功能、修改行为的任务 → 必须先 brainstorming
- **TDD**: 任何写代码的任务 → 先写测试
- **verification**: 任何任务完成前 → 验证结果
- **executing-plans**: 任何有计划的实现任务 → 按计划逐步执行

## 在当前科研训练中的应用

我们已经在用 Skills 体系自动触发最佳实践：
- 写代码前自动 brainstorming
- 开发完成后自动 verification
- 复杂任务自动 dispatching-parallel-agents
