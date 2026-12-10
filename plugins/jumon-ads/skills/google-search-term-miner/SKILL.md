---
name: google-search-term-miner
description: "Sorts every Google Ads search query into keep, review, or exclude. Use when the user asks 'which search terms should I keep', 'mine my search terms', 'what queries are we paying for', 'search term report', or 'which queries should become keywords'. For building the safe negative list from those excludes, use google-negative-keyword-builder."
metadata:
  version: 1.0.0
---

# Google search term miner

Sort paid Google search queries into keep, review, or exclude, with the money on each. This is for an agency or in-house paid media manager doing the weekly query pass. It does not build the negative list. That is `google-negative-keyword-builder`.

Jumon's platforms and tools change over time. Discover what exists live. Never assume a tool name from memory.

## Before starting

1. Call `explore_platform` with no arguments. If Google Ads is not connected, give the `connect_url` and stop.
2. Confirm the account and which campaigns are in scope. Default to active Search campaigns and say so.
3. State the date window. If the user did not give one, say the range you will use. Do not silently default. A weekly pass wants a closed week or a trailing few weeks, not today alone.
4. Ask at most two questions: brand terms that must not be excluded, and the result that counts (purchases, qualified leads, calls). If they skip, infer brand from the account name and current keywords, and label it as inferred.

## What to pull

Look for a tool whose summary covers search terms for a date range, with cost and conversions, and a tool whose summary covers the keywords already in the account. Load schemas with `explore_platform` and `tool_names`, then read through `execute_read_tool`.

Pull the query, campaign, ad group, match context if present, cost, conversions, and conversion value when it exists. Note queries that are already covered by a keyword.

If cost or conversions are not on the search-term result, mark that column **Not checked** and, after answering, file one `report_platform_feedback` (`limitation`).

## How to judge

**If there is no delivery.** When the account or the window has no spend and no impressions, say so in one line and list what you checked. Skip verdict tables and segment rankings. Never fill a fixed-count list, such as a top three to five or a top ten, with invented items.

- **Keep** — the query converted, or it is clearly on-intent with enough volume to judge and it is not already covered by a tight keyword. Promote converting queries that have no keyword. Pick a match type from the query's specificity: a precise query can be exact or phrase; do not default everything to broad.
- **Exclude** — the query is irrelevant, or it is wasteful. Rule of thumb, scaled to this account: spend above about twice the account's average cost per conversion, with zero conversions, after you have allowed for conversion lag. Say that the multiple is a rule of thumb. Never mark a brand term for exclusion unless the user asked to.
- **Review** — low volume, ambiguous intent, or too new to judge. Leave these in review. Do not force them into a negative.

Do not treat a zero-conversion query with tiny spend as waste. Size the waste in money.

## Output

Lead with the three to five queries that either waste the most money or deserve a keyword, with cost and conversions.

Then three lists — keep, review, exclude — each with query, campaign, cost, and conversions.

Hand the exclude list to `google-negative-keyword-builder` rather than turning it into negatives here. Say that in one line.

## Draft, don't write

This skill never calls `execute_write_tool` or `execute_write_batch`. Keyword promotions in the keep list are a draft (query, proposed match type, ad group, current coverage). Tell the user they can ask Claude to add them as a separate request.

## Running unattended

When this runs as a Claude scheduled task, ask no questions. State the assumed window and accounts at the top. A weekly run should keep the output to new excludes and new keepers since the prior week, not the full history.

## Common mistakes

- Excluding a query that already converts on a close variant.
- Promoting every converting query to broad match.
- Calling low-spend zeros "waste."
- Hiding brand queries inside the exclude list.
- Building negatives in this skill instead of handing them off.

## Related skills

- **google-negative-keyword-builder** — turns the exclude list into safe negatives.
- **google-rsa-writer** — new ad copy once the queries worth keeping are clear.
- **wasted-spend-finder** — zero-return spend across platforms, not only search queries.
