---
name: google-conversion-setup-check
description: "Checks whether Google Ads is optimizing toward the right conversion actions. Use when the user asks 'are my conversions set up right', 'too many primary conversions', 'which conversion should be primary', 'Google Ads is optimizing for the wrong thing', or 'check conversion actions'. For whether tCPA or tROAS targets are realistic, use google-bid-target-audit."
metadata:
  version: 1.1.0
---

# Google conversion setup check

Decide which Google Ads conversion actions should be primary, and draft the setup changes. This is for an agency or in-house paid media manager. A bid target on the wrong action will scale the wrong result.

Jumon's platforms and tools change over time. Discover what exists live. Never assume a tool name from memory.

## Before starting

1. Call `explore_platform` with no arguments. If Google Ads is not connected, give the `connect_url` and stop.
2. Confirm the account. Campaign conversion goals matter as well as the account default. Say which you are checking.
3. State the date window for volume and for "stale" (no recent conversions). If the user did not give one, say the range you will use. Do not silently default.
4. Ask at most two questions: the business result bidding should chase, and whether offline or CRM imports are part of that result. If they skip, infer the goal from the action names and label it as inferred.

## What to pull

Look for tools whose summaries cover conversion actions (primary versus secondary, counting, status), campaign conversion goals, offline or uploaded conversion summaries, and a conversion-setup audit if one exists. Load schemas with `explore_platform` and `tool_names`, then read through `execute_read_tool`.

Pull each action's name, category, primary or secondary flag, counting setting, recent conversion volume, and which campaigns include it as a goal.

If primary versus secondary is not exposed, mark that check **Not checked** and, after answering, file one `report_platform_feedback` (`limitation`).

## How to judge

**If there is no delivery.** When the account or the window has no spend and no impressions, say so in one line and list what you checked. Skip verdict tables and segment rankings. Never fill a fixed-count list, such as a top three to five or a top ten, with invented items.

Too many primary actions means smart bidding is chasing a blend. Recommend one primary, or a small set that all mean the same business result. Everything else becomes secondary.

Micro-conversions counted as primary (page views, add-to-cart, scroll, direction clicks) pull spend toward cheap actions. Flag them when the user said the goal is a lead, a purchase, or a qualified opportunity.

Duplicate counting: the same lead firing as a website action and an imported action, both primary, double-counts. Flag pairs that look like the same event.

Stale or broken: an action that is still primary but has no recent conversions, or a status that says it is not recording. Say "broken" only when the tool shows a failure or a long gap, not after one quiet day.

Rule of thumb: one primary that matches the sale or the qualified lead, unless the account truly has two equal outcomes. Label it as a rule of thumb and scale it to the business they named.

## Output

Lead with the recommended primary action or actions, and why, including the volume in the window.

Then the problems, sized where you can (campaigns bidding on a micro-conversion, duplicate pairs, stale primaries).

Then a draft change list: action or campaign goal, current setting, proposed setting, why.

## Draft, don't write

This skill never calls `execute_write_tool` or `execute_write_batch`. The change list is a draft. Tell the user they can ask Claude to apply it as a separate request.

## Common mistakes

- Leaving every action primary because each one "might matter."
- Demoting the only action that has volume without saying bidding will go thin.
- Calling an action broken after a short lag.
- Ignoring campaign-level goals that override the account default.
- Setting a tCPA in this skill. Targets are `google-bid-target-audit`.

## Related skills

- **google-bid-target-audit** — whether the target on the right action is realistic.
- **ga4-conversion-reconciliation** — platform conversions versus GA4 key events.
- **google-campaign-plan** — a new campaign should start with this setup settled.
