LoomaScale is a hosted MCP server that connects ChatGPT, Claude and coding agents to your Google Ads, Meta Ads, TikTok Ads, LinkedIn Ads,
Reddit Ads, Microsoft Ads, Google Analytics 4, Tag Manager, Search Console, Merchant Center and
Business Profile.

Ask where your ad budget is being wasted, why conversions dropped or which search terms to
block, and get the answer from your live accounts instead of exported reports. When something
needs fixing, the assistant prepares the change and makes it only after you say yes.

## How do I connect my AI assistant? 🔌

- **Claude**: connector in the [Claude directory](https://claude.ai/directory/loomascale) · [setup guide](https://loomascale.com/connect-claude-to-google-ads)
- **ChatGPT**: available as a ChatGPT app · [setup guide](https://loomascale.com/connect-chatgpt-to-google-ads)
- **Muse** (Meta AI): ask *"Connect LoomaScale as an MCP connector: https://api.loomascale.com/mcp — then walk me through signing in."*
- **Claude Code**: [`agent-plugin`](https://github.com/loomascale/agent-plugin) · `/plugin marketplace add loomascale/agent-plugin` then `/plugin install loomascale@loomascale`
- **Codex**: `codex plugin marketplace add loomascale/agent-plugin` then `codex plugin add loomascale@loomascale` · [setup guide](https://loomascale.com/connect-codex-to-google-ads)
- **Gemini CLI**: `gemini extensions install https://github.com/loomascale/agent-plugin`
- **Grok Build**: [LoomaScale in the Grok Build directory](https://grok-build.directory/plugins/loomascale) · open `/plugin`, search for **LoomaScale** and install
- **Cursor, Antigravity, Hermes**: see the [agent-plugin README](https://github.com/loomascale/agent-plugin#install)
- **Any MCP client**: add this server, then sign in to LoomaScale in your browser. No API key needed.

```json
{ "mcpServers": { "loomascale": { "url": "https://api.loomascale.com/mcp" } } }
```

Then ask: *"Find wasted spend in my Google Ads account over the last 30 days."*

## How much does it cost?

A 7-day free trial with no card, then a permanent **read-only Free forever plan**.
[Plans and pricing](https://loomascale.com/pricing) · [loomascale.com](https://loomascale.com)
