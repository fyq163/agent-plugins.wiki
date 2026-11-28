# 安装 FYQ Agent Plugins

这个个人插件市场支持 Codex、Claude Code 和 Grok。安装前，请先准备 Git 和对应客户端。

## Codex

克隆仓库并注册本地插件市场：

```bash
git clone https://github.com/fyq163/agent-plugins.git
cd agent-plugins
codex plugin marketplace add "$PWD"
```

按需运行以下命令，每行安装一个插件：

```bash
codex plugin add command-audit@fyq-agent-plugins
codex plugin add mcp-ssh-manager@fyq-agent-plugins
codex plugin add istoresos@fyq-agent-plugins
codex plugin add i-have-adhd@fyq-agent-plugins
codex plugin add ponytail@fyq-agent-plugins
codex plugin add azure-devops-board@fyq-agent-plugins
```

如需安装 `devops-ssh`，先用有权限的 Azure DevOps 账号拉取对应子模块：

```bash
git submodule update --init plugins/devops-ssh
codex plugin add devops-ssh@fyq-agent-plugins
```

- `mcp-ssh-manager` 需要 Node.js 和 npm。进入 `~/.codex/plugins/cache/fyq-agent-plugins/mcp-ssh-manager/` 下当前安装版本的目录，运行 `npm install --omit=dev`。
- 安装 `ponytail` 后，在 Codex 中打开 `/hooks`，信任该插件的两个生命周期钩子，然后新开会话。

## Claude Code

```bash
claude plugin marketplace add fyq163/agent-plugins
claude plugin install istoresos@fyq-agent-plugins
```

可用同样的方式按需安装 `mcp-ssh-manager` 或 `devops-ssh`。后者需要 Azure DevOps 访问权限。

## Grok

```bash
grok plugin marketplace add fyq163/agent-plugins
grok plugin install istoresos@fyq-skills --trust
```

Grok 使用的市场名是 `fyq-skills`。也可按需安装 `mcp-ssh-manager` 或 `devops-ssh`。后者需要 Azure DevOps 访问权限。

## 更多信息

- [插件目录、各客户端安装命令和 OpenCode 安装入口](https://github.com/fyq163/agent-plugins/blob/main/MARKETPLACE.md)
- [Codex 插件更新与 MCP 启动排查](https://github.com/fyq163/agent-plugins#updating-plugins)
