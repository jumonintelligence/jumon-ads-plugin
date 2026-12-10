---
name: google-campaign-plan
description: "Turns a product or landing page into a full Google Search campaign plan. Use when the user asks 'plan a search campaign', 'build a campaign from this landing page', 'keyword and ad group structure', 'how should I launch this on Google', or 'draft a new search campaign'. For writing the RSA copy once the structure exists, use google-rsa-writer."
metadata:
  version: 1.0.0
---

# Google campaign plan

Draft a Search campaign from a product or a landing page: settings, ad groups, keywords, starter negatives, and one RSA outline per ad group. This is for an agency or in-house paid media manager launching something new. Nothing is created in the account.

Jumon's platforms and tools change over time. Discover what exists live. Never assume a tool name from memory.

## Before starting

1. Call `explore_platform` with no arguments. If Google Ads is not connected, give the `connect_url` and stop. Keyword ideas still need the account's planning tools.
2. Confirm which account the plan is for, so ideas and metrics match that account's currency and geo.
3. You need a product description or a landing page. If the user did not give one, ask for it. That is one of the two questions.
4. Ask at most two questions: what is being sold (page or product), and the goal plus geography if it is not on the page (leads, purchases, calls; where ads may run). If they skip the second, infer geo from the account and label it as inferred.

## What to pull

Look for tools whose summaries cover keyword ideas and keyword metrics (volume, competition, suggested bid or CPC) from a seed, URL, or product description. Load schemas with `explore_platform` and `tool_names`, then read through `execute_read_tool`.

Also look for existing campaigns that already cover the same themes, so the plan does not duplicate them. If ideas or metrics are not exposed, say the plan cannot be grounded in volume, mark that part **Not checked**, and, after answering, file one `report_platform_feedback` (`limitation`).

## How to judge

**If there is no delivery.** When the account or the window has no spend and no impressions, say so in one line and list what you checked. Skip verdict tables and segment rankings. Never fill a fixed-count list, such as a top three to five or a top ten, with invented items.

Group keywords into themes a person would understand. One ad group, one theme. Do not dump every idea into a single ad group.

Match types: exact and phrase for themes you can name tightly; do not open a new campaign on broad match alone unless the user asked for reach and you have starter negatives.

Starting budget: use volume and the CPC or suggested bid the tool returns. Rule of thumb, labelled as such: a new campaign needs enough daily budget to buy a meaningful number of clicks in its theme, or it will not learn. Scale that to the CPC you were given. Do not invent a budget with no volume data.

Bidding for a new campaign: if conversion volume is not already there, do not pretend a tCPA will work on day one. Say what has to be true (a working primary conversion, enough expected volume) and name a starting strategy the account can actually run. Point conversion setup at `google-conversion-setup-check` rather than designing it here.

Starter negatives: brand if this is a non-brand campaign, and obvious junk themes from the ideas. Hand the full safe list to `google-negative-keyword-builder` if the user wants it checked against live keywords.

## Output

Lead with the shape: how many ad groups, the budget you would start, and the bidding choice, in one short block.

Then the draft structure:

- Campaign settings: name, geo, budget, bidding, network (Search; say if you are excluding partners and why).
- Per ad group: theme, keywords with match types, starter negatives.
- One RSA draft per ad group (headlines and descriptions as an outline). Tell the user `google-rsa-writer` will ground the final lines in the schema's character limits.

Nothing in the account is created.

## Draft, don't write

This skill never calls `execute_write_tool` or `execute_write_batch`. The structure is a draft. Tell the user they can ask Claude to create it as a separate request.

## Common mistakes

- One ad group for every keyword the idea tool returned.
- A daily budget below the cost of a few clicks at the CPC you just pulled.
- A tCPA on a campaign with no conversion history.
- Skipping negatives on a non-brand campaign that will buy the brand name.
- Writing final RSA character counts from memory. Limits come from the tool schema in `google-rsa-writer`.

## Related skills

- **google-rsa-writer** — finishes headlines and descriptions inside the real character limits.
- **google-negative-keyword-builder** — checks starter negatives against live keywords.
- **google-conversion-setup-check** — the primary conversion a new campaign should optimize toward.
