---
name: linkedin-lead-form-doctor
description: "Diagnoses why LinkedIn lead forms underperform and drafts a tighter form. Use when the user asks 'why is my lead form weak', 'form opens but no submits', 'junk LinkedIn leads', 'review my lead gen form', or 'missing hidden fields on the form'. For a full account setup audit, use linkedin-account-audit."
metadata:
  version: 1.0.0
---

# LinkedIn lead form doctor

Explain why specific LinkedIn lead forms are wasting opens or producing junk, and draft a revised form. This is for an agency or in-house paid media manager who owns lead gen, not a full account audit.

Jumon's platforms and tools change over time. Discover what exists live. Never assume a tool name from memory.

## Before starting

1. Call `explore_platform` with no arguments. If LinkedIn is not connected, give the `connect_url` and stop.
2. Confirm the ad account and which forms or campaigns are in scope. If the user named no account and several have spend, ask which one. When running unattended, pick the account with the most spend in the window and say so. If they did not name a form, review forms attached to active lead campaigns and say so. Judge against the ICP of the advertiser whose account it is, not the user's own business, and say which ICP you used.
3. State the date window for opens and leads. If the user did not give one, say the range you will use. Do not silently default.
4. Ask at most two questions: what a qualified lead looks like, and which hidden fields the CRM needs. If they skip, infer from the current questions and label it as inferred.

## What to pull

Look for tools whose summaries cover listing lead forms (questions, hidden fields, consent) and listing a sample of form responses, plus creative or campaign stats that include form opens and leads. Load schemas with `explore_platform` and `tool_names`, then read through `execute_read_tool`.

For each form in scope, pull the question list, which fields are prefilled, hidden fields, and the open-to-submit picture. Get form opens per form by mapping each creative to the lead form it uses. Do not treat an account-level open total as that form's opens. Read a sample of responses for junk patterns. Do not dump every response into the answer.

If responses or opens are not exposed, mark that check **Not checked** and, after answering, file one `report_platform_feedback` (`limitation`).

## How to judge

**If there is no delivery.** When the account or the window has no spend and no impressions, say so in one line and list what you checked. Skip verdict tables and segment rankings. Never fill a fixed-count list, such as a top three to five or a top ten, with invented items.

Judge friction, not taste. Rule of thumb, scaled to the offer: a high-commitment offer can carry more custom questions; a light offer should not. A form that asks several qualifying questions on top of contact fields is high friction unless the user asked for that gate. Label the bar as a rule of thumb.

Check prefill. Questions that repeat data LinkedIn can already prefill add drop-off without adding qualification.

Compare open-to-submit with the account's other forms in the same window. A form far behind its siblings is the problem, not "LinkedIn leads are bad."

Judge Message Ad (InMail) forms and Sponsored Content forms against separate bars. Never use one open-to-submit benchmark for both.

Read the sample for junk: titles or companies that miss the ICP, empty qualifying answers, or the same weak pattern repeating. A few odd leads are not a verdict.

Flag missing hidden fields when the user needs CRM attribution (campaign, creative, or offer) and the form has none.

**How far to read.** Rank by spend. Go deep enough to cover most of the spend. Show the top rows in the table, and state how many rows you did not review.

## Output

Lead with the three to five form problems that cost the most leads or the most junk, sized with opens, submits, and spend where you have them.

Then one verdict per form: what is wrong, the open-to-submit picture, and the junk pattern if the sample shows one.

Then a draft revised form: questions in order, what to drop, hidden fields to add, and the thank-you message if you are changing it. Show current versus proposed.

## Draft, don't write

This skill never calls `execute_write_tool` or `execute_write_batch`. The revised form is a draft. Tell the user they can ask Claude to apply it as a separate request.

## Common mistakes

- Declaring the form broken without an opens-versus-leads comparison.
- Adding qualifying questions that the offer does not need.
- Calling all lead-gen leads junk from a handful of bad rows.
- Ignoring hidden fields when the user has to attribute leads in a CRM.
- Rewriting the offer when the drop-off is the question count.

## Related skills

- **linkedin-account-audit** — setup, offer, and measurement around the form, not the form alone.
- **linkedin-creative-fatigue** — when the ad is tired and the form is fine.
- **linkedin-icp-click-check** — when the leads are real but the wrong people are clicking.
