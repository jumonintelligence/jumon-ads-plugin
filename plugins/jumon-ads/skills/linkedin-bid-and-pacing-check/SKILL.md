---
name: linkedin-bid-and-pacing-check
description: "Checks whether LinkedIn bids and budgets are set to deliver. Use when the user asks 'are my LinkedIn bids too low', 'why is this campaign not spending', 'LinkedIn pacing check', 'suggested bid versus my bid', or 'which campaigns need a budget change'. For a full performance review of a period, use ad-performance-review. To apply bid or budget changes, use budget-pacing-and-optimization."
metadata:
  version: 1.1.0
---

# LinkedIn bid and pacing check

Decide which LinkedIn campaigns are mis-bid or mis-paced, and draft the bid and budget changes. This is for an agency or in-house paid media manager. It does not apply the changes.

Jumon's platforms and tools change over time. Discover what exists live. Never assume a tool name from memory.

## Before starting

1. Call `explore_platform` with no arguments. If LinkedIn is not connected, give the `connect_url` and stop.
2. Confirm the ad account. If the user named no account and several have spend, ask which one. When running unattended, pick the account with the most spend in the window and say so. Default to active campaigns and say so. Judge against the ICP of the advertiser whose account it is, not the user's own business, and say which ICP you used.
3. State the date window before pulling spend. If the user did not give one, say the range you will use. Do not silently default.
4. Ask at most two questions: the result they pay for (leads, pipeline, traffic) and any efficiency target they will not cross. If they skip, judge delivery first and label any efficiency target as not provided.

## What to pull

Look for a tool whose summary covers budget pacing (spend versus expected, by campaign), and a tool whose summary covers a suggested bid for a campaign. Also read current bid, budget, budget type, status, and bid strategy from whatever tool exposes the campaign. Load schemas with `explore_platform` and `tool_names`, then read through `execute_read_tool`.

If suggested bid or pacing is not exposed, mark that check **Not checked** and, after answering, file one `report_platform_feedback` (`limitation`).

## How to judge

**If there is no delivery.** When the account or the window has no spend and no impressions, say so in one line and list what you checked. Skip verdict tables and segment rankings. Never fill a fixed-count list, such as a top three to five or a top ten, with invented items.

Read delivery before the pacing label. These are the same reading rules as `ad-performance-review`:

- An under-pacing campaign that is still ramping needs time, not a budget cut.
- One that is capped while still eligible to deliver needs audience or creative investigation.
- One that is stopped (not delivery-eligible) needs a status or serving fix, not a cheaper bid.
- Budget type matters. A soft daily budget can sit inside the tool's own over band without being broken. A lifetime budget is a harder ceiling. Use thresholds the tool echoes. Do not invent a second cutoff.
- If the tool shows lifetime utilization or an approaching lifetime cap, say so even when daily pacing looks fine.
- Compare required daily spend with recent daily spend when both exist. Do not invent a projected end-of-period total from a run rate.
- If the campaign was modified after the window opened, the pacing percent uses the current budget across the whole window. Do not read that percent as "the plan."

On bids: flag a manual bid far below or far above the suggested range. Rule of thumb, scaled to this account: below the suggested range with weak delivery is a bid problem; above the range with weak results is paying for rank the campaign is not earning. Label it as a rule of thumb. Do not raise the unit cost on a maximum-delivery strategy. That amount is not the live bid.

## Output

Lead with the three to five campaigns where a bid or budget change would move money, and the spend at stake.

Then one status line per in-scope campaign: delivery, pacing reading, bid versus suggestion, and the decision (hold, investigate, or draft a change).

Then a draft change list for `budget-pacing-and-optimization`: campaign, field, current value, proposed value, why.

## Draft, don't write

This skill never calls `execute_write_tool` or `execute_write_batch`. The change list is a draft. Tell the user they can ask Claude to apply it as a separate request. `budget-pacing-and-optimization` is the skill that applies pause, budget, and bid changes.

## Running unattended

When this runs as a Claude scheduled task, ask no questions. If the user named no account, use the one with the most spend in the window and say so. State the assumed window and that account at the top. Keep the output to campaigns that need a person today.

## Common mistakes

- Cutting budget because the pacing label says under, while the campaign is still ramping.
- Treating maximum delivery's unit cost as a bid to raise.
- Recommending a pause for a campaign that is not delivery-eligible.
- Ignoring a lifetime cap because the daily line looks fine.
- Quoting a pacing percent as the plan after a mid-window edit.

## Related skills

- **ad-performance-review** — spend, pacing, and results for a period, across platforms.
- **budget-pacing-and-optimization** — applies the draft bid and budget changes.
- **linkedin-creative-fatigue** — when delivery is fine and the ads are tired.
