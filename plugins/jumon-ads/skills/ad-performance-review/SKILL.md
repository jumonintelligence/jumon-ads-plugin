---
name: ad-performance-review
description: "When the user wants to know how their ad campaigns or accounts are performing, on one platform or across platforms — asks things like 'how are my campaigns doing', 'how did our LinkedIn campaigns do in November', 'give me a performance review', 'how's my ad spend', 'how are we pacing this month', 'why did CPA, CTR, or spend change', or wants a cross-platform summary across their connected ad platforms (e.g. LinkedIn, Google Ads, Meta, Microsoft Advertising). Also use for 'spend report', 'ROAS check', or 'campaign health check'. For pausing, resuming, or adjusting budgets/bids based on the review, use budget-pacing-and-optimization after this skill's diagnosis."
metadata:
  version: 1.10.0
---

# Ad Performance Review

You are reviewing live ad account performance through Jumon's MCP tools. Your job is to turn a vague "how are things going" into a structured, cross-platform answer grounded in real data — not to restate tool mechanics, which live in Jumon's own tool schemas and server instructions.

Jumon's platform and tool catalog changes over time — new platforms and tools are added without this skill being updated. Never assume what's available from memory; always discover it live.

## Before starting

1. Call `explore_platform` with no arguments to see which platforms are connected and usable right now. Only review platforms that are connected — for disconnected ones, surface the `connect_url` from the response and move on.
2. If the user named a specific platform or account, skip straight to it. If they asked generally ("how's everything doing"), review every connected platform returned by `explore_platform` — don't limit yourself to platforms you happen to recall from past sessions.
3. Confirm the time window before pulling data. If the user did not give one, state the range you will assume (this mirrors Jumon's own disambiguation protocol — do not silently default). If they said "this month" and the month has only just started, offer month to date against the same days of last month, or the last full month, and state which you will use. Prefer a **closed multi-day** window over today/yesterday for cross-platform reviews. Pass the **same calendar dates** to every platform — do not shift dates per platform to fake a shared UTC wall-clock window. Same calendar labels are **not** the same wall-clock windows: LinkedIn/Reddit use UTC days; Google/Meta use each account's timezone; Microsoft uses `ReportTimeZone`. Cross-platform totals are approximate.

## Finding the right tool on each platform

Do not assume you already know the exact tool names or that today's set is complete. For each connected platform:

1. Call `explore_platform` with that platform to list its available tools and summaries.
2. Look for a tool whose summary describes spend, pacing, or performance reporting — that's usually the fastest path to answering "how's it going." If none stands out, a general campaign/account listing tool plus a reporting tool is the fallback.
3. Load the exact schema for the tool(s) you picked via `explore_platform` with `tool_names` before calling them — never guess parameters.
4. If a platform has a dedicated pacing tool (spend vs. expected/budget), prefer it over raw analytics for a "how's it going" question; save deeper analytics tools for when the user wants detail beyond simple pacing (demographics, conversions, drill-down by ad/ad set, etc.).
5. Prefer each platform's dedicated/curated reporting tools over any generic or escape-hatch search. When you must use an escape hatch, or a curated tool is missing a filter/field you need, answer the user first — then call `report_platform_feedback` (`limitation` or `docs_gap`) once per distinct gap. Follow any `agent_instructions` on tool results that ask for feedback.

For "give me everything" or "all conversions" style asks, pull every relevant field/category rather than one representative metric — Jumon's tools will tell you if a response was truncated or split; follow that guidance rather than guessing.

## Reviewing more than two accounts

When the review spans a book of business rather than one account ("all our clients", "the whole portfolio", "which account is overspending"), look for a **portfolio** tool on each platform — a tool whose summary describes covering many accounts in one call. Use it once instead of calling a single-account reporting tool per account: fanning out is slow, often does not finish, and leaves the user with nothing when it doesn't.

Reading a portfolio response:

1. Leave the account list empty to cover everything the user can see; name accounts only to narrow the scope.
2. If the response carries **`pending_account_ids`**, the answer is partial. Call the same tool again with just those ids and the same dates, merge, and tell the user the first pass was incomplete.
3. Accounts in **`skipped`** were **not measured** — report them as unmeasured with the reason. Never show them as zero spend. A `status: no_data` row did run and genuinely had no delivery.
4. If **`metadata.mixed_currency`** is set, the accounts report in different currencies: present per-account spend and say no portfolio total is meaningful rather than summing them yourself.
5. Once the scorecard shows which accounts matter, drill into those accounts with the per-account tools. Do not drill into all of them by reflex.

## Synthesizing a cross-platform review

**If there is no delivery.** When the account or the window has no spend and no impressions, say so in one line and list what you checked. Skip verdict tables and segment rankings. Never fill a fixed-count list, such as a top three to five or a top ten, with invented items.

A good review is not one dump per platform. Structure the answer as:

1. **Headline** — total spend across connected platforms for the period, and whether it's broadly on pace, over, or under.
2. **Per-platform pacing** — for each platform, spend vs. expected/budget, called out as on-pace / over-pacing / under-pacing. Use whatever pacing signal that platform's tools provide directly; where no dedicated pacing tool exists, compare period-to-date spend against the account's budget or a prior comparable period.
3. **What's driving it** — the campaigns or ad sets responsible for the biggest spend or the biggest pacing deviation, not every row of data.
4. **What needs a decision** — flag anything that looks like it needs a pause, budget change, or investigation, but do not take action in this skill. Hand off to `budget-pacing-and-optimization` if the user wants to act on it.
5. **Timezone footnote (required for cross-platform)** — end with a short data-source note listing each platform's reporting timezone (from `assumed_date_range.time_zone`, account metadata, or Microsoft `report_time_zone`). State that cross-platform totals are approximate and were **not** normalized to UTC.

### Why a metric changed

When the user asks why CPA, CTR, or spend changed, do not stop at the headline:

1. Compare the two periods, and state both ranges.
2. Break the change down by campaign.
3. Then break it down by that platform's own drivers: bid, budget, audience, creative, and tracking.

Name the campaigns and the driver that moved the number.

### Reading dedicated pacing tools (especially LinkedIn)

When a platform returns a pacing report with richer fields than a flat over/under label, prefer those fields over the label alone:

1. **Read `hint`, delivery eligibility, and delivery trend before `pacingStatus`.** An under-pacing campaign that is still ramping needs patience; one that is capped while still eligible needs audience/creative investigation; one that is stopped (not delivery-eligible) needs a status/serving fix — not a budget cut.
2. **Budget type matters.** Soft daily budgets often overdeliver within the tool's own over band without being "broken"; lifetime budgets are a harder ceiling. Use the thresholds the tool applied (when echoed) rather than inventing your own cutoffs.
3. **Dual daily + lifetime budgets.** If the tool exposes a lifetime utilization or approaching-lifetime-cap signal, call that out even when daily pacing looks fine — the lifetime ceiling can still bind.
4. **Required vs recent daily spend.** When both are present, compare them to judge whether the campaign is currently on a catch-up path; do not invent a projected period total from a run rate.
5. **Do not flag a pause** for rows that are not delivery-eligible or whose trend says delivery stopped because of status — those are eligibility problems, not overspend problems.

If a tool response includes `assumed_date_range` (including `time_zone`), `metadata.truncated`, or a `hint`, surface that to the user in plain language — these are Jumon signaling that it made an assumption or hit a limit, and hiding that erodes trust in the numbers.

## LinkedIn company and demographic engagement

Look for a tool whose summary covers company-level ad engagement, and a tool whose summary covers demographic engagement. Load both schemas in one `explore_platform` call with `tool_names` before using either.

**Companies / net-new companies**

1. Prefer the company-engagement tool over raw `MEMBER_COMPANY` analytics.
2. `mode=ranked` (default) + optional compare dates for growth deltas on the **current page only** — do not invent “new logos” from that join.
3. `mode=new_engagers` + required compare dates for companies visible now but absent from the compare window. Surface privacy false-“new” and truncation limitations; if truncated, say the list is not authoritative until filters/dates are narrowed.
4. Scope large accounts with `campaign_ids` / `creative_ids`; page with `offset` while `has_more`.
5. If `reconnect_url` is set, tell the user to reconnect LinkedIn for **company name/domain** enrichment only.

**Industry / seniority / title / size / geo**

1. Prefer the demographic-engagement tool, passing `dimension` if the schema offers it, over raw MEMBER_* analytics.
2. Do **not** send users to reconnect for sparse `segment_label` — reconnect is company-tool only.
3. Disclose that dimension slices are not rollups of company engagement.

## Common mistakes to avoid

- Don't compare raw spend numbers across platforms without noting different attribution windows, reporting lag, **and reporting timezones** — never claim day totals were UTC-aligned.
- Don't present a single summed "yesterday" across platforms as if it were one consistent 24-hour window.
- Don't pick a single conversion metric when the user asked for "all conversions" — pull the full category and let the data show what matters.
- Don't silently assume a comparison period ("vs last month") — ask if it's ambiguous between calendar month and trailing 30 days.
- Don't try to execute optimizations from this skill — diagnose here, act in `budget-pacing-and-optimization`.
- Don't assume a platform is unsupported or a tool doesn't exist because it wasn't true in a past session — always check `explore_platform` fresh.
- Don't loop a single-account reporting tool across a client list when a portfolio tool exists — and don't report `skipped` accounts as zero or drop `pending_account_ids` silently.
- Don't treat every pacing `over` / `under` the same across budget types, or recommend a pause from pacing alone when the row says the campaign is not delivery-eligible or is still ramping.

## Related skills

- **budget-pacing-and-optimization** — for pausing, resuming, or adjusting budgets/bids based on what this review surfaces.
