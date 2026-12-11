---
name: ad-performance-report
description: Reports ad results across Google, Meta (Facebook and Instagram), LinkedIn, Amazon, TikTok and Pinterest with Adneuron. Use for ad performance summaries, campaign results, top campaigns and platform comparisons. Keeps accounts, currencies, selected outcomes and incomplete data explicit.
---

# Ad performance report

Read the Adneuron working rules in this skill's references folder and follow them throughout.
For a platform's own reports and words, use that platform's skill too (for example `linkedin-ads`
or `amazon-ads`).

## Workflow

1. Resolve the business/account and requested period from the conversation. Use `list_accounts`
   only when selection is unknown or changed. Default to a seven-completed-day summary when no
   period is given, and disclose it. Inspect the chosen tool's schema for other supported dates.
2. Use the smallest useful report:

   | Question | Tool |
   |---|---|
   | Overall account/workspace results | `get_performance_summary` |
   | Requested campaign ranking | `list_top_performers` |
   | Platforms side by side | `compare_platforms` |
   | Campaign results for one account | `get_campaign_performance` (account and dates; optional campaign filter) |
   | Ad-set/ad-group results | `get_ad_set_performance` (account and dates; optional campaign filter) |
   | Ad results | `get_ad_performance` (account and dates; optional campaign/ad-set filters) |
   | Cheapest cost per result | the three tools above with `sort_by: cost_per_result` (on Meta, name the `result_event`) |
   | One campaign in full | the platform's details tool: `get_google_campaign_details`, `get_meta_campaign_details`, `get_linkedin_campaign_group_details`, `get_amazon_campaign_details`, `get_tiktok_campaign_details` or `get_pinterest_campaign_details` |
   | Meta ads and their creatives | `list_meta_ads` with `include_creative` |
   | Video results on TikTok, Pin clicks and saves on Pinterest | `get_tiktok_ad_performance`, `get_pinterest_ad_performance` |
   | Amazon sales, ACOS and TACOS | `get_amazon_total_sales`, `get_amazon_tacos` and the other Amazon reports in `amazon-ads` |

   Resolve targets using the lists/reports and the ID type each tool accepts. Do not assume a
   native campaign ID works everywhere or force sync when the selected tool supports live reads.
   The three entity-performance tools above return bounded lists: default 50, maximum 200
   entities, with no continuation cursor. Without a campaign filter they are not exact
   single-entity lookups. Match a
   requested target only if its verified identifier is in the returned list. If absent, explain
   it may be outside the bound; absence proves neither zero activity nor a missing/deleted entity.
   Use another exposed read with appropriate supported targeting when available, or disclose
   that this tool cannot establish the selected entity's results. Never invent ID/offset filters.
3. Read source, actual dates, currency, coverage and `refresh`/pending states before interpreting
   figures where those fields are actually present. Do not assume every report supplies a
   coverage verdict; state when it is unknown. Explain when results are stored while a refresh
   is still running. Follow continuation
   only when needed to answer the question completely; never call a prefix the best/worst list.
4. For `list_top_performers`, report the actual returned sort and scope. It is workspace-wide;
   do not silently present it as a selected account's complete ranking. A fallback sort by clicks
   is a different descriptive view, not proof of the best business outcome. Its current stored
   query can replace missing campaign observations with zeros, and the response supplies no
   per-campaign observation coverage. Treat zero-valued metrics as ambiguous unless independent
   evidence verifies the same campaign/window coverage. Label them as zero returned, observation
   coverage unknown; do not call them observed inactivity, zero results, poor performance or
   waste. In tables/charts use an ambiguous/coverage-unknown marker instead of a measured-zero
   bar; preserve a source zero only when clearly labelled as unverified. Aggregate reconciliation or a recent account sync does not resolve this ambiguity.
   Prefer a supported reporting path with adequate source/observation state when available;
   another unverified list or an absent row is not that proof.
5. Show a short headline and a readable table or chart using compatible returned values. Keep
   accounts/currencies separate and show spend and result volume beside efficiency. Name exact
   event definitions; Meta outcome/ROAS fields can remain unavailable even when delivery exists.
6. For an unresolved goal, show usable delivery/named events and ask only the missing question.
   Do not manufacture CPA/ROAS or imply incidental results established a campaign's intent.
7. Close with actual scope/freshness limits and one relevant follow-up. Offer pixel, learning or
   creative diagnostics only when they address the question; use `performance-diagnosis` for
   changes and `budget-review` for budget questions. Recommendations do not authorize changes.

## Limits

- No generic conversions total from overlapping event types or pooled cross-currency headline.
- No causal winner, wasted-spend or budget-allocation claim from descriptive average results.
- Preserve raw mode, missing values, fractional counts and provisional periods.
- Do not promise a report export, benchmark or unavailable diagnostic. Explain a returned limit
  and offer a supported view rather than claiming an absent tool exists.
