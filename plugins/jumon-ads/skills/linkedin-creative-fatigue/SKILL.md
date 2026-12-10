---
name: linkedin-creative-fatigue
description: "Finds tired LinkedIn ads and drafts what to pause or refresh. Use when the user asks 'which LinkedIn ads are fatigued', 'creative fatigue on LinkedIn', 'CTR is falling on our ads', 'frequency is too high on LinkedIn', or 'which creatives should we refresh'. This is the LinkedIn check. For Meta ads, use meta-creative-fatigue."
metadata:
  version: 1.1.0
---

# LinkedIn creative fatigue

Decide which LinkedIn creatives are tired, which are fine, and which are too early to call. This is for an agency or in-house paid media manager planning a refresh, not a bid change.

Jumon's platforms and tools change over time. Discover what exists live. Never assume a tool name from memory.

## Before starting

1. Call `explore_platform` with no arguments. If LinkedIn is not connected, give the `connect_url` and stop.
2. Confirm the ad account and campaigns. If the user named no account and several have spend, ask which one. When running unattended, pick the account with the most spend in the window and say so. Default to creatives that are serving and say so. Judge against the ICP of the advertiser whose account it is, not the user's own business, and say which ICP you used.
3. State the date window and that you will split it into weekly buckets. If the user did not give dates, say the range you will use. Do not silently default. A window shorter than a few weeks cannot show fatigue. Say so and widen it, or mark the call too early.
4. Ask at most two questions: which offer or campaign group matters, and whether they want a pause list, a refresh brief, or both. If they skip, do both for creatives that look tired.

## What to pull

Look for tools whose summaries cover creative-level performance over time and creative details (age, status, copy, format). Also read frequency and the campaign's rotation or creative-selection setting when a tool exposes them. Load schemas with `explore_platform` and `tool_names`, then read through `execute_read_tool`.

Pull weekly CTR, spend, clicks, and frequency where available. If the reporting tool has no weekly granularity, call once per week or pull daily rows and group them into weeks, and say which you did. Get how long each creative has been live from the creative listing, not from the performance rows.

If frequency, age, or a weekly split is missing, mark that input **Not checked** and, after answering, file one `report_platform_feedback` (`limitation`).

## How to judge

**If there is no delivery.** When the account or the window has no spend and no impressions, say so in one line and list what you checked. Skip verdict tables and segment rankings. Never fill a fixed-count list, such as a top three to five or a top ten, with invented items.

Compare each creative to its own first weeks, not to a different ad and not to a universal CTR.

Rule of thumb, scaled to this account's volume:

- **Tired** — CTR has decayed against that creative's own early weeks, frequency is rising, and there is enough volume to trust the move.
- **Watch** — decay or frequency is starting, but volume is thin or the other signal is flat.
- **Too early** — the creative is new or the click volume is too low to call a trend.
- **Fine** — CTR is stable and frequency is not climbing.

Say that these bars are rules of thumb. A low-volume account needs longer than a high-volume one. Do not call fatigue from one bad week.

Rotation matters. Even rotation that never picks a winner can look like fatigue when one ad is simply losing. Say so instead of blaming the winner.

**How far to read.** Rank by spend. Go deep enough to cover most of the spend. Show the top rows in the table, and state how many rows you did not review.

## Output

Lead with the three to five creatives that are tired, and the spend still going through them.

Then a verdict table: creative, campaign, age, verdict, the CTR and frequency evidence.

Then a draft pause list (creative, current status, proposed pause, why) and a short refresh brief for each tired ad: what stopped working, and what the next version should change (hook, offer, or format). Do not create ads.

## Draft, don't write

This skill never calls `execute_write_tool` or `execute_write_batch`. Pauses and new ads are a draft. Tell the user they can ask Claude to apply pauses as a separate request. `budget-pacing-and-optimization` is the skill that applies pause, budget, and bid changes.

## Running unattended

When this runs as a Claude scheduled task, ask no questions. If the user named no account, use the one with the most spend in the window and say so. State the assumed window and that account at the top. Keep the output to creatives that are tired enough to need a person today.

## Common mistakes

- Comparing a creative's CTR to a different format.
- Calling fatigue on a handful of clicks.
- Pausing the only ad in a campaign without saying delivery will stop.
- Ignoring frequency because CTR is still "fine" in absolute terms.
- Recommending a bid change when the ad is what wore out.

## Related skills

- **meta-creative-fatigue** — the same verdicts for Meta ads.
- **linkedin-account-audit** — rotation, frequency caps, and setup around the ads.
- **budget-pacing-and-optimization** — applies a pause once the user asks.
