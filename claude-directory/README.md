# Tetri

This plugin connects your Tetri workspace to Claude through the Tetri remote
MCP server at `https://api.tetri.app/mcp` and adds one skill (`tetri`) with the
workflows for recording, categorizing, correcting and deleting transactions
safely.

## What it does

- Read wallets, accounts, current balances, transactions, budgets, goals,
  recurring rules, reports, insights and import history.
- Draft and record a new transaction from plain words after showing you the
  parsed fields and waiting for your confirmation.
- Categorize, correct or delete transactions guarded by optimistic revision
  checks and explicit confirmation before every write.

## Sign-in and data handling

- You sign in to Tetri in the browser via OAuth 2.1 (PKCE and Dynamic Client
  Registration). The plugin stores no token and executes no local code.
- Data is sent only to `https://api.tetri.app/mcp` for the single workspace you
  authorize, within the scopes you grant on the Tetri consent page.
- Revoking the app in Tetri settings under API & MCP closes access at once.
- Programmatic access is a Pro feature. You can connect earlier; tools start
  working once the workspace has Pro.
- Privacy policy: https://tetri.app/privacy
- Terms of service: https://tetri.app/terms
- Documentation: https://tetri.app/docs/api

## Example prompts

- "What is my balance in each wallet?"
- "How did my spending this month compare with last month?"
- "Record 12.50 for lunch today, paid from my card"

## License

Apache-2.0. See [LICENSE](LICENSE).
