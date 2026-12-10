---
name: reddit-performance-check
description: "Reviews Reddit Ads performance by campaign and ad group, including bids against suggestions. Use when the user asks 'how are my Reddit ads doing', 'Reddit campaign check', 'Reddit bids versus suggested', 'which Reddit campaigns should change', or 'Reddit budget check'. For a cross-platform performance review, use ad-performance-review."
metadata:
  version: 1.0.0
---

# Reddit performance check

Give a status for each Reddit campaign and a draft change list where bids or budgets are off. This is for an agency or in-house paid media manager. Changes are not applied here.

Jumon's platforms and tools change over time. Discover what exists live. Never assume a tool name from memory.

## Before starting

1. Call `explore_platform` with no arguments. If Reddit is not connected, give the `connect_url` and stop.
2. Confirm the ad account. Default to active campaigns and say so.
3. State the date window. If the user did not give one, say the range you will use. Do not silently default.
4. Ask at most two questions: the result that matters, and any campaign that is a test they do not want judged like the always-on set. If they skip, use the conversions the reporting tool returns and label tests as not separated.

## What to pull

Look for a tool whose summary covers Reddit performance by campaign and ad group (spend, impressions, clicks, conversions), and a tool whose summary covers a suggested bid. Also read current bids and budgets from whatever tool exposes them. Load schemas with `explore_platform` and `tool_names`, then read through `execute_read_tool`.

If suggestions or conversions are not exposed, mark that column **Not checked** and, after answering, file one `report_platform_feedback` (`limitation`).

## How to judge

**If there is no delivery.** When the account or the window has no spend and no impressions, say so in one line and list what you checked. Skip verdict tables and segment rankings. Never fill a fixed-count list, such as a top three to five or a top ten, with invented items.

Status is about delivery and the result, not a single CTR.

- Spending with conversions at a cost they can live with: hold, unless the bid is far above the suggestion and the extra is not buying results.
- Spending with no conversions: judge the money. Rule of thumb, labelled as such and scaled to this account: spend above about twice the cost per conversion of the campaigns that do convert, still at zero, is a cut or a pause draft. Below that, it is a watch.
- Not spending: compare the bid with the suggestion. A bid far below the suggestion is a bid draft, not a "Reddit does not work" conclusion. A bid in range that still does not spend needs a targeting or creative look, not a higher bid by default.

Do not invent a projected month from a few days. Say what the window shows.

Separate a named test from the always-on campaigns so a learning budget is not "waste."

## Output

Lead with the three to five campaigns that need a decision, and the spend on them.

Then one status line per campaign: spend, result, cost per result, bid versus suggestion, and the call (hold, watch, draft a change).

Then a draft change list: campaign or ad group, field (bid, budget, or status), current value, proposed value, why.

## Draft, don't write

This skill never calls `execute_write_tool` or `execute_write_batch`. The change list is a draft. Tell the user they can ask Claude to apply it as a separate request. `budget-pacing-and-optimization` is the skill that applies pause, budget, and bid changes.

## Common mistakes

- Raising a bid that is already above the suggestion because spend is low.
- Calling a new test a failure on a tiny budget.
- Judging the account on CTR with no cost per result.
- One blended recommendation that hides a campaign with all the waste.
- Applying the drafts in this skill.

## Related skills

- **ad-performance-review** — Reddit next to the other platforms for a period.
- **morning-account-check** — what broke since yesterday, including Reddit if it is connected.
- **budget-pacing-and-optimization** — applies the draft bid, budget, or pause.
