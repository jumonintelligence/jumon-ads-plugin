# Jumon Ads Plugin

[![Glama MCP score](https://glama.ai/mcp/connectors/com.jumonintelligence/ads/badges/score.svg)](https://glama.ai/mcp/connectors/com.jumonintelligence/ads) [![mcptry](https://mcptry.com/badge/com.jumonintelligence/ads)](https://mcptry.com/servers/com.jumonintelligence/ads)

Listed on: [Claude directory](https://claude.ai/directory/jumon-intelligence) · [mcpservers.org](https://mcpservers.org/servers/jumonintelligence-com)

Connect Claude and Cowork directly to your ad accounts — LinkedIn, Google Ads, Meta, Microsoft Advertising, and Reddit — through [Jumon Intelligence](https://jumonintelligence.com?utm_source=github&utm_medium=readme), the ad platform access layer for AI agents.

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

Before installing, connect your ad accounts at [jumonintelligence.com](https://jumonintelligence.com?utm_source=github&utm_medium=readme) so Claude has something to read and act on.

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

Jumon connects to LinkedIn Ads, Google Ads, Meta, Microsoft Advertising, Reddit Ads, and Google Analytics 4, with new platforms added over time. Meta Ads is read-only for now. Google Analytics 4 is a read-only reporting connection. On LinkedIn, Google Ads, Microsoft Advertising, and Reddit, writes wait for your approval. Rather than a static table here (which would go stale the moment capability changes), just ask Claude — after installing, "which ad platforms can you connect to?" or "what can you do on \[platform\]?" gets you the live, current answer straight from Jumon.

## Example prompts

Writes wait for approval before anything changes. Meta Ads and Google Analytics 4 are read-only. A scheduled report analyzes and notifies only.

### Google Ads

- "How are my Search campaigns pacing this month?"
- "Which Performance Max campaigns spent the most in the last 30 days?"
- "Draft a Search campaign with ad groups, keywords, and ads, and leave it paused until I approve."
- "Raise the daily budget on the Search campaigns that are under their target. Wait for my approval before anything changes."

### Meta Ads (read-only)

- "How did Facebook and Instagram delivery look over the last 30 days?"
- "Which Meta creatives spent the most, and how did they perform?"
- "What audiences are attached to the active campaigns?"
- "Which pixels are on this ad account?"

### LinkedIn Ads

- "How is this LinkedIn account pacing against budget this month?"
- "Which companies engaged with our ads in the last 30 days?"
- "Audit this LinkedIn account and rank the setup issues."
- "Build a saved audience for CFOs and VPs of Finance. Show the draft and wait for my approval before creating it."

### Microsoft Advertising

- "How did Microsoft Advertising perform over the last 30 days?"
- "Compare Bing and Google for the same dates."
- "Check conversion tracking on the Microsoft account."
- "Draft budget changes for the campaigns that are off pace. Wait for my approval before anything changes."

### Reddit Ads

- "How is Reddit delivery across the connected accounts this month?"
- "Which Reddit campaigns and posts are paused?"
- "Show spend and results for the active Reddit campaigns over the last 14 days."
- "Draft a paused Reddit campaign. Wait for my approval before anything is created."

### Google Analytics 4

- "Which GA4 properties are connected?"
- "Run a traffic-acquisition report for the last 30 days."
- "What were sessions, key events, and revenue last month?"
- "How do sessions and key events break down by channel for the last 14 days?"

### Cross-platform

- "How is spend and pacing across every connected account this month?"
- "Compare LinkedIn, Google Ads, Meta, Microsoft Advertising, and Reddit for the last 30 days."
- "Which accounts are off pace, and which campaigns are driving it? Propose budget and bid updates, leave Meta read-only, and wait for my approval before anything changes."
- "Set up a weekday email that flags pacing problems. Report only, and do not change live ads."

## Who this is for

Anyone connecting an AI assistant to ad accounts: marketers, in-house teams, founders, and agencies. The assistant reads live account data and, with approval, can make changes.

## FAQ

### What is the Jumon MCP server?

It is Jumon's remote connector. The client lists tools, loads schemas, and runs reads or writes through Jumon's gateway. The server URL is `https://mcp.jumonintelligence.com/mcp`. This repository is the Claude plugin: it points Claude at that server and adds the paid-media skills listed above. Setup: [Jumon MCP](https://jumonintelligence.com/mcp?utm_source=github&utm_medium=readme).

### Which AI clients work with Jumon?

Claude, ChatGPT, Cursor, Grok, Gemini, Copilot, Perplexity, Jumon chat, and any other MCP client. The OAuth connection, the tools, and the write-approval policy are the same in each client. Claude users add Jumon from the [Claude directory](https://claude.ai/directory/jumon-intelligence). Details: [Jumon MCP](https://jumonintelligence.com/mcp?utm_source=github&utm_medium=readme).

### Can the AI change my campaigns without approval?

No. A person approves every write before it goes live. Writes wait in Always Ask mode, and a successful write is recorded in the change log. Scheduled automations never change live ads.

### Is Meta Ads supported?

Yes. Jumon can read Facebook and Instagram delivery, creatives, audiences, and pixels. Meta Ads is read-only for now. Guide: [Connect Claude to Meta Ads](https://jumonintelligence.com/guides/connect-claude-to-meta-ads?utm_source=github&utm_medium=readme).

### Do I need to be an agency?

No. Jumon is for anyone connecting an AI assistant to ad accounts: marketers, in-house teams, founders, and agencies.

### How much does it cost?

The price is flat at any ad spend. On the [pricing page](https://jumonintelligence.com/pricing?utm_source=github&utm_medium=readme), Connect is free: unlimited reads, 50 write actions in the first week, then 15 every week. Annual billing saves 20%. On the annual view the page lists Starter at $79/month ($948/year), Growth at $199/month ($2,388/year), and Scale at $479/month ($5,748/year). Monthly prices on the same page are $99, $249, and $599. Starter and above include unlimited writes, and a write still waits for approval. Above 500 accounts, the heading is "Unlimited accounts, unlimited seats, talk to us."

### How do I disconnect?

Disconnect the platform in the Jumon dashboard, or revoke Jumon's app in the ad platform's account permissions. Disconnecting deletes that connection's OAuth tokens and identity snapshot. Encrypted response payloads for that connection are deleted after 30 days if you do not reconnect. Details: [Privacy Policy](https://jumonintelligence.com/privacy?utm_source=github&utm_medium=readme) and [Data Processing Agreement](https://jumonintelligence.com/dpa?utm_source=github&utm_medium=readme).

### Is Google Analytics 4 supported?

Yes. Google Analytics 4 is a read-only reporting connection on its own Google OAuth client. GA4 properties count toward the connected-account cap on each plan. See [pricing](https://jumonintelligence.com/pricing?utm_source=github&utm_medium=readme).

## Security

How sign-in, ad-account access, write approval, data handling, disconnecting, and vulnerability reports work: [SECURITY.md](SECURITY.md).

## Learn more

- [Jumon Intelligence](https://jumonintelligence.com?utm_source=github&utm_medium=readme) — connect your ad accounts
- [Security](SECURITY.md) — access, approval, data handling, and how to report a vulnerability
- [jumon-mcp](https://github.com/jumonintelligence/jumon-mcp) — the open architecture behind the MCP server this plugin connects to (facade tools, provider adapters, docs)

## License

MIT — see [LICENSE](LICENSE).
