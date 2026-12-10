---
name: microsoft-negatives-sync
description: "Finds Google Ads negatives that are missing in Microsoft Advertising and drafts the adds. Use when the user asks 'sync negatives to Microsoft', 'Google negatives missing in Bing', 'Microsoft negative keywords', 'copy our negatives to Microsoft', or 'which excludes did not make it to Microsoft'. For building or cleaning the Google list itself, use google-negative-keyword-builder."
metadata:
  version: 1.0.0
---

# Microsoft negatives sync

Find negatives that exist in Google Ads and are missing in Microsoft Advertising, and draft the adds. This is for an agency or in-house paid media manager running both. Campaigns that do not match by name are called out, not guessed.

Jumon's platforms and tools change over time. Discover what exists live. Never assume a tool name from memory.

## Before starting

1. Call `explore_platform` with no arguments. If Google Ads or Microsoft Advertising is not connected, give the `connect_url` for each missing one and stop. This job needs both.
2. Confirm which Google account and which Microsoft account are the pair. If either side has several, list them and ask.
3. State that you are comparing current negatives, not a performance window. If you also look at recent search terms to explain a negative, say that window. Do not silently default.
4. Ask at most two questions: whether shared lists should map to shared lists, and any Google campaign that must not be copied. If they skip, map by name and label unmapped campaigns as skipped.

## What to pull

Look for tools whose summaries cover Google campaign negatives and Google shared negative lists, and tools whose summaries cover Microsoft negative keywords and Microsoft shared list items. Load schemas with `explore_platform` and `tool_names`, then read through `execute_read_tool`.

Pull the negative text, match type, and the campaign or list it sits on, on both sides.

If Microsoft negatives are not exposed, mark the sync **Not checked** and, after answering, file one `report_platform_feedback` (`limitation`).

## How to judge

**If there is no delivery.** When the account or the window has no spend and no impressions, say so in one line and list what you checked. Skip verdict tables and segment rankings. Never fill a fixed-count list, such as a top three to five or a top ten, with invented items.

Map campaigns by name. A Google campaign with no Microsoft campaign of a clearly matching name is unmapped. Do not stuff its negatives into a random Microsoft campaign. List it under "could not map."

Shared lists map to shared lists when the names match. Otherwise propose a destination and mark it as a proposal, not a fact.

A negative already present on the Microsoft side, same text and a match type at least as broad, is not a gap.

Do not "fix" match types on the way over unless the Google match type would be dangerous in Microsoft. If you narrow one, say why. Rule of thumb: copy the match type, and narrow a broad negative that would block a converting Microsoft keyword if you can see that keyword. Label the narrowing as a rule of thumb.

This skill does not rebuild the Google list. If the Google negatives look wrong, say so and point at `google-negative-keyword-builder`.

## Output

Lead with how many negatives are missing, and how many campaigns you could not map.

Then a draft list: negative, match type, Google source, Microsoft destination (campaign or shared list), and whether the destination was matched by name or proposed.

Then the unmapped campaigns, so nobody assumes they were synced.

## Draft, don't write

This skill never calls `execute_write_tool` or `execute_write_batch`. The list is a draft. Tell the user they can ask Claude to add the negatives as a separate request.

## Common mistakes

- Copying negatives onto a Microsoft campaign that only shares a vague name.
- Dropping shared-list negatives because they are not on a campaign.
- Re-adding negatives Microsoft already has.
- Treating an unmapped campaign as synced.
- Changing the Google list from this skill.

## Related skills

- **google-negative-keyword-builder** — builds and conflict-checks the Google list first.
- **google-search-term-miner** — where those Google negatives should have come from.
- **microsoft-recommendations-triage** — Microsoft's own suggestions, which are a different list.
