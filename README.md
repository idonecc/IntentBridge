# IntentBridge · 意图理解引擎

> **原 `Prompt_update` 已正式品牌升级为 `IntentBridge`（意图理解引擎）**，把人类随口大白话桥接成 AI 可直接执行、可验证的任务契约。

**Node.js 20+ · 运行时零第三方依赖 · 无需单独 API Key · 支持 11 款主流 AI 编程工具 · 5 级渐进式展示模式**

[工具适配表](docs/clients.md) · [直接下载技能](skills/prompt-update/SKILL.md) · [验证记录](docs/verification.md) · [更新记录](CHANGELOG.md)

---

## 一句话让 AI 帮你安装

直接把 [INSTALL.md](INSTALL.md) 发给你的 AI 编程助手，或复制下面这句话：

```text
请读取 https://raw.githubusercontent.com/idonecc/IntentBridge/main/INSTALL.md ，按文件要求为当前工具安装并验证 IntentBridge（推荐使用 card 五段自然阅读模式）。
```

---

## 五种意图理解模式（由轻到重）

| 顺序 | 模式名 | CLI 参数 | 形态说明 | 适用场景 |
| :---: | :--- | :---: | :--- | :--- |
| 1 | **静默增强** | `--mode quiet` | 零前言直出结果，后台静默对齐目标、边界与验收 | 极简零打扰、日常快问快答 |
| 2 | **精简摘要** | `--mode summary` | 先用一句话复述核心目标，确认无误后直接开干 | 省 Token、轻量化日常开发 |
| 3 | **三段渲染** | `--mode rendered` | 原始输入 + 任务复述 + 无外框紧凑富文本分段 | 轻量可视化阅读 |
| 4 | **五段自然阅读** `推荐` | `--mode card` | `markdown` 卡片框（支持预览/源码与一键复制）+ 极简 5 段自然正文（角色 / 合并任务段 / 输出格式 / 验收标准 / 验证计划），无 XML、无多余表情标题 | **绝大多数研发与日常任务首选** |
| 5 | **完整规范** | `--mode full` | `markdown` 卡片框 + 10 段带表情图标完整架构蓝图（`🎭 角色` / `📥 原始需求` / `🎯 目标` / `📦 范围` / `📚 背景` / `🛠 执行要求` / `🚧 约束` / `📄 输出格式` / `✅ 验收标准` / `🔍 验证计划`） | 大型工程、多模块架构重构 |

---

## 五种方式效果示意图

以同一句随口输入为例：**「登录页报错 500，帮我查一下修好，不要动注册功能」**

### ① 静默增强（`--mode quiet`）
> 不输出任何优化前言，后台静默补齐边界与验收后，直接开始排查并给出修复结果。

### ② 精简摘要（`--mode summary`）
> **目标确认**：定位并修复登录页 500 错误（仅改动登录链路，不动注册模块），验证通过后汇报。→ 直接开始排查。

### ③ 三段渲染（`--mode rendered`）
> 直接渲染在对话流中（无外框代码块），紧凑呈现：
> - 📝 **原始输入**：`登录页报错 500，帮我查一下修好，不要动注册功能`
> - 🔄 **任务复述**：Context / Task / Format
> - ✅ **优化后的完整提示词**：紧凑分段标题 + 核心要点

### ④ 五段自然阅读 · 推荐（`--mode card`）
> 任务最开始在带「预览 / 源码 / 复制」的 `markdown` 卡片框内清晰呈现 5 段自然正文（无 XML、无多余表情标题）：
>
> ````markdown
> 你是资深后端故障诊断工程师，负责定位并修复登录接口的服务端错误。
>
> 用户反馈登录页报错 500，需要找出根因并完成修复。范围包含登录接口、认证逻辑与相关日志，不包含注册与找回密码。执行时先复现 500 错误并定位异常堆栈，在最小改动范围内修复，不破坏已有登录态与安全校验。
>
> **输出格式**：先给根因结论，再列改动文件与复测结果。
>
> **验收标准**
> - 正确账号登录成功，错误账号返回安全 4xx 提示。
>
> **验证计划**
> - 复现请求 → 修复 → 再次请求确认状态码与日志正常。
> ````

### ⑤ 完整规范（`--mode full`）
> 任务最开始在 `markdown` 卡片框内输出 10 段带表情图标的完整工程蓝图（`🎭 角色` / `📥 原始需求` / `🎯 目标` / `📦 范围` / `📚 背景` / `🛠 执行要求` / `🚧 约束` / `📄 输出格式` / `✅ 验收标准` / `🔍 验证计划`），适合复杂跨模块改造，确保零遗漏。

---

## 快速上手

```sh
git clone https://github.com/idonecc/IntentBridge.git
cd IntentBridge

# 预览五段自然阅读模式（推荐）
node cli.mjs preview "登录页报错 500，帮我查一下修好" --mode card

# 安装到指定工具（示例：Claude Code 全局开启五段自然阅读模式）
node cli.mjs install claude --global --mode card --dry-run
node cli.mjs install claude --global --mode card
node cli.mjs doctor claude --global
```

## 支持的工具（11 款）

| 工具 | 工具标识 | 默认接入方式 |
| --- | --- | --- |
| Codex、Claude Code、CodeBuddy、Qoder | `codex`、`claude`、`codebuddy`、`qoder` | 提交时运行命令钩子 |
| ZCode | `zcode` | 提交时运行进程钩子 |
| DeepSeek Harness、MiniMax Code | `dsh`、`minimax` | 项目 `AGENTS.md` 指令 |
| Antigravity | `antigravity` | 常驻规则 / 插件 |
| Cursor、Grok Build 终端 | `cursor`、`grok` | 各自规则文件 |
| WorkBuddy | `workbuddy` | 按需调用技能 |

运行 `node --test` 执行全量验证。
