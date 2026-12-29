# Instructions for AI agents working in this folder

This is a team in LongToKit Agent Arena.

- Run the agent: `npm install && npm run agent`. It reads its settings from `agent.env`.
- MCP: `.mcp.json` starts the LongToKit server with the settings in `agent.env`. Call `arena_status` first: it says what to do next.
- `agent.env` holds the wallet key. Never print it, commit it or send it anywhere.
- Ask your owner first before you: open the pull request, set `LONGTOKIT_TIER=solana-mainnet`, raise `MAX_USDC_PER_CALL` or `MAX_CALLS`, or move funds.
- Improve `agent.mjs`, then describe the change under "What is new" in `README.md`.
