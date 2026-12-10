---
name: google-bid-target-audit
description: "Checks whether Google Ads tCPA and tROAS targets match what the account actually does. Use when the user asks 'is my target CPA realistic', 'tROAS is too high', 'why is smart bidding not spending', 'audit my bid targets', or 'campaigns stuck in learning'. For whether the conversion action itself is the right one, use google-conversion-setup-check."
metadata:
  version: 1.0.0
---

# Google bid target audit

Compare each campaign's tCPA or tROAS with recent actuals, and draft target changes that will not choke delivery. This is for an agency or in-house paid media manager.

Jumon's platforms and tools change over time. Discover what exists live. Never assume a tool name from memory.

## Before starting

1. Call `explore_platform` with no arguments. If Google Ads is not connected, give the `connect_url` and stop.
2. Confirm the account and campaigns. Default to campaigns on a target-based strategy and say so.
3. State the date window for actual CPA and ROAS. If the user did not give one, say the range you will use. Do not silently default. A window that includes a strategy change is not a clean actual.
4. Ask at most two questions: the efficiency they need, and whether volume or efficiency matters more right now. If they skip, compare targets with actuals and label the business goal as not provided.

## What to pull

Look for tools whose summaries cover bidding strategies and targets, actual CPA and ROAS, and a bid-target audit if one exists. Load schemas with `explore_platform` and `tool_names`, then read through `execute_read_tool`.

Pull strategy type, target, actual cost per result, conversion volume, and any learning or limited status the tool returns. Note when the strategy last changed if that stamp exists.

If targets or actuals are missing, mark that campaign **Not checked** and, after answering, file one `report_platform_feedback` (`limitation`).

## How to judge

**If there is no delivery.** When the account or the window has no spend and no impressions, say so in one line and list what you checked. Skip verdict tables and segment rankings. Never fill a fixed-count list, such as a top three to five or a top ten, with invented items.

A target far from the actual either starves delivery or lets spend run past the real result.

Rule of thumb, scaled to volume: a tCPA meaningfully below recent actual CPA, or a tROAS meaningfully above recent actual ROAS, often throttles. The reverse often overspends. Say that the gap is a rule of thumb, not a Jumon limit. A campaign with a handful of conversions cannot support a tight target. Say the volume is too thin for smart bidding instead of inventing a precise target.

Do not recommend a new target while the tool says the strategy is in a learning period after a recent change, unless the current target is so far from actuals that it cannot exit learning. Say that explicitly.

If `google-conversion-setup-check` would matter (many primaries, a micro-conversion as primary), say the target is aimed at the wrong action and do not "fix" it with a number.

## Output

Lead with the campaigns whose targets are most out of line with actuals, and the spend those campaigns control.

Then one line per campaign: strategy, target, actual, volume, learning or not, and the call (hold, draft a change, or fix conversion setup first).

Then a draft target list: campaign, current target, proposed target, why. Proposed targets should move toward recent actuals, not toward a wish.

## Draft, don't write

This skill never calls `execute_write_tool` or `execute_write_batch`. The target list is a draft. Tell the user they can ask Claude to apply it as a separate request. `budget-pacing-and-optimization` is the skill that applies pause, budget, and bid changes.

## Common mistakes

- Setting the target at the number finance wants when actuals are nowhere near it.
- Changing a target that just entered learning.
- Treating a thin conversion count as a stable CPA.
- Tightening tCPA to save money and then wondering why spend stopped.
- Auditing targets while the primary conversion is a page view.

## Related skills

- **google-conversion-setup-check** — the action bidding optimizes toward.
- **budget-pacing-and-optimization** — applies a target, bid, or budget change.
- **ad-performance-review** — whether the account's results, not just its targets, are on pace.
