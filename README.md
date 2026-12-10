# Jumon Ads Plugin

Connect Claude and Cowork directly to your ad accounts — LinkedIn, Google Ads, Meta, Microsoft Advertising, and Reddit — through [Jumon Intelligence](https://jumonintelligence.com), the ad platform access layer for AI agents.

This repository is a **Claude plugin marketplace**. It bundles:

- A reference to the **Jumon MCP server** (`https://mcp.jumonintelligence.com/mcp`) — the live tool surface Claude calls to read and act on your ad accounts
- **Skills** that teach Claude how to use those tools well: audits, search terms and negatives, creative fatigue, budget pacing, client reports, and the judgment for applying bid and budget changes

Install once, then just ask Claude things like:

> "How are my campaigns doing this month?"
> "Pause the LinkedIn campaigns that are overspending"
> "Compare LinkedIn vs Meta performance for the last 30 days"
> "Which search terms should become negatives?"

## Install

No terminal required — this works entirely from the Claude or Cowork web/desktop UI.

1. In Claude, open **Customize → Plugins**.
2. Click **Add marketplace**.
3. Paste: `jumonintelligence/jumon-ads-plugin`
4. Find **jumon-ads** in the list and click **Install**.
5. Sign in with your Jumon account when prompted — this is the same OAuth flow used to connect ad accounts in the Jumon dashboard.

Before installing, connect your ad accounts at [jumonintelligence.com](https://jumonintelligence.com) so Claude has something to read and act on.

## What's included

| Component | Purpose |
|---|---|
| `plugins/jumon-ads/.mcp.json` | Points Claude at the live Jumon MCP server |

### Cross-platform

| Component | Purpose |
|---|---|
| `plugins/jumon-ads/skills/ad-performance-review` | Performance and pacing review for a period |
| `plugins/jumon-ads/skills/budget-pacing-and-optimization` | Judgment for pausing, resuming, and adjusting budgets and bids |
| `plugins/jumon-ads/skills/morning-account-check` | What broke since yesterday across connected accounts |
| `plugins/jumon-ads/skills/client-report-writer` | A month of changes and results as a client-ready report |
| `plugins/jumon-ads/skills/wasted-spend-finder` | Spend that came back with no result |
| `plugins/jumon-ads/skills/new-client-audit` | First-week audit merged into one plan |
| `plugins/jumon-ads/skills/budget-allocation-planner` | Where the next dollar should move |

### LinkedIn

| Component | Purpose |
|---|---|
| `plugins/jumon-ads/skills/linkedin-account-audit` | Setup audit against Jumon's LinkedIn playbook |
| `plugins/jumon-ads/skills/linkedin-audience-builder` | Saved audiences from real job titles, reviewed before anything is created |
| `plugins/jumon-ads/skills/linkedin-abm-company-list` | Engaged companies turned into an ABM list |
| `plugins/jumon-ads/skills/linkedin-icp-click-check` | Who is clicking versus the stated ICP |
| `plugins/jumon-ads/skills/linkedin-lead-form-doctor` | Why a lead form underperforms, and a draft revision |
| `plugins/jumon-ads/skills/linkedin-bid-and-pacing-check` | Whether bids and budgets are set to deliver |
| `plugins/jumon-ads/skills/linkedin-creative-fatigue` | Which LinkedIn ads are tired |

### Google Ads

| Component | Purpose |
|---|---|
| `plugins/jumon-ads/skills/google-search-term-miner` | Every paid query sorted into keep, review, or exclude |
| `plugins/jumon-ads/skills/google-negative-keyword-builder` | A negative list that does not block converting keywords |
| `plugins/jumon-ads/skills/google-conversion-setup-check` | Whether bidding optimizes toward the right actions |
| `plugins/jumon-ads/skills/google-bid-target-audit` | Whether tCPA and tROAS targets match actuals |
| `plugins/jumon-ads/skills/google-campaign-plan` | A Search campaign plan from a product or landing page |
| `plugins/jumon-ads/skills/google-rsa-writer` | RSA headlines and descriptions grounded in what works |
| `plugins/jumon-ads/skills/google-pmax-search-terms` | What Performance Max is matching in search |

### Microsoft Advertising

| Component | Purpose |
|---|---|
| `plugins/jumon-ads/skills/microsoft-negatives-sync` | Google negatives missing in Microsoft |
| `plugins/jumon-ads/skills/microsoft-recommendations-triage` | Which platform recommendations to accept, test, or ignore |
| `plugins/jumon-ads/skills/microsoft-auction-insights` | Competitors and what changed in the auction |

### Meta

| Component | Purpose |
|---|---|
| `plugins/jumon-ads/skills/meta-account-health` | Delivery errors, measurement quality, and opportunity score |
| `plugins/jumon-ads/skills/meta-creative-fatigue` | Which Meta ads are tired |
| `plugins/jumon-ads/skills/meta-breakdown-explorer` | Where results come from by segment |
| `plugins/jumon-ads/skills/meta-audience-planner` | Draft custom, lookalike, and interest audiences |

### Reddit

| Component | Purpose |
|---|---|
| `plugins/jumon-ads/skills/reddit-performance-check` | Campaign status and a draft bid and budget list |

### GA4

| Component | Purpose |
|---|---|
| `plugins/jumon-ads/skills/ga4-landing-page-check` | Ad clicks versus sessions, engagement, and key events |
| `plugins/jumon-ads/skills/ga4-conversion-reconciliation` | Platform conversions versus GA4 key events |

## Skills

### Cross-platform

| Skill | Description |
|---|---|
| `ad-performance-review` | How campaigns are performing over a period: spend, pacing, and what needs a decision, across connected platforms. |
| `budget-pacing-and-optimization` | When the user wants to act: pause or resume, change a bid or budget, and reallocate spend. |
| `morning-account-check` | What broke since yesterday: zero delivery, spikes, and rejected ads. |
| `client-report-writer` | A client-ready month: results versus last period, what changed, and what is next. |
| `wasted-spend-finder` | Money that bought no result, ranked in dollars, with a draft fix. |
| `new-client-audit` | First-week, multi-platform onboarding plan. Top fixes, then the detail. |
| `budget-allocation-planner` | Where the next dollar should go, as a draft reallocation. |

### LinkedIn

| Skill | Description |
|---|---|
| `linkedin-account-audit` | Settings, bids, audiences, offers, forms, formats, and measurement against Jumon's LinkedIn playbook. |
| `linkedin-audience-builder` | Saved audiences from real job titles, with a draft before anything is created. |
| `linkedin-abm-company-list` | Companies that engaged with ads, filtered to the ICP, as a list sales can use. |
| `linkedin-icp-click-check` | Share of spend and clicks landing off the stated ICP. |
| `linkedin-lead-form-doctor` | Form friction, open-to-submit, junk leads, and a draft revised form. |
| `linkedin-bid-and-pacing-check` | Delivery, pacing, and bids versus the suggested range, with a draft change list. |
| `linkedin-creative-fatigue` | Tired, watch, too early, or fine, plus a pause list and a refresh brief. |

### Google Ads

| Skill | Description |
|---|---|
| `google-search-term-miner` | Paid queries sorted into keep, review, and exclude, with cost and conversions. |
| `google-negative-keyword-builder` | Negatives by list or campaign, with match type, that do not block a converting keyword. |
| `google-conversion-setup-check` | Primary versus secondary actions, duplicates, and stale or broken actions. |
| `google-bid-target-audit` | tCPA and tROAS targets versus actuals, and a draft target list. |
| `google-campaign-plan` | Campaign, ad groups, keywords, starter negatives, and an RSA outline. Nothing is created. |
| `google-rsa-writer` | Headlines and descriptions with character counts taken from the tool schema. |
| `google-pmax-search-terms` | Performance Max search themes, brand overlap, and a draft exclusion list. |

### Microsoft Advertising

| Skill | Description |
|---|---|
| `microsoft-negatives-sync` | Google negatives missing on the matching Microsoft campaigns and lists. |
| `microsoft-recommendations-triage` | Each recommendation graded accept, test, or ignore against the account goal. |
| `microsoft-auction-insights` | Impression share, overlap, outranking, and top of page, period over period. |

### Meta

| Skill | Description |
|---|---|
| `meta-account-health` | Delivery errors, opportunity score, and Pixel or Conversions API quality. |
| `meta-creative-fatigue` | Tired, watch, too early, or fine from frequency, CTR, CPM, and CPA. |
| `meta-breakdown-explorer` | Age, gender, placement, platform, device, and region, with thin samples left alone. |
| `meta-audience-planner` | Custom, lookalike, and interest drafts with a size and a reason. Nothing is created. |

### Reddit

| Skill | Description |
|---|---|
| `reddit-performance-check` | Campaign and ad group status, bids versus suggestions, and a draft change list. |

### GA4

| Skill | Description |
|---|---|
| `ga4-landing-page-check` | Ad clicks versus GA4 sessions, engagement, and key events by landing page. |
| `ga4-conversion-reconciliation` | Platform conversions beside GA4 key events, with a likely cause for each gap. |

`morning-account-check` is what broke today. `ad-performance-review` is the performance and pacing review for a period. `budget-pacing-and-optimization` applies pauses, bids, and budgets. `wasted-spend-finder` ranks zero-return spend and hands the deeper cut to the platform skill. `new-client-audit` merges those checks for a new client. `linkedin-account-audit` is the audit when the account is LinkedIn only. `linkedin-audience-builder` drafts saved audiences and hands the apply step to `budget-pacing-and-optimization`. `budget-allocation-planner` drafts where money moves. `budget-pacing-and-optimization` applies that draft. `google-search-term-miner` classifies queries. `google-negative-keyword-builder` turns the excludes into a safe negative list. `linkedin-creative-fatigue` and `meta-creative-fatigue` each stay on their own platform.

## Supported platforms

Jumon connects to LinkedIn Ads, Google Ads, Meta, Microsoft Advertising, and Reddit Ads today, with new platforms added over time. Rather than a static table here (which would go stale the moment capability changes), just ask Claude — after installing, "which ad platforms can you connect to?" or "what can you do on \[platform\]?" gets you the live, current answer straight from Jumon.

## Who this is for

Marketers, agencies, and founders who manage paid ad accounts and want an AI agent that can actually read and act on real account data, not just talk about strategy in the abstract.

## Learn more

- [Jumon Intelligence](https://jumonintelligence.com) — connect your ad accounts
- [jumon-mcp](https://github.com/jumonintelligence/jumon-mcp) — the open architecture behind the MCP server this plugin connects to (facade tools, provider adapters, docs)

## License

MIT — see [LICENSE](LICENSE).
