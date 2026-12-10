---
name: linkedin-abm-company-list
description: "Turns LinkedIn ad engagement into a ranked ABM company list a sales team can work. Use when the user asks 'which companies engaged with our ads', 'build an ABM list from LinkedIn', 'net-new companies from our ads', 'who should sales call from LinkedIn', or 'company list from ad engagement'. For who clicked versus the stated ICP by title, seniority, or industry, use linkedin-icp-click-check."
metadata:
  version: 1.1.0
---

# LinkedIn ABM company list

Build one ranked list of companies worth a sales conversation, from LinkedIn ad engagement. This is for an agency or in-house paid media manager handing a list to sales, not a performance review.

Jumon's platforms and tools change over time. Discover what exists live. Never assume a tool name from memory.

## Before starting

1. Call `explore_platform` with no arguments. If LinkedIn is not connected, give the `connect_url` and stop.
2. Confirm the ad account. If the user named no account and several have spend, ask which one. When running unattended, pick the account with the most spend in the window and say so. Judge against the ICP of the advertiser whose account it is, not the user's own business, and say which ICP you used.
3. State the date window, and a compare window when the user wants net-new companies. If they did not name dates, say the range you will use. Do not silently default. Prefer a closed multi-day window.
4. Ask at most two questions, and only if the answer changes who qualifies: the ICP (industry, company size, geography) and whether they want the most engaged companies, net-new companies, or both. If they skip, infer from campaign targeting and label it as inferred.

## What to pull

Look for a tool whose summary covers company-level ad engagement, including a ranked mode and a net-new mode that needs a compare window. Load its schema with `explore_platform` and `tool_names` before calling it through `execute_read_tool`.

Pull company name, domain when present, engagement signals (not just one click count), and any truncation or privacy note on the response. Scope a large account to the campaigns the user named. Page through while the response says more rows exist.

If a field you need is not exposed, mark that part **Not checked** and, after answering, file one `report_platform_feedback` (`limitation`).

## How to judge

**If there is no delivery.** When the account or the window has no spend and no impressions, say so in one line and list what you checked. Skip verdict tables and segment rankings. Never fill a fixed-count list, such as a top three to five or a top ten, with invented items.

Filter to the ICP first. Companies outside it go in a short "outside ICP" note, not on the upload list.

Separate real engagement from one-click noise. Rule of thumb, scaled to this account: one click with no other signal and negligible delivery is noise. Repeat engagement, several signal types, or meaningful delivery qualifies. Say that this bar is a rule of thumb.

Treat "new" carefully. A company missing from the compare window because of a privacy threshold is not a new logo. If the result is truncated, say the net-new list is not complete. Do not present it as the full set of companies that showed up.

Company engagement is not a rollup of job-title or seniority slices. Do not mix those cuts into this list.

**How far to read.** Rank by engagement, since that is the measure on this list. Go deep enough to cover most of the engagement. Show the top rows in the table, and state how many rows you did not review.

## Output

Lead with the three to five companies that most deserve a conversation, and the money or delivery behind them. If spend is not on the company row, say so and size by the engagement signals you do have.

Then a ranked table: company, domain, engagement signals, why it qualifies.

Then a draft company list in the shape of a company-list matched audience: one company per line, with domain when you have it. Do not create the audience. It is not ready to upload until the create step has checked the matched-audience minimum and the build time.

## Draft, don't write

This skill never calls `execute_write_tool` or `execute_write_batch`. The list above is a draft. Tell the user they can ask Claude to create the matched audience as a separate request. That request follows `linkedin-audience-builder` for a company-list matched audience, including the member minimum and the multi-day build. Read those constraints there and in the tool schema. Do not promise the list can be used the day it is uploaded.

## Common mistakes

- Calling a company "new" when a privacy threshold or a truncated compare window hid it.
- Putting one-click noise on a sales list.
- Building the list from job-title slices and calling it company engagement.
- Dropping the ICP filter because the engagement ranking looked impressive.
- Inventing domains that the tool did not return.
- Treating the draft as ready to upload before the matched-audience minimum and build time are checked.

## Related skills

- **linkedin-icp-click-check** — who is clicking, by title, seniority, industry, and company size.
- **linkedin-audience-builder** — company-list matched audiences, including the member minimum and the build time. This skill only drafts the company list.
- **linkedin-account-audit** — whether the campaigns feeding this list are set up soundly.
