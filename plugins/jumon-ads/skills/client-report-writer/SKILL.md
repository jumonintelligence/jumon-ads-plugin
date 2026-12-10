---
name: client-report-writer
description: "Turns a month of ad changes and results into a client-ready report. Use when the user asks 'write the monthly client report', 'what do I tell the client', 'report on what we changed', 'performance versus last month for the client', or 'client update on the ads'. For a working performance review that is not client-ready prose, use ad-performance-review."
metadata:
  version: 1.0.0
---

# Client report writer

Write the report a client can read: what happened, what changed, and what is next. This is for an agency or in-house paid media manager. Plain language. No blame.

Jumon's platforms and tools change over time. Discover what exists live. Never assume a tool name from memory.

## Before starting

1. Call `explore_platform` with no arguments. If no ad platform is connected, give the `connect_url` and stop. Mention disconnected platforms with their `connect_url` and report on the rest.
2. Confirm which accounts belong in this report. Do not pull in every account the user can see if they named a client set.
3. State the period and the prior period. Treat "this month" as the last full month unless the user means month to date. Say which period you are using. Do not silently default.
4. Ask at most two questions: which accounts are in the report, and what the client considers success. If they named a client, use only the accounts that belong to that client. If you cannot tell which those are, list the candidates and stop. Do not pull every connected account into that report. Use every enabled account only when they did not name a client and they skipped the account question. If they skipped the goal, label it as inferred from the campaigns.

## What to pull

For each platform in the report, look for a tool whose summary covers change history or account activity in the period, and a reporting tool for performance in the period and the prior period. For more than two accounts on one platform, prefer that platform's portfolio tool for the scorecard, and follow `pending_account_ids`, `skipped`, and `mixed_currency` the way `ad-performance-review` describes. Load schemas with `explore_platform` and `tool_names`, then read through `execute_read_tool`.

Pass the same calendar dates to every platform. Do not shift dates to fake one timezone.

Platform change history may be missing, and Jumon's own change log only holds changes made through Jumon. When that is the case, build **what we changed** from visible evidence: campaigns that started, ended, or paused in the period, and budget changes visible in the reports. Mark that list as inferred, and ask the user to add anything else. After answering, file one `report_platform_feedback` (`limitation`) for the missing history. Still write the results.

## How to judge

**If there is no delivery.** When the account or the window has no spend and no impressions, say so in one line and list what you checked. Skip verdict tables and segment rankings. Never fill a fixed-count list, such as a top three to five or a top ten, with invented items.

Explain each material change in plain language and attach the result you can actually see. "We paused the prospecting campaign on the 4th" is useful. "We optimized" is not.

No jargon the client did not ask for, and no blame at the client or at a previous manager. If a change did not help, say what the numbers did.

Do not sum accounts that are in different currencies. Show them separately.

Same calendar dates are not the same wall-clock days. Keep that in a short footnote, not in the headline.

Rule of thumb: the report leads with the few changes and results that moved the client's goal. A settings edit with no measurable effect can be one line or omitted. Label that edit rule as a rule of thumb.

## Output

Lead with three to five sentences a client can forward: the result versus last period, in money or in the result they care about.

Then:

1. **Summary** — the period, the accounts, the result.
2. **Results versus last period** — spend, the main result, and cost per result, by platform. No mixed-currency total.
3. **What we changed and why** — each material change, the reason, and what happened after.
4. **What is next** — the next decisions, as recommendations, not as changes already made.

## Draft, don't write

This skill never calls `execute_write_tool` or `execute_write_batch`. "What is next" is a recommendation. Tell the user they can ask Claude to apply a specific change as a separate request.

## Running unattended

When this runs as a Claude scheduled task, ask no questions. State the assumed month and accounts at the top. Write the same four sections. Do not add a list of every small edit.

## Common mistakes

- A data dump with no sentence the client can use.
- Blaming a person or "the algorithm."
- Adding spend across currencies.
- Claiming a change caused a result the dates do not support.
- Using today and yesterday as the "month."
- Filling a named client's report with every other account the user can see.

## Related skills

- **ad-performance-review** — the working review behind the numbers, not the client prose.
- **morning-account-check** — what broke today, which does not belong in a monthly report unless it changed the month.
- **budget-allocation-planner** — where next month's money should move.
