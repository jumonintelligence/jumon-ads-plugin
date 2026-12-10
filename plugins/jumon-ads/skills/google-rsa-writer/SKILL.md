---
name: google-rsa-writer
description: "Drafts Google responsive search ad headlines and descriptions from what already works. Use when the user asks 'write RSA copy', 'new headlines for this ad group', 'refresh our search ads', 'ad copy from the landing page', or 'we need more RSA assets'. For the campaign and keyword structure before any ads exist, use google-campaign-plan."
metadata:
  version: 1.0.0
---

# Google RSA writer

Draft headlines and descriptions for responsive search ads, grounded in the ad group's keywords and in assets that already perform. This is for an agency or in-house paid media manager. Ads are not created.

Jumon's platforms and tools change over time. Discover what exists live. Never assume a tool name from memory.

## Before starting

1. Call `explore_platform` with no arguments. If Google Ads is not connected, give the `connect_url` and stop.
2. Confirm the account, campaign, and ad group. If they have no campaign yet, stop and point them at `google-campaign-plan`.
3. State whether you are refreshing an existing RSA or drafting a new one. If they did not say, look for an existing RSA and say which you are doing.
4. Ask at most two questions: the offer and any claim you must not make, and a landing page if the ads should match a specific URL. If they skip, use the ad group's current final URL and the keywords as the brief, and label that as inferred.

## What to pull

Look for tools whose summaries cover existing responsive search ads, asset performance labels (which headlines and descriptions are serving well), and the keywords in the ad group. Load schemas with `explore_platform` and `tool_names`, then read through `execute_read_tool`.

Read the schema's maximum lengths for headlines and descriptions before you write. Count characters against those limits. If the schema does not state a limit, say so and do not invent one from memory.

If asset labels are not exposed, write from keywords and the landing page and mark performance labels **Not checked**. After answering, file one `report_platform_feedback` (`limitation`).

## How to judge

**If there is no delivery.** When the account or the window has no spend and no impressions, say so in one line and list what you checked. Skip verdict tables and segment rankings. Never fill a fixed-count list, such as a top three to five or a top ten, with invented items.

Cover four jobs across the asset set: benefit, proof, offer, and call to action. Do not write fifteen headlines that all say the same benefit.

Use keywords in some headlines so the ad can stay relevant. Do not stuff every keyword into every line.

Pin only when a line must show (a legal line, a brand line the user required). Say which asset you pinned and why. An ad that pins everything is not responsive.

Prefer themes that already have a strong performance label. Do not repeat a label the tool marks as low unless you are deliberately replacing it, and say that.

Rule of thumb: a new RSA should be able to mix and match, so headlines must still make sense in any pair. Label that as a rule of thumb. Read combinations out loud before you finish.

## Output

Lead with the three to five lines you would ship first, and which existing assets they replace or sit beside.

Then, per ad group, a draft: headlines and descriptions, each with its character count against the schema limit, the job it does (benefit, proof, offer, CTA), and any pin.

Note assets you would pause only as a suggestion next to a low label. Do not pause them here.

## Draft, don't write

This skill never calls `execute_write_tool` or `execute_write_batch`. The copy is a draft. Tell the user they can ask Claude to create or update the ad as a separate request.

## Common mistakes

- Inventing character limits instead of reading the schema.
- Pinning most headlines "so the ad looks right."
- Ignoring asset labels and rewriting lines that are already the best ones.
- Writing copy that does not match the landing page.
- One headline repeated with the keyword swapped.

## Related skills

- **google-campaign-plan** — structure and keywords before this copy exists.
- **google-search-term-miner** — queries customers actually type, for language in the ads.
- **google-conversion-setup-check** — a new ad will not fix bidding aimed at the wrong action.
