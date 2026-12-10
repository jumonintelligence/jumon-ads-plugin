---
name: ga4-conversion-reconciliation
description: "Compares platform-reported conversions with GA4 key events by source, medium, and campaign. Use when the user asks 'GA4 versus Google Ads conversions', 'why do platform conversions not match GA4', 'reconcile key events', 'paid conversions versus analytics', or 'which campaigns are missing in GA4'. For clicks versus sessions on landing pages, use ga4-landing-page-check."
metadata:
  version: 1.1.0
---

# GA4 conversion reconciliation

Put platform-reported conversions next to GA4 key events and explain the gaps. This is for an agency or in-house paid media manager. The two numbers are not supposed to match exactly. A broken gap looks different from a normal one.

Jumon's platforms and tools change over time. Discover what exists live. Never assume a tool name from memory.

## Before starting

1. Call `explore_platform` with no arguments. If GA4 is not connected, give the `connect_url` and stop. Skip an ad platform that is not connected after giving its `connect_url`.
2. Confirm the GA4 property and the ad accounts. Say which key events you will treat as the comparison.
3. State the date window. If the user did not give one, say the range you will use. Do not silently default. Use the same calendar dates on every platform. Disclose GA4's property timezone and each ad platform's reporting timezone. Do not claim the days are the same wall-clock window.
4. Ask at most two questions: which key event is the one the business trusts, and which platform conversions should be in the comparison (primary actions only, or every action). If they skip, use GA4 key events and each platform's primary conversions, and label that as inferred.

## What to pull

Look for tools whose summaries cover GA4 key events and traffic acquisition by source, medium, and campaign. On each connected ad platform, look for a tool whose summary covers conversions by campaign for the same dates. Load schemas with `explore_platform` and `tool_names`, then read through `execute_read_tool`.

Match on campaign name where that is all both sides share. Say when names do not line up. Do not force a match.

If a platform cannot break conversions out by campaign, compare at account level and mark the campaign cut **Not checked**. After answering, file one `report_platform_feedback` (`limitation`).

## How to judge

**If there is no delivery.** When the account or the window has no spend and no impressions, say so in one line and list what you checked. Skip verdict tables and segment rankings. Never fill a fixed-count list, such as a top three to five or a top ten, with invented items.

A gap is normal when you can name the definition difference: attribution window, view-through counted on the platform and not in GA4, consent mode dropping analytics hits, or a key event that is not the same action as the platform conversion.

A gap is a tracking problem when one side is near zero and the other is not, for a campaign that clearly spent; when a source that should appear in GA4 is missing; or when the ratio is wild on one campaign and ordinary on the rest. Say "likely tracking" only in those cases.

Do not average the two numbers into a "real" conversion count. Present both.

Google Ads primary-action setup can create a gap by itself. When the Google side is the outlier, point at `google-conversion-setup-check` instead of blaming GA4.

Rule of thumb, labelled as such: investigate campaigns where one side is zero, or where the ratio is far from that platform's other campaigns in the same window. A modest, even gap across the account is a definition difference. Write that down and move on.

Do not sum currencies. Conversions can be compared. Spend across currencies cannot.

## Output

Lead with the gaps that look broken, three to five at most, each with the likely cause.

Then a side-by-side table: platform, campaign, platform conversions, GA4 key events, source / medium if you have it, and the likely cause (attribution, view-through, consent, tagging, naming, or thin data).

Then what to fix, split into tracking checklist versus a draft ad-account change (for example a primary conversion that should not be primary).

## Draft, don't write

This skill never calls `execute_write_tool` or `execute_write_batch`. Any ad-account change is a draft. Tell the user they can ask Claude to apply it as a separate request. Tag and consent fixes stay a checklist.

## Common mistakes

- Forcing the two numbers to match.
- Calling every gap a broken pixel.
- Ignoring view-through and attribution windows.
- Matching campaigns with similar names that are different efforts.
- Hiding the timezone difference.

## Related skills

- **ga4-landing-page-check** — clicks versus sessions and engagement, before the conversion comparison.
- **google-conversion-setup-check** — when Google Ads is counting the wrong action.
- **meta-account-health** — Pixel and dataset quality when the Meta side is the one that disagrees.
