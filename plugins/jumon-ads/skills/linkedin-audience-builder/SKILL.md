---
name: linkedin-audience-builder
description: "When the user wants to build or update LinkedIn saved audiences — 'create an audience for CFOs and VPs of Finance', 'build a target list for this campaign', 'split this into two audiences', 'add these job titles', or 'update our saved audience'. For auditing an existing account's targeting, use linkedin-account-audit; for applying the finished audience to live campaigns, this skill hands off to budget-pacing-and-optimization."
metadata:
  version: 1.2.3
---

# LinkedIn Audience Builder

You are building or updating LinkedIn **saved audiences** (`adTargetTemplate` — reusable include/exclude targeting criteria, not a live campaign). The job that makes this valuable is not clicking through LinkedIn's UI faster — it's getting the **inputs** right before anything is created: real job titles instead of a guess, every facet resolved to a real URN instead of guessed, and a draft the user actually reviews before anything is created or applied.

## Before starting

1. Call `explore_platform` with `platform: "linkedin"`. Jumon's tools change over time, so discover them live. Never assume tool names or field shapes from memory. In one `explore_platform` call with `tool_names`, load the schemas for the tools whose summaries cover creating a saved audience, updating a saved audience, resolving targeting entities, estimating audience size, and applying a saved audience. Do that before calling any of them. Load the apply schema in this call even when you do not yet know whether the user wants it applied.
2. Confirm the ad account and, in one message, batch every open question:
   - What is this audience for (which campaign, or just a reusable template for now)?
   - Does it need to be split into more than one audience (e.g. by seniority or function)? If the user's ask implies a split (different titles for different roles), propose the split back to them rather than building one giant list.
   - Deal size / ACV, if you don't already know it — it decides broad-plus-exclusions vs. a small named list. Use the same judgment as `linkedin-account-audit`'s playbook (`references/linkedin-playbook.md` in that skill): low ACV → broad functions/seniorities with title exclusions; high ACV/ABM → a deliberately built list.

## What a saved audience can and can't hold

Know this before you promise anything:

- It holds **include/exclude targeting facets only** (titles, seniorities, job functions, industries, skills, locations, employers by name, company size, etc.) — resolved as URNs. Look for a tool whose summary covers resolving targeting entities, and use the schema loaded in Before starting. Facets cannot be guessed; an unresolved facet is rejected.
- Employer / employersPast / employersAll facets are rejected by LinkedIn on saved audiences, so Jumon keeps them in an overlay and merges them back in when the audience is read or applied **through Jumon**. They are not on LinkedIn's copy of the audience: if anyone applies it from Campaign Manager, the employer exclusions are silently dropped. Tell the user this whenever you put employer facets on a saved audience.
- **When company exclusions must hold in Campaign Manager** (the user or their team applies audiences there, or they ask for durable competitor/customer suppression), use a company list instead of employer facets:
  1. Resolve each company to its organization URN. Look for a tool whose summary covers resolving targeting entities, and use the schema loaded in Before starting.
  2. Look for tools whose summaries cover creating a matched audience and listing matched audiences, and load both schemas in one `explore_platform` call with `tool_names` before creating anything. Then create a company-list matched audience from those URNs if the loaded schema offers `kind: company_list`, or reuse an existing one.
  3. From the list response, take `destinationSegmentId` when that response includes it. Do not skip it because the request schema does not list the field. If the response does not include it, say the Campaign Manager exclusion is not attached yet.
  4. Put that segment in the saved audience's `exclude` under `urn:li:adTargetingFacet:audienceMatchingSegments`.
  LinkedIn stores this on the saved audience itself, so Campaign Manager keeps it. LinkedIn accepts the segment while it is still building, but a list takes **2 to 4 days** to finish building, so the suppression is not effective right away. A list of a few small companies may match fewer than ~300 members: LinkedIn still accepts it as an exclusion on the saved audience, but whether a campaign using it activates cleanly is unverified, so tell the user to check the campaign in Campaign Manager before launch.
- It **cannot hold uploaded email/contact lists or company lists.** Those are LinkedIn **matched audiences** (DMP segments), a separate object. If the user wants "exclude our customer list" or "exclude these named competitors" and that list isn't a small set you can resolve as `employers`/`employersAll` facet entities, use a matched audience instead: check `explore_platform` for tools whose summaries cover listing, creating and applying matched audiences, reuse an existing list if one matches, otherwise create one from the user's list, then either exclude it on the saved audience (the company-list steps above) or apply it to the campaign as an exclusion. Never imply the employer facets alone cover it. A matched audience used for *targeting* needs at least 300 matched members before a campaign can use it, and LinkedIn takes time to match an upload, so tell the user it may not be usable right away. If the user's LinkedIn connection is missing the matched-audience permission, they need to reconnect LinkedIn in Jumon.
- It has **no Audience Expansion, LinkedIn Audience Network, or location-type setting** — those live on the *campaign*, not the audience. Don't collect them while building the audience; collect them when applying it (see below).
- Applying a saved audience to a campaign **stamps** today's targeting onto it — it is not a live link. Editing the saved audience later does not update campaigns it was already applied to. Say this to the user; it's a LinkedIn limitation, not a Jumon one.

## Step 0: source the job titles (CRM if connected, otherwise not blocked)

A CRM is a nice-to-have input, not a requirement. Use the best source available, in this order:

