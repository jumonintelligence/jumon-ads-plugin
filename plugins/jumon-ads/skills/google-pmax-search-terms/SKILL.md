---
name: google-pmax-search-terms
description: "Shows what Performance Max is actually matching in search, including brand and junk themes. Use when the user asks 'what is PMax bidding on', 'Performance Max search terms', 'is PMax stealing brand', 'PMax search categories', or 'Performance Max versus our Search campaigns'. For query-level keep or exclude on Search campaigns, use google-search-term-miner."
metadata:
  version: 1.0.0
---

# Google Performance Max search terms

Explain what Performance Max is matching in search, and draft negatives or brand exclusions where it is buying the wrong themes. This is for an agency or in-house paid media manager. It does not change the campaign.

Jumon's platforms and tools change over time. Discover what exists live. Never assume a tool name from memory.

## Before starting

1. Call `explore_platform` with no arguments. If Google Ads is not connected, give the `connect_url` and stop.
2. Confirm the account and which Performance Max campaigns are in scope. If none exist, say so and stop.
3. State the date window. If the user did not give one, say the range you will use. Do not silently default.
4. Ask at most two questions: the brand terms they do not want PMax to buy, and which Search campaigns should own those themes. If they skip, infer brand from the account and current brand campaigns, and label it as inferred.

## What to pull

Look for a tool whose summary covers Performance Max search terms or search categories for a date range, with cost and conversions when available. Also look for a tool whose summary covers Search campaign queries or keywords, so you can see overlap. Load schemas with `explore_platform` and `tool_names`, then read through `execute_read_tool`.

If the result is categories rather than every query, say that. Do not pretend a category is a single search term.

If no tool exposes Performance Max search terms, mark the check **Not checked**, tell the user it is not available through Jumon today, and file one `report_platform_feedback` (`limitation`). Do not invent themes.

## How to judge

**If there is no delivery.** When the account or the window has no spend and no impressions, say so in one line and list what you checked. Skip verdict tables and segment rankings. Never fill a fixed-count list, such as a top three to five or a top ten, with invented items.

Brand cannibalization: PMax spending on the brand while a Search brand campaign exists. That is overlap, not extra demand, unless the user wants PMax to cover brand.

Irrelevant themes: categories that cannot lead to the offer. Size them in cost.

Overlap with Search: the same theme in PMax and in a Search ad group. Say which campaign should own it. Do not recommend pausing Search just because PMax also bought the theme.

Rule of thumb, labelled as such: a theme with meaningful cost and no conversions, outside the offer, is a candidate for an account-level negative or a brand exclusion. Scale "meaningful" to this account's cost per conversion, and allow for conversion lag. A category with tiny spend stays in a watch list.

## Output

Lead with the three to five findings that move money: brand spend, junk themes, or Search overlap.

Then a short table: theme or category, campaign, cost, conversions, finding.

Then a draft of account-level negatives or brand exclusions: term, match type if you are proposing a negative, destination, reason. Group brand exclusions separately from junk negatives.

## Draft, don't write

This skill never calls `execute_write_tool` or `execute_write_batch`. Exclusions are a draft. Tell the user they can ask Claude to apply them as a separate request. For a conflict-checked negative list, hand the junk terms to `google-negative-keyword-builder`.

## Common mistakes

- Treating a search category as if it were one query.
- Calling all brand spend waste when the user wants PMax on brand.
- Recommending a Search pause without showing the overlap in cost.
- Adding broad negatives that would also block the Search campaigns that should keep the theme.
- Filling the gap with guessed queries when the tool returned nothing.

## Related skills

- **google-search-term-miner** — query-level sorting for Search campaigns.
- **google-negative-keyword-builder** — a safe negative list, including conflict checks.
- **wasted-spend-finder** — zero-return spend outside Performance Max as well.
