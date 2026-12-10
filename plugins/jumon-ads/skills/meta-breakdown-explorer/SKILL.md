---
name: meta-breakdown-explorer
description: "Finds which Meta age, gender, placement, platform, device, or region segments to scale or cut. Use when the user asks 'Meta breakdowns', 'which placements work', 'age and gender performance', 'Instagram versus Facebook results', 'results by region on Meta', or 'where do Meta results come from'. For tired ads rather than segments, use meta-creative-fatigue."
metadata:
  version: 1.0.0
---

# Meta breakdown explorer

Show where Meta results actually come from, and draft the segments to scale or cut. This is for an agency or in-house paid media manager. Small samples are not findings.

Jumon's platforms and tools change over time. Discover what exists live. Never assume a tool name from memory.

## Before starting

1. Call `explore_platform` with no arguments. If Meta is not connected, give the `connect_url` and stop.
2. Confirm the ad account and whether you are looking at the account, a campaign, or an ad set. Default to active campaigns and say so.
3. State the date window. If the user did not give one, say the range you will use. Do not silently default. Breakdowns need enough volume. A one-day window is usually too thin. Say so if that is all they asked for.
4. Ask at most two questions: the result that matters, and which breakdowns they care about if not all of them. If they skip, pull age, gender, placement, platform, device, and region, and use the campaign's optimized result.

## What to pull

Look for a tool whose summary covers performance breakdowns by age, gender, placement, platform, device, and region, with spend and results. Load schemas with `explore_platform` and `tool_names`, then read through `execute_read_tool`.

Pull spend, results, and cost per result per segment. If a breakdown is not offered, mark it **Not checked** and, after answering, file one `report_platform_feedback` (`limitation`). Do not skip the ones that are offered.

## How to judge

**If there is no delivery.** When the account or the window has no spend and no impressions, say so in one line and list what you checked. Skip verdict tables and segment rankings. Never fill a fixed-count list, such as a top three to five or a top ten, with invented items.

Separate a real difference from a small sample. Rule of thumb, scaled to this account: a segment needs enough spend to have bought at least a couple of the account's typical results before you cut it, and a scale candidate needs both a better cost per result and enough volume that one conversion did not create the rate. Label that bar as a rule of thumb.

Do not add breakdown rows into a second account total. A person sits in one age and one gender, but placement and platform overlap. Summing them double counts.

A cheap segment with almost no spend is not a scale plan until you can say where extra budget would come from. Draft the shift. Do not pretend the rate will hold at ten times the spend.

An expensive segment that is the actual buyer (the age the user sells to) is not an automatic cut. Say when efficiency and the ICP disagree.

## Output

Lead with the three to five segments that are worth scaling or cutting, in money.

Then a short table per breakdown you checked: segment, spend, results, cost per result, and the call (scale, cut, or leave).

Then drafts: segment, current state (no exclusion, or a budget share), proposed change, and why. Cuts are exclusions or placement changes. Scales are budget notes, not a new campaign.

## Draft, don't write

This skill never calls `execute_write_tool` or `execute_write_batch`. Segment changes are a draft. Tell the user they can ask Claude to apply them as a separate request. `budget-pacing-and-optimization` applies pause, budget, and bid changes.

## Common mistakes

- Cutting an age group off a handful of clicks.
- Adding placement rows and calling the sum the account spend.
- Scaling a segment whose entire record is one conversion.
- Cutting the ICP because a cheaper irrelevant segment "won."
- Treating a breakdown gap as a tracking failure. That is `meta-account-health` or `ga4-landing-page-check`.

## Related skills

- **meta-creative-fatigue** — the ad is tired, not the segment.
- **wasted-spend-finder** — zero-return spend across platforms, not only Meta slices.
- **meta-audience-planner** — new audiences after you know which segments already work.
