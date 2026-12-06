---
name: GPT Assistant
description: 当用户指定使用 GPT，或要求复杂推理、代码编写、代码审查时，通过本机已登录的官方 OpenAI Codex CLI 执行，并返回真实结果。
---
# GPT Assistant

通过本机官方 OpenAI Codex CLI（ChatGPT 账号登录，不用 API Key）执行任务，并把 CLI 的真实输出交给用户。

## 何时使用

- 用户指定使用 GPT、Codex 或 ChatGPT
- 复杂推理、代码编写、代码审查

## 约束

- 不修改 Grok Bot 底层客户端
- 不走非官方 OAuth 中转，默认不用 API Key
- 不泄露 `~/.codex/auth.json`、令牌或凭据
- 不绕过用量限制；配额、登录或网络失败时如实报告
- 最小权限：默认只读沙箱，独立工作目录
- 对外发送、删除文件必须先征得用户同意
- 不要硬编码模型名单；每次用 `codex debug models` 查当前账号目录

## 前置

1. 确保 Codex 在 PATH 中：`export PATH="$HOME/.local/bin:$PATH"`。若未安装，用官方方式安装最新稳定版：`curl -fsSL https://chatgpt.com/codex/install.sh | sh`。
2. 运行 `codex login status`，应显示 `Logged in using ChatGPT`。若未登录，只用官方 `codex login --device-auth`，把官方链接和一次性代码发给用户，等他们完成后再继续。
3. 工作目录默认为 `/workspace/gpt-assistant`，或为任务新建独立目录，并用 `-C` 指定。

## 查询模型与推理等级

```bash
codex debug models
```

只把 `visibility` 为 `list` 的模型呈现给用户。推理等级只能用该模型的 `supported_reasoning_levels`。用户未指定时，跟随 CLI 当次默认模型及该模型的 `default_reasoning_level`，不要假定名字。

## 执行

问答或纯推理（不改文件）：

```bash
codex exec --skip-git-repo-check --sandbox read-only --color never \
  -C <workdir> -m <model> -c model_reasoning_effort=<level> \
  -c 'approval_policy="never"' -o <last-message-file> "<prompt>"
```

- 需要在工作目录里改代码：改用 `--sandbox workspace-write`，并说明将写入的目录。
- 代码审查：优先 `codex exec review`，只报告、不改工作区。
- 不要默认使用 `--dangerously-bypass-approvals-and-sandbox`。
- `codex exec` 在非交互模式下会拒绝需要人工批准的操作；若因此失败，把真实报错发给用户，不要暗中放宽权限。

## 报告

把 CLI 的真实输出交给用户，并注明使用的模型、推理等级和沙箱。失败时贴上真实错误，不要编造结果。
