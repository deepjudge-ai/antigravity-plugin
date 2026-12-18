# DeepJudge for Antigravity

Search your firm's documents, read sources, and run research tasks using
your DeepJudge account. Available tools depend on your firm's MCP server
and your permissions.

## Connect

1. Ask your DeepJudge administrator for the full HTTPS MCP server URL.
2. Install DeepJudge and enable it in Antigravity's Customizations panel or
   the CLI's `/plugin` menu. Paste the URL when prompted.
3. Sign in to DeepJudge in your browser.

## Example queries

- Find examples in DeepJudge of management fee discounts granted to investors based on the size of their commitment.
- Find side letters in DeepJudge that preserve sovereign immunity for state-owned investors.
- Find most favoured nation (MFN) elections in DeepJudge and show how the sponsor responded to each one.

## Administrator setup

In DeepJudge **Integrations**, create a **Public (PKCE)** OAuth application
with client ID `antigravity` and register both redirect URIs.

- `https://antigravity.google/oauth-callback` (app, IDE, and CLI)
- `https://antigravity.google.com/oauth/callback` (Remote Agents)

Enable MCP for the integration and select the MCP server users should access.
Share its endpoint, for example
`https://firm.example/api/tenants/firm/mcp/default`.
