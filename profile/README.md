LoomaScale is a hosted MCP server that connects ChatGPT, Claude and coding agents to your Google Ads, Meta Ads, TikTok Ads, LinkedIn Ads,
Reddit Ads, Microsoft Ads, Google Analytics 4, Tag Manager, Search Console, Merchant Center and
Business Profile.

Ask where your ad budget is being wasted, why conversions dropped or which search terms to
block, and get the answer from your live accounts instead of exported reports. When something
needs fixing, the assistant prepares the change and makes it only after you say yes, and it
can never set a daily budget above the limit you choose.

## How do I connect my AI assistant? 🔌

- **Claude**: connector in the [Claude directory](https://claude.ai/directory/loomascale) · [setup guide](https://loomascale.com/connect-claude-to-google-ads)
- **ChatGPT**: available as a ChatGPT app · [setup guide](https://loomascale.com/connect-chatgpt-to-google-ads)
- **Claude Code**: [`agent-plugin`](https://github.com/loomascale/agent-plugin) · `/plugin marketplace add loomascale/agent-plugin` then `/plugin install loomascale@loomascale`
- **Codex**: `codex plugin marketplace add loomascale/agent-plugin` then `codex plugin add loomascale@loomascale` · [setup guide](https://loomascale.com/connect-codex-to-google-ads)
- **Gemini CLI**: `gemini extensions install https://github.com/loomascale/agent-plugin`
- **Cursor, Grok Build, Antigravity, Hermes**: see the [agent-plugin README](https://github.com/loomascale/agent-plugin#install)
- **Any MCP client**: add this server, then sign in to LoomaScale in your browser. No API key needed.

```json
{ "mcpServers": { "loomascale": { "url": "https://api.loomascale.com/mcp" } } }
```

Then ask: *"Find wasted spend in my Google Ads account over the last 30 days."*

## Which parts are open source? 🛠️

| Repository | What it is |
|---|---|
| [agent-plugin](https://github.com/loomascale/agent-plugin) | Plugins and skills for Claude Code, Codex, Cursor, Gemini CLI, Antigravity and Grok Build: waste audits, budget pacing, conversion tracking checks, paused campaign drafts |
| [ads-mcp](https://github.com/loomascale/ads-mcp) | Self-hostable MCP server for Google Ads, with spend guardrails enforced server-side. Run it with `docker compose up` |
| [ad-events](https://github.com/loomascale/ad-events) | One `event_id` across browser pixels and server Conversions APIs, so Meta, Google Ads and ChatGPT Ads count each conversion once. `npm install ad-events` |

## How much does it cost?

A 7-day free trial with no card, then a permanent read-only Free plan.
[Plans and pricing](https://loomascale.com/pricing) · [loomascale.com](https://loomascale.com)
