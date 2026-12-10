---
name: microsoft-auction-insights
description: "Shows who you compete with in Microsoft Advertising auctions and what changed. Use when the user asks 'Microsoft auction insights', 'who is beating us on Bing', 'impression share dropped in Microsoft', 'competitor overlap on Microsoft', or 'top of page rate versus competitors'. For whether to accept Microsoft's bid and budget suggestions, use microsoft-recommendations-triage."
metadata:
  version: 1.1.0
---

# Microsoft auction insights

Explain who is in the Microsoft Advertising auctions with you, and what changed versus the prior period. This is for an agency or in-house paid media manager. It is a read of the auction, not a bid change.

Jumon's platforms and tools change over time. Discover what exists live. Never assume a tool name from memory.

## Before starting

1. Call `explore_platform` with no arguments. If Microsoft Advertising is not connected, give the `connect_url` and stop.
2. Confirm the account and whether the view is account, campaign, or a set of campaigns. Default to the account and say so.
3. State the period and the comparison period. If the user did not give them, say the ranges you will use. Do not silently default. Prefer two closed periods of the same length.
4. Ask at most two questions: which campaigns matter, and whether brand and non-brand should be split. If they skip, keep them together and say you did.

## What to pull

Look for a tool whose summary covers auction insights: impression share, overlap, outranking share, and top of page rate, for you and for competitors. Load its schema with `explore_platform` and `tool_names`, then read through `execute_read_tool`.

Pull the same metrics for the comparison period, or whatever comparison the tool supports. If the tool returns one period only, say the "what changed" column is **Not checked** and, after answering, file one `report_platform_feedback` (`limitation`).

## How to judge

**If there is no delivery.** When the account or the window has no spend and no impressions, say so in one line and list what you checked. Skip verdict tables and segment rankings. Never fill a fixed-count list, such as a top three to five or a top ten, with invented items.

Read impression share together with overlap and outranking. A competitor with high overlap and high outranking share is actually beating you on the same auctions. A name with tiny overlap is not a rival just because it appears.

Top of page rate falling while impression share holds means you are still entering auctions and losing the top slot. That is a different problem from disappearing from the auction.

Period over period: call out a competitor that gained outranking share, and a drop in your impression share that is not explained by a budget or status change you already know about. If you did not pull change history, do not invent a cause.

Rule of thumb, labelled as such: three takeaways, not a row-by-row tour. A move is worth a takeaway when it is large against the prior period on a competitor with real overlap. Ignore a new domain with a handful of impressions.

Do not recommend a bid increase from overlap alone. If the user wants to act on a bid, point at `microsoft-recommendations-triage` and `budget-pacing-and-optimization`.

## Output

Lead with three takeaways: who matters, what changed, and whether you are losing the auction or only the top slot.

Then a competitor table: competitor, impression share, overlap, outranking, top of page, and the change versus the prior period.

Note metrics the tool did not return. Do not fill them with zeros.

## Draft, don't write

This skill never calls `execute_write_tool` or `execute_write_batch`. The competitor table is the deliverable. Tell the user a bid or budget change is a separate request. `budget-pacing-and-optimization` applies pause, budget, and bid changes.

## Common mistakes

- Treating every domain in the report as a real competitor.
- Reading a top-of-page drop as a loss of impression share.
- Recommending a bid increase with no cost-per-result context.
- Comparing periods of different lengths without saying so.
- Filling missing metrics with zero.

## Related skills

- **microsoft-recommendations-triage** — which of Microsoft's bid and budget ideas to accept.
- **ad-performance-review** — spend and results for the same period.
- **budget-pacing-and-optimization** — applies a bid change after this read.
