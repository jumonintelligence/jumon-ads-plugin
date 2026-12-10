---
name: linkedin-icp-click-check
description: "Checks who is actually clicking LinkedIn ads against the stated ICP. Use when the user asks 'are we reaching the right people', 'who is clicking our LinkedIn ads', 'ICP check', 'job title report', or 'is spend going to the wrong seniority'. For a ranked list of companies to hand to sales, use linkedin-abm-company-list."
metadata:
  version: 1.0.0
---

# LinkedIn ICP click check

Show whether LinkedIn spend and clicks are landing on the people the advertiser meant to reach. This is for an agency or in-house paid media manager, not a company-target list.

Jumon's platforms and tools change over time. Discover what exists live. Never assume a tool name from memory.

## Before starting

1. Call `explore_platform` with no arguments. If LinkedIn is not connected, give the `connect_url` and stop.
2. Confirm the ad account and which campaigns are in scope. If the user named no account and several have spend, ask which one. When running unattended, pick the account with the most spend in the window and say so. Default to active campaigns and say so. Judge against the ICP of the advertiser whose account it is, not the user's own business, and say which ICP you used.
3. State the date window. If the user did not give one, say the range you will use. Do not silently default.
4. Ask at most two questions: the ICP (titles or functions, seniority, industry, company size) and whether Audience Expansion or the audience network is supposed to be on. If they skip, infer the ICP from campaign targeting and label it as inferred.

## What to pull

Look for a tool whose summary covers demographic engagement by job title, seniority, industry, and company size. Load schemas with `explore_platform` and `tool_names`, then read through `execute_read_tool`. Pull spend, clicks, and impressions for each slice you can.

Also read the campaigns' targeting enough to see include and exclude facets, and whether expansion or the audience network is on. Look for a tool whose summary covers campaign settings if the demographic tool does not.

If a dimension is not exposed, mark that cut **Not checked** and, after answering, file one `report_platform_feedback` (`limitation`).

## How to judge

**If there is no delivery.** When the account or the window has no spend and no impressions, say so in one line and list what you checked. Skip verdict tables and segment rankings. Never fill a fixed-count list, such as a top three to five or a top ten, with invented items.

Compare spend share and click share on off-ICP slices to the stated ICP. A slice can have a healthy click rate and still be the wrong buyer.

Call out expansion or audience-network leakage when off-ICP spend shows up on campaigns where those settings are on. That is a setup leak, not proof the ICP targeting failed.

Dimension slices do not roll up to company engagement. Do not add title rows and call the total "companies reached."

Rule of thumb, scaled to this account: flag a slice when it takes a material share of spend and sits clearly outside the ICP. A thin slice with a handful of clicks is a watch item, not a verdict. Say that the bar is a rule of thumb. Respect that a short window understates conversions.

**How far to read.** Rank by spend. Go deep enough to cover most of the spend. Show the top rows in the table, and state how many rows you did not review.

## Output

Lead with an ICP match score in plain language (for example "most spend is on-ICP" or "a large share of spend is off-ICP"), and the money on the worst slices.

Then the top off-ICP segments with spend, clicks, and why each fails the ICP.

Then draft targeting exclusions: facet, current state, proposed exclusion, and which campaigns. Do not apply them.

## Draft, don't write

This skill never calls `execute_write_tool` or `execute_write_batch`. Exclusions are a draft: facet, current state, proposed exclusion, campaigns. Tell the user they can ask Claude to apply them as a separate request.

## Running unattended

When this runs as a Claude scheduled task, ask no questions. If the user named no account, use the one with the most spend in the window and say so. State the assumed window, that account, and the advertiser's ICP at the top. Keep the output to off-ICP spend that needs a person today.

## Common mistakes

- Treating a demographic slice as a company list.
- Cutting a segment on a handful of clicks.
- Ignoring expansion or the audience network when off-ICP delivery is the symptom.
- Recommending a tighter include list when exclusions would do the job.
- Scoring "match" from clicks alone and hiding where the money went.

## Related skills

- **linkedin-abm-company-list** — companies to work, not titles and seniorities.
- **linkedin-account-audit** — the setup checks behind a bad ICP mix.
- **linkedin-bid-and-pacing-check** — when the issue is delivery and bids, not who clicked.
