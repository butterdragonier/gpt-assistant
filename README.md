# GPT Assistant

A reusable skill for Grok Bot and Cursor-style agents. It sends GPT, complex reasoning, coding, and code review through the official OpenAI Codex CLI, using a ChatGPT login (no API key).

## 这是什么

这是一个可复用的技能，供 Grok Bot / Cursor 风格的智能体使用，名称是 **GPT Assistant**。

当用户指定使用 GPT，或需要进行复杂推理、代码编写、代码审查时，该技能通过官方 OpenAI Codex CLI 执行，并返回 CLI 的真实输出。登录方式是 ChatGPT 账号，不使用 API Key。

## 如何使用

将本仓库中的 `gpt-assistant` 文件夹复制到你的 skills / workflows 技能库，或从本仓库安装。

技能正文在 [`gpt-assistant/SKILL.md`](gpt-assistant/SKILL.md)。

## 前置条件

1. 安装官方 Codex CLI：

```bash
curl -fsSL https://chatgpt.com/codex/install.sh | sh
```

2. 使用 ChatGPT 账号登录，直到状态显示已登录：

```bash
codex login --device-auth
codex login status
```

`codex login status` 应显示 `Logged in using ChatGPT`。

本仓库不包含任何账号的登录状态或凭据。请在本机完成登录，不要把登录文件提交到仓库。
