# Jumon Ads Plugin

[![Glama MCP score](https://glama.ai/mcp/connectors/com.jumonintelligence/ads/badges/score.svg)](https://glama.ai/mcp/connectors/com.jumonintelligence/ads) [![mcptry](https://mcptry.com/badge/com.jumonintelligence/ads)](https://mcptry.com/servers/com.jumonintelligence/ads)

Listed on: [Claude directory](https://claude.ai/directory/jumon-intelligence) · [Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=com.jumonintelligence/ads) · [mcpservers.org](https://mcpservers.org/servers/jumonintelligence-com)

Connect Claude and Cowork directly to your ad accounts — LinkedIn, Google Ads, Meta, Microsoft Advertising, and Reddit — through [Jumon Intelligence](https://jumonintelligence.com), the ad platform access layer for AI agents.

This repository is a **Claude plugin marketplace**. It bundles:

- A reference to the **Jumon MCP server** (`https://mcp.jumonintelligence.com/mcp`) — the live tool surface Claude calls to read and act on your ad accounts
- **Skills** that teach Claude how to use those tools well: cross-platform performance review, budget pacing / optimization judgment, and scheduled automations

Install once, then just ask Claude things like:

> "How are my campaigns doing this month?"
> "Pause the LinkedIn campaigns that are overspending"
> "Compare LinkedIn vs Meta performance for the last 30 days"
> "Set up a daily email that flags CAC spikes"

## Install

No terminal required — this works entirely from the Claude or Cowork web/desktop UI.

1. In Claude, open **Customize → Plugins**.
2. Click **Add marketplace**.
3. Paste: `jumonintelligence/jumon-ads-plugin`
4. Find **jumon-ads** in the list and click **Install**.
5. Sign in with your Jumon account when prompted — this is the same OAuth flow used to connect ad accounts in the Jumon dashboard.

Before installing, connect your ad accounts at [jumonintelligence.com](https://jumonintelligence.com) so Claude has something to read and act on.

## Use Jumon in other AI clients

This repository is the Claude plugin. The remote MCP server is `https://mcp.jumonintelligence.com/mcp` (streamable HTTP). Sign in with your Jumon account when the client asks. A person approves every write. Meta Ads is read-only for now.

- **Claude** — Add Jumon from the [Claude directory](https://claude.ai/directory/jumon-intelligence) and sign in. Walkthrough: [Connect Claude to Google Ads](https://jumonintelligence.com/guides/connect-claude-to-google-ads?utm_source=github&utm_medium=readme).
- **ChatGPT** — On the web, open Plugins, click +, and choose Add custom MCP server. Enter a name and `https://mcp.jumonintelligence.com/mcp`, choose OAuth, accept the risk warning, then Create as a plugin. Business and Enterprise/Edu get full read and write (on Business, only workspace admins and owners can add it). Pro is read-only. Walkthrough: [Connect ChatGPT to Google Ads](https://jumonintelligence.com/guides/connect-chatgpt-to-google-ads?utm_source=github&utm_medium=readme).
- **Cursor, Grok, Gemini, Copilot, and Perplexity** — Add a custom connector with the server URL and sign in with Jumon. Setup: [Jumon MCP](https://jumonintelligence.com/mcp?utm_source=github&utm_medium=readme).

Jumon chat uses the same accounts.

## What's included

| Component | Purpose |
|---|---|
| `plugins/jumon-ads/.mcp.json` | Points Claude at the live Jumon MCP server |
| `plugins/jumon-ads/skills/ad-performance-review` | Cross-platform performance and pacing review |
| `plugins/jumon-ads/skills/budget-pacing-and-optimization` | Judgment for pausing, resuming, and adjusting budgets/bids |
| `plugins/jumon-ads/skills/scheduled-automations` | Judgment for creating and managing recurring unattended reports |
| `plugins/jumon-ads/skills/linkedin-account-audit` | Audit of a LinkedIn Ads account's setup against Jumon's LinkedIn playbook |
| `plugins/jumon-ads/skills/linkedin-audience-builder` | Building and updating LinkedIn saved audiences from real job titles, with review before anything is created |

## Skills

| Skill | Description |
|---|---|
| `ad-performance-review` | When the user wants to know how their ad campaigns or accounts are performing — cross-platform spend, pacing, and health checks across LinkedIn, Google Ads, Meta, and Microsoft Advertising. |
| `budget-pacing-and-optimization` | When the user wants to act — pause/resume campaigns or creatives, adjust bids or budgets, and reallocate spend, with guardrails and audit trail built in. |
| `scheduled-automations` | When the user wants a recurring Jumon automation — daily/weekly briefings, delivery conditions, pause/update/delete of saved schedules. |
| `linkedin-account-audit` | When the user wants a LinkedIn Ads account audited: settings, bids, audiences, offers, lead forms, formats and measurement checked against Jumon's LinkedIn playbook, with the fixes ranked. |
| `linkedin-audience-builder` | When the user wants to build or update LinkedIn saved audiences: sources real job titles (CRM, existing account engagement, or a user-supplied list), resolves every targeting facet, and reviews a draft before anything is created. |

Skills reference each other: `ad-performance-review` diagnoses, `budget-pacing-and-optimization` acts interactively, `scheduled-automations` sets up recurring unattended reports. `linkedin-account-audit` checks a LinkedIn account's setup and hands fixes to `budget-pacing-and-optimization`. `linkedin-audience-builder` builds new saved audiences and hands off to `budget-pacing-and-optimization` to apply them to live campaigns.

## Supported platforms

Jumon connects to LinkedIn Ads, Google Ads, Meta, Microsoft Advertising, and Reddit Ads today, with new platforms added over time. Meta Ads is read-only for now. On LinkedIn, Google Ads, Microsoft Advertising, and Reddit, writes wait for your approval. Rather than a static table here (which would go stale the moment capability changes), just ask Claude — after installing, "which ad platforms can you connect to?" or "what can you do on \[platform\]?" gets you the live, current answer straight from Jumon.

## Who this is for

Anyone connecting an AI assistant to ad accounts: marketers, in-house teams, founders, and agencies. The assistant reads live account data and, with approval, can make changes.

## Learn more

- [Jumon Intelligence](https://jumonintelligence.com) — connect your ad accounts
- [jumon-mcp](https://github.com/jumonintelligence/jumon-mcp) — the open architecture behind the MCP server this plugin connects to (facade tools, provider adapters, docs)

## License

MIT — see [LICENSE](LICENSE).
