---
name: meta-creative-fatigue
description: "Finds tired Meta ads from frequency, CTR, CPM, and CPA, and drafts a refresh. Use when the user asks 'which Meta ads are fatigued', 'Meta creative fatigue', 'frequency is high on Facebook', 'CPM is rising on this ad', or 'which Meta ads should we refresh'. This is the Meta check. For LinkedIn ads, use linkedin-creative-fatigue."
metadata:
  version: 1.0.0
---

# Meta creative fatigue

Decide which Meta ads are tired, which to watch, and which are too early to call. This is for an agency or in-house paid media manager. Same verdicts as the LinkedIn creative check: tired, watch, too early, fine.

Jumon's platforms and tools change over time. Discover what exists live. Never assume a tool name from memory.

## Before starting

1. Call `explore_platform` with no arguments. If Meta is not connected, give the `connect_url` and stop.
2. Confirm the ad account and campaigns. Default to ads that are delivering and say so.
3. State the date window and that you will compare recent days with that ad's earlier days in the window. If the user did not give dates, say the range you will use. Do not silently default. A short window cannot show fatigue.
4. Ask at most two questions: which campaigns matter, and whether a rising CPA with stable CTR still counts as tired. If they skip, treat a rising CPA as tired only when frequency or CPM is also worsening.

## What to pull

Look for a tool whose summary covers ad-level performance over time, including frequency, CTR, CPM, CPA, and spend. Pull enough history to see a trend, not one day. Load schemas with `explore_platform` and `tool_names`, then read through `execute_read_tool`.

If the tool cannot split by day or week, say the verdict is based on the whole window versus nothing earlier, and mark the trend **Not checked**. After answering, file one `report_platform_feedback` (`limitation`).

## How to judge

**If there is no delivery.** When the account or the window has no spend and no impressions, say so in one line and list what you checked. Skip verdict tables and segment rankings. Never fill a fixed-count list, such as a top three to five or a top ten, with invented items.

Judge each ad against itself.

Rule of thumb, scaled to this account's volume:

- **Tired** — frequency is up and CTR is down, or CPM and CPA are up together, with enough delivery to trust the move.
- **Watch** — one of those is moving and the others are flat, or volume is only just enough.
- **Too early** — the ad is new or the results are too thin to call.
- **Fine** — frequency, CTR, and CPA are stable.

Say that these bars are rules of thumb. A prospecting ad and a retargeting ad do not share a frequency bar. Retargeting runs hotter. Do not call it tired only because frequency is higher than prospecting.

A CPA increase with flat CTR and flat CPM is often the audience or the offer, not fatigue. Say that and point at `meta-breakdown-explorer` instead of a refresh.

## Output

Lead with the ads that are tired and the spend still on them.

Then a verdict table: ad, campaign, frequency, CTR, CPM, CPA, verdict, and the evidence in one phrase.

Then a short refresh brief for each tired ad (what wore out: hook, offer, or format) and a draft pause list: ad, current status, proposed pause, why. Do not pause the only ad in an ad set without saying delivery stops.

## Draft, don't write

This skill never calls `execute_write_tool` or `execute_write_batch`. Pauses are a draft. Tell the user they can ask Claude to apply them as a separate request. `budget-pacing-and-optimization` is the skill that applies pause, budget, and bid changes.

## Running unattended

When this runs as a Claude scheduled task, ask no questions. State the assumed window and account at the top. Keep the output to ads marked tired.

## Common mistakes

- One frequency number for prospecting and retargeting.
- Calling an ad tired on a single bad day.
- Refreshing an ad whose CPA moved but whose CTR did not.
- Pausing every watch item.
- Comparing an ad's CTR with a different placement mix and calling it decay.

## Related skills

- **linkedin-creative-fatigue** — the same verdicts for LinkedIn ads.
- **meta-breakdown-explorer** — when the CPA move is the audience or placement, not the ad.
- **meta-account-health** — disapprovals and delivery errors that look like fatigue.
