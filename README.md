# Jumon Ads Plugin

[![Glama MCP score](https://glama.ai/mcp/connectors/com.jumonintelligence/ads/badges/score.svg)](https://glama.ai/mcp/connectors/com.jumonintelligence/ads) [![mcptry](https://mcptry.com/badge/com.jumonintelligence/ads)](https://mcptry.com/servers/com.jumonintelligence/ads)

Listed on: [Claude directory](https://claude.ai/directory/jumon-intelligence) · [mcpservers.org](https://mcpservers.org/servers/jumonintelligence-com)

Connect Claude and Cowork to your ad accounts through [Jumon Intelligence](https://jumonintelligence.com?utm_source=github&utm_medium=readme). This repo is the Claude plugin. It points Claude at `https://mcp.jumonintelligence.com/mcp` and adds the skills below.

> "How are my campaigns doing this month?"
> "Pause the LinkedIn campaigns that are overspending."
> "Which search terms should become negatives?"

## Install

No terminal. Use the Claude or Cowork app.

1. Open **Customize**, then **Plugins**.
2. Click **Add marketplace**.
3. Paste `jumonintelligence/jumon-ads-plugin`.
4. Install **jumon-ads**.
5. Sign in with your Jumon account. This is the same sign-in as the Jumon dashboard.

Connect your ad accounts at [jumonintelligence.com](https://jumonintelligence.com?utm_source=github&utm_medium=readme) first, so Claude has an account to read.

## Other clients

The server is `https://mcp.jumonintelligence.com/mcp`. It uses streamable HTTP. Sign in when the client asks. A person approves every write. Meta Ads is read-only for now.

- **Claude.** Add Jumon from the [Claude directory](https://claude.ai/directory/jumon-intelligence) and sign in. Walkthrough: [Connect Claude to Google Ads](https://jumonintelligence.com/guides/connect-claude-to-google-ads?utm_source=github&utm_medium=readme).
- **ChatGPT.** On the web, open Plugins and click +. Choose Add custom MCP server. Enter a name and `https://mcp.jumonintelligence.com/mcp`. Choose OAuth, accept the risk warning, and create the plugin. Business, Enterprise, and Edu get full read and write. On Business, only workspace admins and owners can add it. Pro is read-only. Walkthrough: [Connect ChatGPT to Google Ads](https://jumonintelligence.com/guides/connect-chatgpt-to-google-ads?utm_source=github&utm_medium=readme).
- **Cursor, Grok, Gemini, Copilot, and Perplexity.** Add a custom connector with that URL and sign in with Jumon. Setup: [Jumon MCP](https://jumonintelligence.com/mcp?utm_source=github&utm_medium=readme).

Jumon chat uses the same accounts.

## Skills

`plugins/jumon-ads/.mcp.json` points Claude at the live server.

### Cross-platform

| Skill | What it does |
|---|---|
| `ad-performance-review` | Spend, pacing, and what needs a decision for a period |
| `budget-pacing-and-optimization` | Pause, resume, or change a bid or budget |
| `morning-account-check` | What broke since yesterday |
| `client-report-writer` | A client-ready month: results, changes, and what is next |
| `wasted-spend-finder` | Spend with no result, ranked in dollars, plus a draft fix |
| `new-client-audit` | First-week plan. Top fixes, then the detail |
| `budget-allocation-planner` | Where the next dollar should move. Draft only |

### LinkedIn

| Skill | What it does |
|---|---|
| `linkedin-account-audit` | Settings, bids, audiences, offers, forms, and measurement |
| `linkedin-audience-builder` | Saved audiences from real job titles. Draft before anything is created |
| `linkedin-abm-company-list` | Engaged companies, filtered to the ICP, as a list for sales |
| `linkedin-icp-click-check` | Spend and clicks that miss the stated ICP |
| `linkedin-lead-form-doctor` | Form friction, junk leads, and a draft revision |
| `linkedin-bid-and-pacing-check` | Delivery, pacing, and bids versus the suggested range |
| `linkedin-creative-fatigue` | Tired, watch, too early, or fine, plus a refresh brief |

### Google Ads

| Skill | What it does |
|---|---|
| `google-search-term-miner` | Queries sorted into keep, review, and exclude |
| `google-negative-keyword-builder` | Negatives that do not block a converting keyword |
| `google-conversion-setup-check` | Whether bidding uses the right conversion actions |
| `google-bid-target-audit` | tCPA and tROAS targets versus actuals |
| `google-campaign-plan` | A Search plan from a product or landing page. Nothing is created |
| `google-rsa-writer` | Headlines and descriptions. Character counts come from the tool schema |
| `google-pmax-search-terms` | What Performance Max is matching, and a draft exclusion list |

### Microsoft Advertising

| Skill | What it does |
|---|---|
| `microsoft-negatives-sync` | Google negatives missing in Microsoft |
| `microsoft-recommendations-triage` | Accept, test, or ignore each recommendation |
| `microsoft-auction-insights` | Impression share, overlap, and outranking, this period against the last |

### Meta

| Skill | What it does |
|---|---|
| `meta-account-health` | Delivery errors, opportunity score, and Pixel or Conversions API quality |
| `meta-creative-fatigue` | Tired, watch, too early, or fine |
| `meta-breakdown-explorer` | Results by age, placement, device, and region |
| `meta-audience-planner` | Custom, lookalike, and interest drafts. Nothing is created |

### Reddit

| Skill | What it does |
|---|---|
| `reddit-performance-check` | Status, bids versus suggestions, and a draft change list |

### GA4

| Skill | What it does |
|---|---|
| `ga4-landing-page-check` | Ad clicks versus sessions, engagement, and key events |
| `ga4-conversion-reconciliation` | Platform conversions beside GA4 key events, and a likely cause for each gap |

`morning-account-check` is what broke since yesterday. `ad-performance-review` is the review for a period. `budget-pacing-and-optimization` applies a pause, a bid, or a budget. `budget-allocation-planner` only drafts that move. `google-search-term-miner` sorts queries. `google-negative-keyword-builder` turns the excludes into negatives. `new-client-audit` combines these checks for a new client. `linkedin-audience-builder` drafts a saved audience, then `budget-pacing-and-optimization` applies it.

## Platforms

Jumon connects to LinkedIn Ads, Google Ads, Meta, Microsoft Advertising, Reddit Ads, and Google Analytics 4. New platforms are added over time. Meta Ads is read-only for now. Google Analytics 4 is a read-only reporting connection. On LinkedIn, Google Ads, Microsoft Advertising, and Reddit, a write waits for your approval. Ask Claude "which ad platforms can you connect to?" for the live list.

## Example prompts

A write waits for your approval. Meta Ads and Google Analytics 4 are read-only. A scheduled report analyzes and notifies. It does not change live ads.

**Google Ads**

- "How are my Search campaigns pacing this month?"
- "Draft a Search campaign and leave it paused until I approve."

**Meta Ads**

- "How did Facebook and Instagram delivery look over the last 30 days?"
- "Which Meta creatives spent the most?"

**LinkedIn Ads**

- "How is this LinkedIn account pacing against budget this month?"
- "Which companies engaged with our ads in the last 30 days?"

**Microsoft Advertising**

- "How did Microsoft Advertising perform over the last 30 days?"
- "Draft budget changes for the campaigns that are off pace. Wait for my approval."

**Reddit Ads**

- "How is Reddit delivery across the connected accounts this month?"
- "Draft a paused Reddit campaign. Wait for my approval before anything is created."

**Google Analytics 4**

- "Which GA4 properties are connected?"
- "What were sessions, key events, and revenue last month?"

**More than one platform**

- "How is spend and pacing across every connected account this month?"
- "Which accounts are off pace? Leave Meta read-only, and wait for my approval before anything changes."

## FAQ

### What is the Jumon MCP server?

It is Jumon's remote connector. The client lists tools, loads schemas, and runs reads or writes through Jumon. The server URL is `https://mcp.jumonintelligence.com/mcp`. This repo points Claude at that server and adds the skills above. Setup: [Jumon MCP](https://jumonintelligence.com/mcp?utm_source=github&utm_medium=readme).

### Which AI clients work with Jumon?

Claude, ChatGPT, Cursor, Grok, Gemini, Copilot, Perplexity, Jumon chat, and any other MCP client. Sign-in, tools, and write approval are the same in each client. Claude users add Jumon from the [Claude directory](https://claude.ai/directory/jumon-intelligence). Details: [Jumon MCP](https://jumonintelligence.com/mcp?utm_source=github&utm_medium=readme).

### Can the AI change my campaigns without approval?

No. A person approves every write before it goes live. Writes wait in Always Ask mode. A successful write is recorded in the change log. Scheduled automations never change live ads.

### Is Meta Ads supported?

Yes. Jumon can read Facebook and Instagram delivery, creatives, audiences, and pixels. Meta Ads is read-only for now. Guide: [Connect Claude to Meta Ads](https://jumonintelligence.com/guides/connect-claude-to-meta-ads?utm_source=github&utm_medium=readme).

### Do I need to be an agency?

No. Jumon is for marketers, in-house teams, founders, and agencies.

### How much does it cost?

The price does not change with ad spend. Annual billing saves 20%. Starter and above include unlimited writes. A write still waits for approval. Above 500 accounts, the pricing page says "Unlimited accounts, unlimited seats, talk to us."

| Plan | Monthly | Annual |
|---|---|---|
| Connect | Free | Free |
| Starter | $99 | $79 a month, $948 a year |
| Growth | $249 | $199 a month, $2,388 a year |
| Scale | $599 | $479 a month, $5,748 a year |

Connect includes unlimited reads, 50 write actions in the first week, then 15 a week. See [pricing](https://jumonintelligence.com/pricing?utm_source=github&utm_medium=readme).

### How do I disconnect?

Disconnect the platform in the Jumon dashboard, or revoke Jumon's app in the ad platform's account permissions. Disconnecting deletes that connection's OAuth tokens and identity snapshot. Encrypted response payloads for that connection are deleted after 30 days if you do not reconnect. Details: [Privacy Policy](https://jumonintelligence.com/privacy?utm_source=github&utm_medium=readme) and [Data Processing Agreement](https://jumonintelligence.com/dpa?utm_source=github&utm_medium=readme).

### Is Google Analytics 4 supported?

Yes. Google Analytics 4 is a read-only reporting connection on its own Google sign-in. GA4 properties count toward the connected-account cap on each plan. See [pricing](https://jumonintelligence.com/pricing?utm_source=github&utm_medium=readme).

## Security

Sign-in, ad-account access, write approval, data handling, disconnecting, and vulnerability reports: [SECURITY.md](SECURITY.md).

## Learn more

- [Jumon Intelligence](https://jumonintelligence.com?utm_source=github&utm_medium=readme). Connect your ad accounts.
- [Security](SECURITY.md). Access, approval, data handling, and how to report a vulnerability.
- [jumon-mcp](https://github.com/jumonintelligence/jumon-mcp). The MCP server this plugin connects to.

## License

MIT. See [LICENSE](LICENSE).
