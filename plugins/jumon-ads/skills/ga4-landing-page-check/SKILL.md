---
name: ga4-landing-page-check
description: "Compares ad clicks with GA4 sessions, engagement, and key events by landing page. Use when the user asks 'clicks versus sessions', 'which landing pages waste ad clicks', 'GA4 landing page check', 'engagement rate on paid pages', or 'why do clicks not show up in GA4'. For platform-reported conversions versus GA4 key events, use ga4-conversion-reconciliation."
metadata:
  version: 1.0.0
---

# GA4 landing page check

Find landing pages where ad clicks do not become sessions, or sessions do not engage or fire a key event. This is for an agency or in-house paid media manager. The gap is a clue, not a single broken number.

Jumon's platforms and tools change over time. Discover what exists live. Never assume a tool name from memory.

## Before starting

1. Call `explore_platform` with no arguments. If GA4 is not connected, give the `connect_url` and stop. For each ad platform you will compare, if it is not connected, give its `connect_url` and compare the ones that are.
2. Confirm the GA4 property and the ad accounts. A property that mixes several brands will lie about one client's pages. Say which property you are using.
3. State the date window. If the user did not give one, say the range you will use. Do not silently default. Pass the same calendar dates to ads and to GA4. GA4 buckets in the property timezone. Each ad platform buckets in its own. Say that the comparison is approximate.
4. Ask at most two questions: which key event means the page did its job, and which campaigns or platforms are in scope. If they skip, use the property's key events and every connected ad platform, and label that as inferred.

## What to pull

Look for a tool whose summary covers GA4 landing pages with sessions, engagement, and key events. On each connected ad platform, look for a tool whose summary covers clicks and cost by landing page or final URL. Load schemas with `explore_platform` and `tool_names`, then read through `execute_read_tool`.

Match pages on the URL path. Say when tracking parameters stop a clean match, and group those rather than calling them different pages.

If landing-page clicks are not exposed on a platform, mark that platform's click side **Not checked** and, after answering, file one `report_platform_feedback` (`limitation`).

## How to judge

**If there is no delivery.** When the account or the window has no spend and no impressions, say so in one line and list what you checked. Skip verdict tables and segment rankings. Never fill a fixed-count list, such as a top three to five or a top ten, with invented items.

Click-to-session loss: many ad clicks and far fewer GA4 sessions on the same page. Likely causes to name, not to assert as fact: tagging missing on that URL, a redirect that drops the click id, a consent banner that blocks the tag, or the dates not being the same wall-clock day. Pick the likely cause from the evidence (one page versus every page, one platform versus all).

Low engagement: sessions arrive but engagement is poor versus the property's other paid pages. That is the page or the message match, not the tag.

Key events: sessions and engagement look fine but the key event does not fire on a page where it should. That is tracking or the offer, and it belongs in `ga4-conversion-reconciliation` if the question is account-wide.

Rule of thumb, labelled as such: a page is worth a fix when it takes meaningful click cost and its session or key-event rate is far behind the other paid pages in this property. Scale "meaningful" to this account. A page with a handful of clicks is a watch item.

Do not sum click costs across currencies.

## Output

Lead with the pages that waste the most click cost or fail engagement, three to five of them.

Then a table: page, platform, clicks, cost, GA4 sessions, engagement, key events, and the likely issue (tagging, redirect, consent, message match, or thin data).

Then the fixes: page, current symptom, proposed fix, and whether it is a site change or an ad-URL change.

## Draft, don't write

This skill never calls `execute_write_tool` or `execute_write_batch`. URL or ad changes are a draft. Tell the user they can ask Claude to apply an ad change as a separate request. Site and tag fixes stay a checklist.

## Common mistakes

- Treating a click-to-session gap as proof the page is bad. It is often the tag.
- Comparing today on one platform with today on GA4 as if the clocks matched.
- Calling every URL with different query strings a different page.
- Ignoring a property timezone note.
- Recommending more budget for a page that does not engage.

## Related skills

- **ga4-conversion-reconciliation** — platform conversions versus GA4 key events by campaign.
- **wasted-spend-finder** — spend with no platform conversion, which may be a different page than this list.
- **google-rsa-writer** — when the ad promise and the page do not match.
