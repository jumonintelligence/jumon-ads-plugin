---
name: wasted-spend-finder
description: "Finds money that bought no result, across every connected ad platform. Use when the user asks 'where are we wasting spend', 'zero conversion spend', 'what should we cut', 'spend with no return', or 'find the waste'. For one platform's own check, use that platform's skill, such as google-search-term-miner, linkedin-icp-click-check, or meta-breakdown-explorer."
metadata:
  version: 1.2.0
---

# Wasted spend finder

Rank the spend that came back with nothing, and draft a fix for each line. This is for an agency or in-house paid media manager. It looks across platforms. A platform skill goes deeper on one of them.

Jumon's platforms and tools change over time. Discover what exists live. Never assume a tool name from memory.

## Before starting

1. Call `explore_platform` with no arguments. If no ad platform is connected, give the `connect_url` and stop. Skip a disconnected platform after giving its `connect_url`.
2. Confirm the account. If the user named no account and several have spend, ask which one. When running unattended, pick the account with the most spend in the window and say so. Judge against the ICP of the advertiser whose account it is, not the user's own business, and say which ICP you used.
3. State the date window. If the user did not give one, say the range you will use. Do not silently default. Prefer a closed multi-day window so conversion lag is not the whole story. Name the lag you are allowing for.
4. Ask at most two questions: which result counts as "something came back," and any brand or prospecting spend they do not consider waste. If they skip, use the account's primary conversions and label that as inferred.

## What to pull

Pull the granular spend-and-conversions views for the account confirmed above: search terms, placements, audiences, creatives, and campaigns, on the platforms that account uses. A search-term report does not cover placements, audiences, creatives, or other campaign types. Do not stop after the first view that exists. Do not pull other accounts. When the user asked for more than one account, start from a portfolio tool to see which of those accounts have spend, then pull those views only for the accounts that matter.

Load schemas with `explore_platform` and `tool_names`, then read through `execute_read_tool`. Respect `pending_account_ids`, `skipped`, and `mixed_currency`. Do not sum across currencies.

If a platform only exposes campaign totals, say the waste list there is campaign-level and mark finer cuts **Not checked**. File one `report_platform_feedback` (`limitation`) after answering.

## How to judge

**If there is no delivery.** When the account or the window has no spend and no impressions, say so in one line and list what you checked. Skip verdict tables and segment rankings. Never fill a fixed-count list, such as a top three to five or a top ten, with invented items.

Scale the bar to each account. Rule of thumb: spend above about twice that account's average cost per conversion, with zero of the result you are counting, after the lag window you stated. Label the multiple as a rule of thumb. A line under that bar with zero conversions is a watch item, not waste.

Lead-form leads and website conversions both count unless the user says otherwise. Never add view-through conversions without saying so.

When the account has too few conversions for that twice-average-cost bar to mean anything, say the bar cannot be set. Rank by spend with zero results instead.

Brand and awareness spend is not waste just because it has no direct conversions. Hold it out when the user said so, or label it separately when you inferred the goal.

A placement, query, or audience with zero conversions and serious spend outranks a campaign that is merely inefficient. Inefficient-but-converting spend is not this list. Point that at `budget-allocation-planner`.

These views nest. A query, placement, audience, or creative sits inside a campaign, and the same dollars can show up in more than one view. Count each dollar once, at the finest row that clears the waste bar. When the bar cannot be set, count each dollar once at the finest row with zero results instead. Leave the parent row out of the total and out of the ranked table once a finer row already accounts for that spend. A parent stays only for the remainder the finer rows do not explain.

Do not call skipped or unmeasured accounts waste.

**How far to read.** Rank by spend. Go deep enough to cover most of the spend. Show the top rows in the table, and state how many rows you did not review.

## Output

Lead with the total waste you are willing to defend, per currency, counted once, and the three to five lines that make it up. Do not add a parent row to that total when its children are already in it.

Then a table ranked by money: account, platform, what the spend bought (query, placement, audience, creative, or campaign), spend, conversions, draft fix.

The draft fix names the entity, the current state, and the proposed change (negative, exclusion, pause, or "needs a longer window").

## Draft, don't write

This skill never calls `execute_write_tool` or `execute_write_batch`. Fixes are a draft. Tell the user they can ask Claude to apply them as a separate request. `budget-pacing-and-optimization` applies pause, budget, and bid changes. Query excludes go to `google-negative-keyword-builder` before they become negatives.

## Running unattended

When this runs as a Claude scheduled task, ask no questions. If the user named no account, use the one with the most spend in the window and say so. State the assumed window, lag, and that account at the top. Keep the output to lines that clear the waste bar. When the bar cannot be set, keep the output to the highest zero-result spend and say the bar could not be set.

## Common mistakes

- Flagging every zero-conversion row, including tiny spend.
- Ignoring conversion lag and cutting yesterday's clicks.
- Summing waste across currencies.
- Treating awareness spend as waste without saying you assumed a direct-response goal.
- Pausing a converting campaign because one placement inside it is bad. Cut the placement.
- Adding a campaign total on top of the finer rows that already make it up, or stopping at search terms when other views also spent.

## Related skills

- **google-search-term-miner** — sorts Search queries before you cut them.
- **linkedin-icp-click-check** — off-ICP LinkedIn spend that still gets clicks.
- **meta-breakdown-explorer** — which Meta segments the waste sits in.
- **budget-pacing-and-optimization** — applies a pause or budget change.
