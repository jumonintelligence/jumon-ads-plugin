---
name: microsoft-recommendations-triage
description: "Grades Microsoft Advertising recommendations as accept, test, or ignore. Use when the user asks 'which Microsoft recommendations should I accept', 'Bing recommendations', 'are these bid opportunities worth it', 'Microsoft wants me to raise the budget', or 'triage Microsoft suggestions'. For who you are losing auctions to, use microsoft-auction-insights."
metadata:
  version: 1.0.0
---

# Microsoft recommendations triage

Grade each Microsoft Advertising recommendation so a raise-spend suggestion is not accepted just because the platform offered it. This is for an agency or in-house paid media manager.

Jumon's platforms and tools change over time. Discover what exists live. Never assume a tool name from memory.

## Before starting

1. Call `explore_platform` with no arguments. If Microsoft Advertising is not connected, give the `connect_url` and stop.
2. Confirm the account. If several are connected, list them and ask which to grade.
3. State the date window you will use to judge whether a recommendation matches recent results. If the user did not give one, say the range you will use. Do not silently default.
4. Ask at most two questions: the goal (more volume, a lower cost per result, or hold spend flat) and any campaign they will not change. If they skip, assume they do not want spend to rise without a reason, and label that as inferred.

## What to pull

Look for tools whose summaries cover recommendations, bid opportunities, and budget opportunities. Also pull recent cost per result and budget for the campaigns those opportunities name, from a performance or campaign tool. Load schemas with `explore_platform` and `tool_names`, then read through `execute_read_tool`.

If recommendations are not exposed, mark the triage **Not checked** and, after answering, file one `report_platform_feedback` (`limitation`).

## How to judge

**If there is no delivery.** When the account or the window has no spend and no impressions, say so in one line and list what you checked. Skip verdict tables and segment rankings. Never fill a fixed-count list, such as a top three to five or a top ten, with invented items.

Many recommendations exist to raise spend. Grade each one:

- **Accept** — it matches the goal, and recent results support it (a budget limit on a campaign that is converting at a cost they accept, a broken setting, a negative or conflict that is clearly wrong).
- **Test** — the idea is plausible but the evidence is thin, or it raises spend. Cap the test in the reason.
- **Ignore** — it raises spend with no result behind it, fights the goal, or duplicates something already in place.

Tie every grade to the goal in one clause. "Microsoft recommends it" is not a reason.

Rule of thumb, labelled as such: a budget increase is Accept only when the campaign is limited and its recent cost per result is inside what the user will pay. Otherwise it is Test or Ignore.

Do not accept a bid cut that would drop a campaign below delivery if pacing already shows it is not spending. Point bid and budget applies at `budget-pacing-and-optimization`.

## Output

Lead with the few recommendations worth a decision today, and the spend they would add or protect.

Then a graded list: recommendation, campaign, grade, reason, and the spend impact if the tool states one.

Group Ignore at the bottom so the user can skip it.

## Draft, don't write

This skill never calls `execute_write_tool` or `execute_write_batch`. Accept and Test items are a draft (what would change, current value, proposed value) when the recommendation is a bid, budget, or pause. Tell the user they can ask Claude to apply an Accept as a separate request. `budget-pacing-and-optimization` applies pause, budget, and bid changes.

## Common mistakes

- Accepting the full recommendation list to clear the badge.
- Ignoring a recommendation that fixes a real conflict because most of them are upsells.
- Grading without the account's goal.
- Treating a budget opportunity as free efficiency.
- Applying the accepts in this skill.

## Related skills

- **microsoft-auction-insights** — competitive pressure behind a bid recommendation.
- **budget-pacing-and-optimization** — applies a bid or budget change you decided to accept.
- **google-bid-target-audit** — the same "is the target real" question on Google, not a substitute for this list.
