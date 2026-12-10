---
name: meta-account-health
description: "Checks Meta ad delivery, opportunity score, and Pixel or Conversions API quality. Use when the user asks 'Meta account health', 'why are my Meta ads not delivering', 'disapproved ads', 'Pixel quality', 'Conversions API dataset quality', or 'Meta opportunity score'. For tired Meta ads rather than account health, use meta-creative-fatigue."
metadata:
  version: 1.0.0
---

# Meta account health

Rank what is stopping a Meta ad account from delivering or from measuring, and draft the fixes. This is for an agency or in-house paid media manager. It is not a creative refresh.

Jumon's platforms and tools change over time. Discover what exists live. Never assume a tool name from memory.

## Before starting

1. Call `explore_platform` with no arguments. If Meta is not connected, give the `connect_url` and stop.
2. Confirm the ad account. If several are connected, list them and ask.
3. State the window for delivery errors and recent activity. If the user did not give one, say the range you will use. Do not silently default.
4. Ask at most two questions: which result the Pixel or dataset should be recording, and whether they have already shipped server-side events. If they skip, judge the quality signals the tools return and label the intended event as inferred from the pixel or dataset name.

## What to pull

Look for tools whose summaries cover delivery errors or disapprovals, an opportunity score, dataset or Pixel quality (including Conversions API where that is exposed), and recent account activity. Load schemas with `explore_platform` and `tool_names`, then read through `execute_read_tool`.

Pull the error or recommendation, the object it attaches to, and any quality or match-quality signal. Do not treat a score with no breakdown as a diagnosis. Say what the score is and what it does not tell you.

If delivery errors or dataset quality are not exposed, mark that part **Not checked** and, after answering, file one `report_platform_feedback` (`limitation`).

## How to judge

**If there is no delivery.** When the account or the window has no spend and no impressions, say so in one line and list what you checked. Skip verdict tables and segment rankings. Never fill a fixed-count list, such as a top three to five or a top ten, with invented items.

Rank issues that stop spend or blind measurement above score cosmetics.

Delivery errors and disapprovals on ads that should be live outrank an opportunity suggestion to try a new placement. A dataset that is not receiving events, or a quality signal the tool marks as poor, outranks a creative suggestion.

Read recent activity before you call something "broken since forever." A change yesterday can explain a delivery drop today. If activity is not available, say so.

Rule of thumb, labelled as such: one primary event the business recognizes, received both in the browser and on the server when they said server-side exists. Do not invent a second event. Do not tell them to turn on a product Jumon does not show you.

Opportunity-score tips that only raise spend get a lower rank unless delivery is otherwise healthy and the user asked for volume.

## Output

Lead with the three to five issues that block delivery or measurement, and the spend or the gap at stake.

Then a ranked list: issue, object, evidence, draft fix (current state, proposed change, who has to do it — ads manager versus the site).

Say what you could not check.

## Draft, don't write

This skill never calls `execute_write_tool` or `execute_write_batch`. Fixes in the ad account are a draft. Tell the user they can ask Claude to apply an ad-account change as a separate request. Site and pixel work stays a checklist for the user.

## Running unattended

When this runs as a Claude scheduled task, ask no questions. State the assumed window and account at the top. Keep the output to new delivery errors, disapprovals, and dataset problems.

## Common mistakes

- Leading with the opportunity score and burying a disapproved ad.
- Calling measurement broken when the tool only returned a score and no event detail.
- Recommending a new campaign as the fix for a rejected ad.
- Ignoring a change from yesterday that explains today's delivery.
- Applying fixes in this skill.

## Related skills

- **meta-creative-fatigue** — ads that deliver but are tired.
- **meta-breakdown-explorer** — where results come from, after delivery is healthy.
- **ad-performance-review** — Meta results for a period, next to other platforms.
