---
name: meta-audience-planner
description: "Drafts Meta custom, lookalike, and interest audiences with size estimates. Use when the user asks 'plan Meta audiences', 'what lookalike should we build', 'interest targeting ideas', 'custom audience from purchasers', 'audience size for this targeting', or 'draft a Meta audience'. For where current results already come from, use meta-breakdown-explorer."
metadata:
  version: 1.0.0
---

# Meta audience planner

Draft custom, lookalike, and interest audiences, with a size and a reason for each. This is for an agency or in-house paid media manager planning a test. Nothing is created in the account.

Jumon's platforms and tools change over time. Discover what exists live. Never assume a tool name from memory.

## Before starting

1. Call `explore_platform` with no arguments. If Meta is not connected, give the `connect_url` and stop.
2. Confirm the ad account the sizes should be estimated in.
3. You need a seed or a product. If they did not name one, ask.
4. Ask at most two questions: the seed (customers, site visitors, engagers) and the country or region the audience must live in. If they skip the country, use the account's existing campaign countries and label that as inferred.

## What to pull

Look for tools whose summaries cover audience size estimates and interest suggestions from a seed term or a page. Also look for a tool whose summary lists existing custom audiences, so you do not draft a duplicate. Load schemas with `explore_platform` and `tool_names`, then read through `execute_read_tool`.

If size estimates are not exposed, still draft the audience logic and mark size **Not checked**. After answering, file one `report_platform_feedback` (`limitation`). Do not invent a reach number.

## How to judge

**If there is no delivery.** When the account or the window has no spend and no impressions, say so in one line and list what you checked. Skip verdict tables and segment rankings. Never fill a fixed-count list, such as a top three to five or a top ten, with invented items.

A useful draft names the source, the window (for site or engagement audiences), the country, and what it excludes (recent purchasers, existing customers) when the user is prospecting.

Lookalikes: start from the seed that best matches a paying customer, not from the largest pixel. Rule of thumb, labelled as such: a smaller lookalike percent is tighter and a larger one is reach. Recommend one tightness for a test, not every percent. If the seed is thin, say the lookalike will be weak instead of dressing it up.

Interests: use suggestions the tool returns. Drop interests that do not match the offer. Overlapping interests that all mean the same person are one audience, not five. Combining interests in one group widens the audience (OR). Separate groups narrow it (AND). When a size estimate is outside a useful range, size that draft both ways and show both.

Do not stack so many narrow interests that the size collapses. If the estimate comes back too small to spend, say so and widen one thing.

Check existing audiences. If a draft matches one already in the account, say "use this" instead of "create another."

## Output

Lead with the one or two audiences you would test first, the size, and why.

Then a draft table: name, type (custom, lookalike, or interest), source, country, estimated size, exclusions, rationale.

Nothing is created. Duplicates of existing audiences are marked "already exists."

## Draft, don't write

This skill never calls `execute_write_tool` or `execute_write_batch`. The table is a draft. Tell the user they can ask Claude to create an audience as a separate request.

## Common mistakes

- Inventing a size the tool did not return.
- A lookalike from a seed of everyone who ever hit the site.
- Five interest audiences that are the same people.
- Drafting a custom audience that already exists.
- Creating the audience at the end of the plan.

## Related skills

- **meta-breakdown-explorer** — which current segments deserve an audience before you invent one.
- **meta-account-health** — a pixel or dataset that is not recording will make a weak seed.
- **wasted-spend-finder** — spend already going to people who do not convert.
