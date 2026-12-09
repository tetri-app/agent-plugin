# Changelog

Each release names the tool list it ships with. A change to the tool list
raises the version in all plugin manifests and `server.json`, and adds a
heading here.

## 0.4.4

- Added pure-text `claude-directory/` bundle with SVG icon, documentation URL and terms of service URL so Claude Directory automated policy checks inspect every file without binary image or workflow warnings.
- Tools: unchanged from 0.3.0.

## 0.4.3

- Added GitHub Actions OIDC workflow (`.github/workflows/publish-mcp-registry.yml`) with Sigstore verification to publish `server.json` to the Official MCP Registry on tagged releases.
- Tools: unchanged from 0.3.0.

## 0.4.2

- Added privacy policy URL and plugin icon for Claude Directory validation.
- Tools: unchanged from 0.3.0.

## 0.4.0

- Added multi-harness marketplace support across all major agent ecosystems:
  - Portable Agent Plugins 1.0.0 manifest (`plugin.json` with `extensions["com.openai"]`).
  - Google Antigravity manifest (`.antigravity-plugin/plugin.json`) and `mcp_config.json`.
  - Cursor Marketplace manifest (`.cursor-plugin/plugin.json`).
  - Gemini CLI extension manifest (`gemini-extension.json` with `httpUrl` and `dynamic_discovery` OAuth).
  - GitHub Copilot CLI / VS Code marketplace manifest (`.github/plugin/marketplace.json`).
  - Official MCP Registry `server.json` with PNG `icons`.
- Fixed OpenAI `interface.shortDescription` length to comply with the 30-character limit (`"Balances, spending, budgets"`).
- Made plugin descriptions and `README.md` client-agnostic across Claude Code, Cowork, claude.ai, Codex, ChatGPT, Antigravity, Cursor, Gemini CLI and GitHub Copilot.
- Tools: unchanged from 0.3.0.

## 0.3.0

- Needs the Tetri server release that ships these tool shapes.
- `get_report` lists every report and its parameters in its input schema and
  rejects a parameter the chosen report does not take.
- Tool results drop display-only and audit fields (icons, colors, authors,
  sort order, sparklines) and trailing zeros in amounts, so a page fits the
  client's output limit.
- `get_balances` returns balances only: per account, per wallet and workspace
  totals. `list_wallets` keeps the wallet details.
- `list_insights` leaves out onboarding tips.
- `parse_transaction` reads the language of the text when no `locale` is
  given and the text has no letters of the user locale's script, and an exact currency, date or category match is no longer taken
  over by a similar-sounding wallet or account.
- `get_report` `cash_flow_summary` returns a `null` savings rate when income
  is zero or below 1% of expenses.
- The server introduces itself as Tetri with its icon and gives the agent the
  money, write and data rules; the skill keeps the workflows.
- New tools `update_transaction` (category, description, date, account) and
  `delete_transaction`, each guarded by the `revision` read with
  `get_transaction`, behind the new scopes `transactions:update` and
  `transactions:delete`. The skill sorts uncategorized transactions with them.
- Codex shows the Tetri logo, description and example prompts. Licensed under
  Apache-2.0.
- Tools: the names of 0.1.0 plus `update_transaction` and
  `delete_transaction`.

## 0.2.0

- Browser sign-in through OAuth 2.1. The plugin holds no token: Claude Code
  signs in from `/mcp`, Codex with `codex mcp login tetri`.
- Published from `github.com/tetri-app/agent-plugin`.
- Tools: unchanged from 0.1.0.

## 0.1.0

- First release. One skill, `tetri`, and one MCP server entry for each client.
- Tools: `get_workspace_context`, `list_wallets`, `get_wallet`, `get_balances`,
  `list_accounts`, `list_categories`, `list_currencies`, `list_transactions`,
  `get_transaction`, `parse_transaction`, `create_transaction`,
  `get_budget_status`, `list_recurring_rules`, `list_goals`, `list_insights`,
  `get_report`, `list_imports`, `get_import`.
- Token sign-in. Claude Code keeps the token in the system credential store.
  Codex reads `TETRI_API_TOKEN` from the environment.
