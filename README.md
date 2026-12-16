<p align="center"><img src="assets/logo.png" width="96" height="96" alt="Tetri"></p>

[![mcptry](https://mcptry.com/badge/io.github.tetri-app/tetri)](https://mcptry.com/servers/io.github.tetri-app/tetri)

# Tetri Agent Plugin

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-tetri-app-agent-plugin-22302a44/badge.svg)](https://www.tensorblock.co/mcp/servers/github-tetri-app-agent-plugin-22302a44)

This plugin connects your Tetri workspace to AI coding and desktop agents
through the Tetri MCP server at `https://api.tetri.app/mcp`. It ships one
shared skill (`skills/tetri/SKILL.md`) with the workflows for recording,
categorizing, correcting and deleting transactions safely. The agent can read
wallets, balances, transactions, budgets, goals, recurring transactions,
reports and imports, and makes every write only after you confirm it.

You sign in to Tetri in the browser via OAuth 2.1 (PKCE + Dynamic Client
Registration). The plugin holds no token and asks for none.

Programmatic access is a Pro feature. You can allow the connection earlier; it
starts working once the workspace has Pro.

## Claude Code

```bash
claude plugin marketplace add tetri-app/agent-plugin
claude plugin install tetri@tetri
```

Start Claude Code, run `/mcp`, choose `tetri` and then Authenticate. The
browser opens the Tetri page "Connect an app to Tetri". Sign in, choose the
workspace, check the access and click Allow. Claude Code keeps the access in
the system credential store and renews it by itself.

## OpenAI Codex

```bash
codex plugin marketplace add tetri-app/agent-plugin
codex plugin add tetri@tetri
codex mcp login tetri
```

The last command opens the same Tetri page in the browser. Add `--no-browser`
to get the address and open it yourself.

Codex asks before each tool call when `default_tools_approval_mode` is
`prompt`. Set a per-tool `approval_mode` of `prompt` for `create_transaction`,
`update_transaction` and `delete_transaction` so every write needs your yes.

## Google Antigravity

```bash
agy plugin install https://github.com/tetri-app/agent-plugin
```

Once installed, Antigravity enables the plugin and prompts you to sign in to
Tetri in the browser when its MCP server connects. Works across Antigravity
App, Antigravity CLI, Antigravity IDE and Remote Agents.

## Cursor

Install from the Cursor Marketplace (or load this repository as a local
plugin), then enable `tetri` in **Settings → Tools & MCP** to complete the
browser OAuth sign-in.

## Gemini CLI

```bash
gemini extensions install https://github.com/tetri-app/agent-plugin
```

Gemini CLI discovers the OAuth 2.1 configuration automatically from
`https://api.tetri.app/mcp` and prompts you to sign in in the browser.

## GitHub Copilot CLI

```bash
copilot plugin marketplace add tetri-app/agent-plugin
copilot plugin install tetri@tetri
```

## Access

The access covers one workspace and is no wider than your permissions in it.
To give the agent more, sign in again and allow the wider access. To use a
second workspace, add a second server entry with another name and sign in to
that workspace.

Connected apps are listed in Tetri settings, under API & MCP. Revoke closes the
access at once.

## Without a browser

A client that cannot sign in through a browser can use an MCP key instead.
Create the key in Tetri settings, under API & MCP. Tetri then shows the
commands with the environment variable `TETRI_API_TOKEN` in place of the token.

The skill also works on its own. Copy `skills/tetri` into `.agents/skills` of a
repository or into `$HOME/.agents/skills`, and into `.claude/skills` for Claude
Code.

## Use

Ask in plain words: "What is my balance in each wallet?", "Show last month's
spending by category", "Record 12.50 for lunch yesterday, paid from my card".
The agent shows the parsed transaction and waits for a clear yes before it
records anything.

## Versions

All plugin manifests (`plugin.json`, `.antigravity-plugin/plugin.json`,
`.claude-plugin/plugin.json`, `.codex-plugin/plugin.json`,
`.cursor-plugin/plugin.json`, `gemini-extension.json`, and `server.json`) carry
the same SemVer number. Users get an update only when the number changes.
[CHANGELOG.md](CHANGELOG.md) lists each change.

The official MCP Registry entry is `server.json`. Pushing a `v*` tag to
`tetri-app/agent-plugin` publishes it automatically through GitHub Actions OIDC
(`.github/workflows/publish-mcp-registry.yml`).

## License

[Apache-2.0](LICENSE). The license covers the plugin files. It grants no right
to the Tetri name or logo beyond naming the service the plugin connects to.
