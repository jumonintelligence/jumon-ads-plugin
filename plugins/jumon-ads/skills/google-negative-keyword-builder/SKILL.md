---
name: google-negative-keyword-builder
description: "Builds a safe Google Ads negative keyword list that will not block converting traffic. Use when the user asks 'build my negative keywords', 'what should I exclude in Google Ads', 'shared negative list', 'these queries are wasting money', or 'check my negatives for conflicts'. For sorting queries into keep, review, or exclude first, use google-search-term-miner."
metadata:
  version: 1.0.0
---

# Google negative keyword builder

Turn wasteful or irrelevant queries into a negative list that does not block a converting keyword. This is for an agency or in-house paid media manager. It drafts the list. It does not add it.

Jumon's platforms and tools change over time. Discover what exists live. Never assume a tool name from memory.

## Before starting

1. Call `explore_platform` with no arguments. If Google Ads is not connected, give the `connect_url` and stop.
2. Confirm the account. If the user already has an exclude list from `google-search-term-miner`, use that. If not, say you will pull search terms yourself.
3. State the date window for search terms and conflicts. If the user did not give one, say the range you will use. Do not silently default.
4. Ask at most two questions: brand and converting themes that must stay eligible, and whether new negatives belong on a shared list or on specific campaigns. If they skip, prefer a shared list for themes that are wasteful everywhere, and label that choice as inferred.

## What to pull

Look for tools whose summaries cover search terms, existing campaign negatives, shared negative lists, and a conflict check between negatives and active keywords. Load schemas with `explore_platform` and `tool_names`, then read through `execute_read_tool`.

Pull the query or theme, where a negative already exists, and any conflict the audit returns (a negative that would block a live keyword).

If the conflict check is not exposed, mark conflicts **Not checked**, say you cannot prove the list is safe, and, after answering, file one `report_platform_feedback` (`limitation`).

## How to judge

**If there is no delivery.** When the account or the window has no spend and no impressions, say so in one line and list what you checked. Skip verdict tables and segment rankings. Never fill a fixed-count list, such as a top three to five or a top ten, with invented items.

Choose match type on purpose. Rule of thumb: exact for a single junk query, phrase for a recurring irrelevant theme, broad only when every query containing that token is waste. Label it as a rule of thumb. A broad negative is the one most likely to block a converter.

Put a negative on a shared list when the theme is wasteful in every campaign. Keep it on one campaign when another campaign should still buy that query.

Never add a negative that blocks an active converting keyword. If the conflict audit flags one, drop it or narrow the match type, and show the conflict in the output.

Do not re-add a negative that already exists at the same level.

## Output

Lead with anything already conflicting, and the wasted spend the new list would cover.

Then draft negatives grouped by destination (shared list, or a named campaign): negative, match type, destination, reason, and the cost of the queries behind it.

Then the conflicts you found in the account today, even when you are not adding those terms.

## Draft, don't write

This skill never calls `execute_write_tool` or `execute_write_batch`. The list is a draft. Tell the user they can ask Claude to add the negatives as a separate request.

## Common mistakes

- Adding a negative that blocks a keyword with conversions.
- Using broad match for a token the brand still needs.
- Duplicating a negative that is already on the shared list.
- Putting a one-campaign problem on an account-wide list.
- Shipping the exclude list from the miner without a conflict check.

## Related skills

- **google-search-term-miner** — classifies queries before this skill builds negatives.
- **microsoft-negatives-sync** — finds which of these negatives are missing in Microsoft.
- **google-pmax-search-terms** — Performance Max themes that may need account-level negatives.
