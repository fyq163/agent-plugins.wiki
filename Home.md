# Install FYQ Agent Plugins

Choose the section for your client. Codex, Claude Code, and Grok use the marketplace. OpenCode uses the dedicated installer for `mcp-ssh-manager`.

## Codex

Clone the repository and register the local marketplace.

```bash
git clone https://github.com/fyq163/agent-plugins.git
cd agent-plugins
codex plugin marketplace add "$PWD"
```

Run the command for each plugin you want.

```bash
codex plugin add command-audit@fyq-agent-plugins
codex plugin add mcp-ssh-manager@fyq-agent-plugins
codex plugin add istoresos@fyq-agent-plugins
codex plugin add i-have-adhd@fyq-agent-plugins
codex plugin add ponytail@fyq-agent-plugins
codex plugin add azure-devops-board@fyq-agent-plugins
```

To install `devops-ssh`, initialize its submodule from the checkout using an account with access to the Azure DevOps repository.

```bash
git submodule update --init plugins/devops-ssh
codex plugin add devops-ssh@fyq-agent-plugins
```

- For `mcp-ssh-manager`, install Node.js and npm, then run `npm install --omit=dev` from the installed version directory under `~/.codex/plugins/cache/fyq-agent-plugins/mcp-ssh-manager/`.
- After installing `ponytail`, open `/hooks` in Codex, trust the two lifecycle hooks, and start a new thread.

## Claude Code

Register the marketplace, then run the install commands for the plugins you want. Installing `devops-ssh` requires access to its Azure DevOps repository.

```bash
claude plugin marketplace add fyq163/agent-plugins

claude plugin install istoresos@fyq-agent-plugins
claude plugin install mcp-ssh-manager@fyq-agent-plugins
claude plugin install devops-ssh@fyq-agent-plugins
```

## Grok

Register the marketplace, then use its Grok marketplace name, `fyq-skills`, in the install commands. Installing `devops-ssh` requires access to its Azure DevOps repository.

```bash
grok plugin marketplace add fyq163/agent-plugins

grok plugin install istoresos@fyq-skills --trust
grok plugin install mcp-ssh-manager@fyq-skills --trust
grok plugin install devops-ssh@fyq-skills --trust
```

## OpenCode

Install a version of OpenCode that supports V2 plugins and make sure `node` is on your PATH. Download and run the upstream installer for `mcp-ssh-manager`.

```bash
curl -fsSL https://raw.githubusercontent.com/fyq163/mcp-ssh-manager-as-plugins/codex-oc-plugins/scripts/install-opencode.sh -o install-opencode.sh
bash install-opencode.sh
```

Restart OpenCode after installation. The installer places the server and TUI components in `~/.config/opencode/plugins/mcp-ssh-manager/` by default and records the Node.js executable path. The package requires neither an npm install step nor a separate MCP configuration entry. [Upstream installer](https://github.com/fyq163/mcp-ssh-manager-as-plugins/blob/codex-oc-plugins/scripts/install-opencode.sh)

## More information

- [Plugin catalog and setup notes](https://github.com/fyq163/agent-plugins/blob/main/MARKETPLACE.md)
- [Updating Codex plugins and troubleshooting MCP startup](https://github.com/fyq163/agent-plugins#updating-plugins)
