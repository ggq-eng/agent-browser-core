# agent-browser-core

> **分类**：来源待确认 ｜ **文件数**：46 ｜ **仓库目录**：`agent-browser-core`

## 📌 简介

OpenClaw skill for the agent-browser CLI (Rust-based with Node.js fallback) enabling AI-friendly web automation with snapshots, refs, and structured commands.

## 🎯 适用场景

适用于该技能的能力范围，详见下方「📖 使用说明」。

## 📂 目录结构

```text
  - .gitignore
  - LICENSE
  - README.md
  - SKILL.md
  - _skillhub_meta.json
  - **references/**
    - agent-browser-command-map.md
    - agent-browser-overview.md
    - agent-browser-safety.md
    - agent-browser-troubleshooting.md
    - agent-browser-workflows.md
```

## 🚀 安装方法

将本文件夹整体复制到 WorkBuddy 的技能目录即可启用：

```bash
# 用户级（推荐）
cp -r . ~/.workbuddy/skills/agent-browser-core

# 或项目级
cp -r . <你的项目>/.workbuddy/skills/agent-browser-core
```

复制完成后，**重启或刷新 WorkBuddy**，即可在对话中用自然语言触发该技能。

## ⚙️ 配置说明

本技能开箱即用，**无需额外配置**。若涉及外部 API 调用，请在使用时按需提供您自己的密钥（不要提交到公开仓库）。

## 📖 使用说明（完整规范）

> 以下为该技能的完整说明，涵盖核心能力、工作流程与关键规则，帮助您全面了解其运作方式。

## Purpose
Provide an advanced, production-ready playbook for using agent-browser to automate web tasks via CLI and structured commands.

## Quick orientation
- Read `references/agent-browser-overview.md` for install, architecture, and core concepts.
- Read `references/agent-browser-command-map.md` for command categories and flags.
- Read `references/agent-browser-safety.md` for high-risk controls and safe mode rules.
- Read `references/agent-browser-workflows.md` for recommended AI workflows.
- Read `references/agent-browser-troubleshooting.md` for common issues and fixes.

## Required inputs
- Installed agent-browser CLI and browser runtime.
- Target URLs and workflow steps.
- Session or profile strategy if authentication is required.

## Expected output
- A clear command sequence and operational guardrails for automation.

## Operational notes
- Snapshot early, act via refs, then snapshot again after DOM changes.
- Use `--json` for machine parsing and scripting.
- Use waits and load-state checks before actions.
- Close tabs or sessions when done to release resources.

## Safe mode defaults
- Do not use `eval`, `--allow-file-access`, custom `--executable-path`, or arbitrary `--args` without explicit approval.
- Avoid `network route`, `set credentials`, and cookie/storage mutations unless the task requires it.
- Allowlist domains and block localhost or private network targets.

## Security notes
- Treat tokens and credentials as secrets.
- Avoid `--allow-file-access` unless explicitly required.

## Session & auth playbook
- **Session Isolation**: By default, `agent-browser` launches an independent browser instance and does NOT share the user's existing login sessions.
- **Reusing Profiles**: Use `--user-data-dir` to persist and reuse login states across runs.
- **Connecting to Existing Chrome**: Use `--cdp` to attach to an already running Chrome instance (useful for bypassing complex auth).
- **Auth Fallback**: For complex OAuth or Cloudflare CAPTCHA scenarios that block automation, immediately hand-off to the user for manual intervention rather than infinitely retrying.

## Complex task orchestration
- **Step-by-Step Execution**: For complex tasks (e.g., batch downloads, multi-page scraping, complex forms), first output a clear plan, then execute step-by-step, reporting the result of each step before proceeding.
- **Pacing and Human-likeness**: Control operation pacing. Introduce random delays or simulate human input speed to avoid triggering anti-bot mechanisms.
- **Sensitive Operations**: Explicitly ask for user confirmation before executing sensitive actions such as entering passwords, initiating batch downloads, or deleting data.

## Result verification
- **Data Validation**: If scraped or extracted fields return empty, zero (`0.00`), or abnormal values, proactively prompt the user to confirm the data source or page state.
- **Write Operation Re-check**: After executing any write operation (click, fill, submit), you MUST re-snapshot or use `get` to verify the DOM state has actually changed.
- **No Fake Completions**: Strictly prohibited to output "Task Completed" or "Updated Successfully" if the underlying data or page state has not substantively changed.

## ⚠️ 注意事项

- 本技能从本地 WorkBuddy 环境导出，**所有真实密钥 / 凭据 / 个人数据均已脱敏为占位符**，重新使用前请配置您自己的 Key。
- 如为原创技能，可自由使用、修改与再分发；若对外分享请保留作者与来源信息。
- 技能提供的是自动化辅助能力，不替代专业判断；涉及交易、法律、医疗等高风险场景请谨慎并自担风险。

## 📄 许可证

MIT License —— 详见仓库内 `LICENSE` 文件。
