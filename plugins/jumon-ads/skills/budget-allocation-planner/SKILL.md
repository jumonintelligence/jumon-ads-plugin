---
name: budget-allocation-planner
description: "Plans where the next ad dollar should move across campaigns and platforms. Use when the user asks 'where should we put more budget', 'reallocate spend', 'shift budget from Meta to Google', 'what should we scale', or 'plan next month's budget'. To apply the budget changes, use budget-pacing-and-optimization."
metadata:
  version: 1.1.0
---

# Budget allocation planner

Draft where the next dollar goes, and where it comes from. This is for an agency or in-house paid media manager. The plan is not applied here.

Jumon's platforms and tools change over time. Discover what exists live. Never assume a tool name from memory.

## Before starting

1. Call `explore_platform` with no arguments. If no ad platform is connected, give the `connect_url` and stop. Note disconnected platforms with their `connect_url` and plan with what is connected.
2. Confirm the accounts in the plan. A reallocation across clients is not one plan unless the user said it is one budget.
3. State the date window for efficiency, and the pacing window if it differs. If the user did not give dates, say the range you will use. Do not silently default. Pass the same calendar dates to every platform.
4. Ask at most two questions: the result they are buying (and a target if they have one), and any budget that cannot move (a committed test, a brand floor). If they skip, use the primary conversion each account already optimizes toward and label constraints as none stated.

## What to pull

Look for cost-per-result trends by platform and by campaign, current budgets, and pacing (spend versus expected) where a tool offers it. When GA4 is connected, look for a tool whose summary covers outcomes by source or campaign, and use it as a second view, not as a replacement for platform spend.

For many accounts, use each platform's portfolio tool for the scorecard, then drill into campaigns only where the scorecard says the account matters. Respect `pending_account_ids`, `skipped`, and `mixed_currency`.

Load schemas with `explore_platform` and `tool_names`, then read through `execute_read_tool`.

If a trend or a budget is missing, mark that row **Not checked** and, after answering, file one `report_platform_feedback` (`limitation`).

## How to judge

**If there is no delivery.** When the account or the window has no spend and no impressions, say so in one line and list what you checked. Skip verdict tables and segment rankings. Never fill a fixed-count list, such as a top three to five or a top ten, with invented items.

Prefer marginal return over the average. A campaign with a great average CPA that cannot spend more is not where the next dollar goes. A campaign with a worse average that is limited by budget and still converting can be.

Take money from spend that is above the waste bar in `wasted-spend-finder`, from campaigns that cannot deliver, and from campaigns whose recent cost per result has worsened against their own prior window. Do not strip a campaign that is still ramping. When nothing clears the waste bar, take from the worst cost per result relative to the best, and say that is the rule you used.

Never sum mixed currencies, and never move a dollar from one currency to another as if they were the same unit. Show those plans separately.

Keep the timezone and attribution caveats from `ad-performance-review`. Platform cost per result and a GA4 key event are not the same number. If they disagree, say so and do not average them.

Rule of thumb, labelled as such: move a modest share first, enough to learn, not the whole budget in one step. Scale the share to how stable the recent result is.

## Output

Lead with the single best move and the single best cut, in money, and the result you expect in words ("more of the same leads", not a fake forecast).

Then a draft reallocation table: from, to, amount, currency, expected effect, and what would falsify it.

Campaigns you would not touch, and why, in a short list.

## Draft, don't write

This skill never calls `execute_write_tool` or `execute_write_batch`. The table is a draft. Tell the user they can ask Claude to apply it as a separate request. `budget-pacing-and-optimization` is the skill that applies pause, budget, and bid changes.

## Common mistakes

- Moving budget toward the best average even when that campaign is already budget-capped and unstable.
- One total across currencies.
- Treating a GA4 gap as proof the platform spend is wasted.
- Cutting a campaign that is ramping because this week's CPA is high.
- Applying the move in this skill.

## Related skills

- **budget-pacing-and-optimization** — applies the budget changes in the draft table.
- **ad-performance-review** — the period review and the pacing rules this plan should not contradict.
- **wasted-spend-finder** — the spend to take from, before you decide where it goes.
