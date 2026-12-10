---
name: morning-account-check
description: "Finds what broke since yesterday across every connected ad account. Use when the user asks 'what needs me this morning', 'what broke overnight', 'daily account check', 'any disapprovals today', or 'which accounts stopped spending'. For a performance and pacing review of a longer period, or for why CPA, CTR, or spend changed, use ad-performance-review."
metadata:
  version: 1.0.0
---

# Morning account check

Say what broke since yesterday, across every connected account, and what can wait. This is for an agency or in-house paid media manager opening the day. It is not a monthly performance review.

Jumon's platforms and tools change over time. Discover what exists live. Never assume a tool name from memory.

## Before starting

1. Call `explore_platform` with no arguments. If no ad platform is connected, give the `connect_url` and stop. For a platform that is disconnected, give its `connect_url` and continue with the ones that are connected.
2. Confirm which accounts are in the morning pass. If the user did not name them, cover every account they can measure and say so.
3. State the window: yesterday compared with the seven days before yesterday, unless they named another one. Yesterday is not part of that average. Do not silently default. Pass the same calendar dates to every platform. Say that each platform buckets those dates in its own timezone, so the totals are approximate.

## What to pull

On each connected platform, look for a portfolio tool whose summary covers many ad accounts, or many analytics properties, in one call. Use it once per date range. A portfolio tool returns one total for the date range you pass, so pull yesterday and the seven-day baseline as two separate calls per platform. Do not loop a single-account report across a large book of accounts. A platform that has that tool and has no disapproval or rejection tool is still checked. Do not mark it **Not checked**, and do not file feedback, because the disapproval tool is absent.

Read portfolio results the way `ad-performance-review` does:

- If `pending_account_ids` is present, call again with those ids and merge. Tell the user the first pass was incomplete.
- Accounts in `skipped` were not measured. Do not show them as zero.
- A `no_data` status means the account ran and had no delivery.
- If `metadata.mixed_currency` is set, do not sum spend across those accounts.

Also look for tools whose summaries cover delivery errors, disapprovals, or rejected ads. Load schemas with `explore_platform` and `tool_names`, then read through `execute_read_tool`.

If a platform has no portfolio tool, fall back to its single-account reporting tool when the user has only a handful of accounts on that platform. Mark that platform **Not checked** only when there are too many accounts to cover one by one, and say how many were skipped. Do not loop a single-account report across a large book of accounts. In an interactive run, file `report_platform_feedback` (`limitation`) for a missing portfolio tool at most once. Do not file it on an unattended run.

## How to judge

**If there is no delivery.** When the account or the window has no spend and no impressions, say so in one line and list what you checked. Skip verdict tables and segment rankings. Never fill a fixed-count list, such as a top three to five or a top ten, with invented items.

Compare yesterday with the daily average of the seven days before yesterday, for spend and for cost per result, per account. Do not put yesterday inside that average.

Flag, in this order: zero delivery on something that was spending, a spend spike, a cost-per-result spike, and rejected or disapproved ads. A quiet day that matches this account's own recent same weekday is not zero delivery and is not a spike. A weekend judged against weekdays is that case. A quiet account that was already quiet is not an incident.

Rule of thumb, scaled to each account: a move is worth a morning line when it is large against that account's own recent average, not against a universal percent. Label it as a rule of thumb. One odd hour is not a spike.

Do not recommend a budget change from one day. Name the next step (check a disapproval, open the campaign, look at search terms) and let `budget-pacing-and-optimization` apply anything that is a pause, bid, or budget.

## Output

A short list titled **Needs you today**: account, what happened, money at stake, suggested next step. Three to five lines, most money first. If nothing qualifies, say that.

Then **All clear**: the remaining accounts on one line each.

End with the timezone footnote: each platform's reporting timezone, and that cross-platform totals were not normalized.

## Draft, don't write

This skill never calls `execute_write_tool` or `execute_write_batch`. Next steps are notes. Tell the user they can ask Claude to apply a pause or a fix as a separate request. `budget-pacing-and-optimization` applies pause, budget, and bid changes.

## Running unattended

When this runs as a Claude scheduled task, ask no questions. State the assumed window and accounts at the top. Keep the output to **Needs you today**. Put **All clear** on one line. Do not file `report_platform_feedback` for a missing portfolio tool.

## Common mistakes

- Writing a full performance review when the user asked what broke.
- Summing mixed currencies into one "spend yesterday."
- Showing skipped accounts as zero spend.
- Calling a one-day CPA move a crisis on thin conversions.
- Looping every account because a portfolio tool was slow. Use the pending-id retry instead.
- Judging yesterday against an average that includes yesterday, or calling a normal weekend zero delivery.

## Related skills

- **ad-performance-review** — pacing and results for a period, not the morning exception list.
- **wasted-spend-finder** — money that bought nothing, looked at over a real window.
- **meta-account-health** — Meta delivery, pixel, and dataset issues in more depth.