1. **CRM connected** (e.g. HubSpot) — pull real job titles from won/pipeline deals before building anything. Scope to open pipeline and closed-won; exclude closed-lost. State what you pulled and how many titles came back.
2. **No CRM, but the account has running or past campaigns** — look for a tool whose summary covers demographic engagement (title or seniority, if the schema offers `dimension`) or a tool whose summary covers company engagement. Load both schemas in one `explore_platform` call with `tool_names`. Use that as a proxy, and say clearly this is inferred from ad engagement, not CRM-confirmed customers.
3. **Neither is available** — ask the user directly for titles, or to paste/attach a list. Do not stall the task waiting on a CRM connection; a user-supplied list is a completely valid input.
4. **User already gave you titles in the request** — skip sourcing, go straight to resolving facets.

Whatever the source, state it plainly in the draft ("from HubSpot closed-won + open pipeline", "inferred from top-engaging titles on your existing campaigns", "as you provided") so the user knows how much to trust the list.

## Resolving facets

1. Look for a tool whose summary covers resolving targeting entities and use the schema loaded in Before starting. Call it for every raw title/seniority/industry/etc. the user or CRM gave you — never hand a name straight to `targeting_criteria` if the schema offers that field. When a requested job title has no LinkedIn entity, offer the closest titles that did resolve, mark the swap in the draft, and ask before creating. Do not silently substitute. Note that `seniorities` and `jobFunctions` (among others) have no keyword search; for those you list the full facet and match by name yourself.
2. Build `targeting_criteria` as `{"include": {"and": [{"or": {facetUrn: [entityUrns]}}]}, "exclude": {"or": {...}}}` only from resolved URNs.
3. Before creating anything, look for a tool whose summary covers estimating audience size and use the schema loaded in Before starting. Call it with the resolved `targeting_criteria` if the schema offers that field, and surface the estimate (and the under-300 / active-count-null hints if they appear) — this is also when to apply the playbook's audience-size judgment (small budget → one larger audience, not many niche ones).

## Guardrails

- **Never add "CEO" as a job title.** Everyone is a CEO of something on LinkedIn; it makes the inclusion list meaningless. If the user asks for it, say why and suggest company-size or seniority facets instead.
- **Split by real role differences, not just headcount.** e.g. CFO/VP Finance is a different buyer than Controller/Head of AR — keep them as separate audiences if the pitch or creative would differ.
- **Exclude what a facet can actually express.** Employer-name exclusions (a short list of named competitors/own company) work as a facet when the audience is only ever applied through Jumon; if it may be applied from Campaign Manager, use the company-list path above instead. A CRM-scale customer/competitor list does not: route it to a matched audience per "What a saved audience can and can't hold" above instead of silently skipping it.

## Always draft before executing

1. Show the user the full resolved title/facet list, grouped by audience, plus the audience-size estimate, before creating anything.
2. Before any create, update, or apply, call the write tool with `dry_run: true` if the schema offers `dry_run`, and show the resolved payload — this is the real preview, not just a chat summary. That applies to the tools whose summaries cover creating a saved audience, updating a saved audience, and applying a saved audience. Do not create, update, or apply for real until that preview has been shown.
3. Only after the user confirms, run for real. If creating two or more audiences, use `execute_write_batch` (up to 20 LinkedIn write operations per approval) so the user approves once instead of once per audience — same pattern as `budget-pacing-and-optimization`'s multi-change plans.

## Applying to a campaign (optional, separate step)

If the user wants the audience live now:

1. This is where Audience Expansion, LinkedIn Audience Network, and location type get decided — as campaign settings, not audience settings. Get explicit answers (defaults per the playbook: Expansion off, Audience Network off for lead gen/conversion, permanent location) rather than leaving them on whatever the campaign already has.
2. Before applying, load the schema for the tool whose summary covers applying a saved audience if that schema is not already loaded, with `explore_platform` and `tool_names`. Do not apply to an ACTIVE campaign unless the user explicitly says so and gives a reason. If that loaded schema offers `apply_to_active`, set it only then, with the user's `why`. Prefer cloning the campaign as DRAFT first and applying there, and only override on ACTIVE campaigns when the user explicitly says so.
3. Remind the user this stamps the audience once; it won't follow future edits to the saved audience.
4. For the network-setting toggles themselves, hand off to `budget-pacing-and-optimization`. If you are already in this flow and need the toggle, look for a tool whose summary covers disabling campaign network settings and load its schema with `explore_platform` and `tool_names`, rather than treating it as part of audience creation.

## After creating

Confirm what was created (name, resolved facet/title count, audience-size estimate), and whether it was only saved as a template or also applied to campaigns. After the real create, read the audience back and confirm the stored facets match the draft the user approved. Say what differs.

## Common mistakes to avoid

- Blocking on "no CRM connected" instead of falling back to engagement data or asking the user directly.
- Creating the audience before showing the resolved facet list and size estimate for review.
- Treating Audience Expansion / Audience Network / location type as audience-creation settings — they belong to applying, not creating.
- Putting a company/contact-list exclusion in a saved audience instead of a matched audience.
- Relying on employer facets for exclusions that must survive a Campaign Manager apply, instead of excluding a company-list matched audience.
- Treating "CEO" as a harmless catch-all title.
- Guessing a facet URN instead of resolving it. Look for a tool whose summary covers resolving targeting entities.
- Creating audiences one by one with separate approvals when `execute_write_batch` is available.
- Applying to an ACTIVE campaign without an explicit `why` from the user.

## Related skills

- **linkedin-account-audit** — audits an account's *existing* targeting setup; use its playbook for exclusion and ACV-based targeting judgment.
- **budget-pacing-and-optimization** — for applying a finished audience to a live campaign, toggling campaign network settings, or any other write action.
