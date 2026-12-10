---
name: new-client-audit
description: "Runs a first-week audit across a new client's connected ad accounts and merges it into one plan. Use when the user asks 'audit this new client', 'first week on the account', 'what is wrong with this new account', 'onboarding audit', or 'where do we start with this client'. For a single LinkedIn account, use linkedin-account-audit."
metadata:
  version: 1.2.0
---

# New client audit

Produce one onboarding plan for a new client's accounts: the fixes that matter, then the detail by platform. When every account has no spend, the plan is a setup checklist, not a ranked top 10. This is for an agency or in-house paid media manager in the first week. It uses the other skills in this pack. It does not replace them.

Jumon's platforms and tools change over time. Discover what exists live. Never assume a tool name from memory.

## Before starting

1. Call `explore_platform` with no arguments. If nothing is connected, give the `connect_url` and stop. List any platform you expected but do not have, with its `connect_url`, and audit what is connected.
2. Confirm which accounts are the new client's. Do not mix in other clients the user can see.
3. State the window for any performance evidence, usually a closed recent month. If they did not name one, say the range you will use. Do not silently default.
4. Ask at most two questions: what the client sells, and what a good month looks like (leads, revenue, a cost target). If they skip, infer from the live campaigns and label it as inferred.

## What to pull

Discover tools per connected platform, then follow the matching skill's checks rather than inventing a second checklist:

- LinkedIn setup: `linkedin-account-audit`
- Google conversion setup: `google-conversion-setup-check`
- Google bid targets: `google-bid-target-audit`
- Meta delivery, opportunity, and measurement health: `meta-account-health`
- Microsoft recommendations that would raise spend: `microsoft-recommendations-triage`, only to note what the platform is pushing
- Reddit performance and bids: `reddit-performance-check`
- GA4 measurement: `ga4-conversion-reconciliation`, and `ga4-landing-page-check` when landing pages matter
- A cross-account exception pass: `morning-account-check`, for anything already broken

Load schemas with `explore_platform` and `tool_names`, then read through `execute_read_tool`. If a platform has no matching skill, pull campaign status, spend, and the main result, and mark the deeper checks **Not checked**. File one `report_platform_feedback` (`limitation`) after answering if a field you needed was missing.

## How to judge

**If there is no delivery.** When the account or the window has no spend and no impressions, say so in one line and list what you checked. Skip verdict tables and segment rankings. Never fill a fixed-count list, such as a top three to five or a top ten, with invented items.

Run the judgment in those skills. Do not soften a high-severity setup finding because the account is new.

Merge. The same issue on two platforms (no real conversion, bids that cannot deliver, disapproved ads) is one fix with two homes, not two essays.

Rank by impact and effort. Impact is money exposed or a broken measurement path. Effort is whether the fix is a setting, a rebuild, or something only the client can do (site, CRM, offer).

Rule of thumb: measurement and anything actively spending on the wrong setup outrank creative polish. Label that as a rule of thumb.

Do not sum mixed currencies. Do not hide timezone differences if you compare platforms.

## Output

When every account has no spend, do not write a ranked top 10. The output is a setup checklist covering tracking, conversions, and structure. Say there was no delivery in one line, and list what you checked.

When there is delivery, lead with the top fixes in a few sentences, and the spend sitting on the worst ones. Then **top 10 fixes**, ranked: fix, platform and account, impact, effort, and whether it is a draft change or a client task.

Then a short appendix per platform: what you checked and what you did not. When there is delivery, also list findings that did not make the top 10. When there is no spend, the appendix is that checklist and those gaps, with no ranked list.

## Draft, don't write

This skill never calls `execute_write_tool` or `execute_write_batch`. Fixes that are setting changes are drafts (entity, current value, proposed value). Tell the user they can ask Claude to apply them as a separate request. `budget-pacing-and-optimization` applies pause, budget, and bid changes.

## Common mistakes

- Pasting five full skill write-ups and calling it a plan.
- Auditing every account the user can access, not the new client.
- Ranking a nice-to-have creative note above a broken conversion.
- Marking a check passed because the client is new and "we will get to it."
- Quoting one blended CPA across currencies.

## Related skills

- **linkedin-account-audit** — the LinkedIn setup audit when the client is LinkedIn only.
- **google-conversion-setup-check** — primary conversions before any bid target.
- **meta-account-health** — Meta delivery and measurement.
- **reddit-performance-check** — Reddit performance and bids.
- **ga4-conversion-reconciliation** — GA4 measurement against the ad platforms.
- **ga4-landing-page-check** — landing pages when those matter.
- **ad-performance-review** — a results review after the setup fixes, not instead of them.
