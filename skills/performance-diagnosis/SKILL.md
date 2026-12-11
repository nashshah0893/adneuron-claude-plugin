---
name: performance-diagnosis
description: Investigates changes in ad performance on Google, Meta (Facebook and Instagram), LinkedIn, Amazon, TikTok and Pinterest with Adneuron, including spend, clicks, selected outcomes, pixel activity, ad-set learning and creative evidence. Use for why-results-changed or troubleshooting questions.
---

# Performance diagnosis

Read the Adneuron working rules in this skill's references folder first. Separate observations, missing evidence and hypotheses.

## Start with the change

1. Resolve the selected account, intended result and requested dates. Choose a tool that supports
   that scope; disclose limitations instead of translating yesterday into a week automatically.
2. `explain_change` compares a metric (such as spend, clicks, CTR, CPC, CPM, conversions,
   conversion rate or ROAS; reach, frequency and lead metrics for some platforms) against the
   previous period of the same length or a period the user names. Read its schema for the
   current list, and use only an applicable returned metric.
   For CPA/CPC, obtain compatible spend and the exact result/click counts; a missing outcome or
   zero denominator keeps the ratio unavailable. Do not compare different populations/windows.
3. Read the tool's source/freshness/coverage and compare the actual returned windows. A recent
   sync timestamp alone is not proof of complete or comparable measurement. When relevant,
   `get_platform_connection_health` checks stored connection/sync status; it does not establish
   that events fire or explain why performance changed.

## Choose one relevant next check

| Question | Tool and boundary |
|---|---|
| Website events missing or pixel selection | `list_meta_pixels`, then `get_meta_pixel_stats` for the selected account/pixel |
| Is the selected ad set learning? | Resolve it with `list_meta_ad_sets`, then `get_meta_ad_set_learning_status` with that Meta ad set ID |
| What creative/configuration is in an ad? | `list_meta_ads` with `include_creative` for the selected campaign or ad |
| Why does a Google campaign get few impressions? | `get_google_campaign_details`: read its serving status, bidding and account billing first |
| What does Meta ad performance show? | `analyze_meta_ad_performance`: inspect actual `status`, `complete`, `page_complete`, `next_cursor` and `source_errors`; no separate readiness/coverage verdict is returned |
| Is fatigue evidence available? | `detect_meta_creative_fatigue`; missing/unsupported diagnostics remain unavailable |
| Google query, targeting or review issue | `analyze_google_search_terms`, `get_google_campaign_targeting` or `get_google_ad_policy_violations`, as relevant |
| Who LinkedIn reached and who acted | `get_linkedin_audience_insights` |
| Tired ads on TikTok or Pinterest | `detect_tiktok_creative_fatigue`, `detect_pinterest_creative_fatigue` |
| Pinterest website events | `get_pinterest_conversion_tag_stats` |
| Amazon searches, placements or a budget running out | `get_amazon_search_terms`, `get_amazon_placement_performance`, `get_amazon_budget_usage` |

Do not run this table as a checklist or inspect every ad set automatically. Listed tools or
formats may be gated; follow unavailable, reconnect, partial and pending responses honestly.
For Meta ad analysis, `complete` and `page_complete` concern source-page collection and reported
errors; they do not certify historical observation coverage or verified business measurement.
A ranking applies only to the returned page (`ranking_scope`), not the entire account. Follow
`next_cursor` using the supported cursor argument and unchanged selection when more pages are
needed. Preserve source errors and missing comparison/video fields; do not turn them into zero.
Do not wait for or invent a readiness verdict that this response does not contain.

## Explain clearly

- Show actual current/prior values and supported changes with spend/result volume and dates.
- Pixel stats cover 1–7 rolling UTC days including today, separate from ad-attributed campaign
  results. Present their returned event view/visual data; no invented bucket totals, prior-period
  comparison, low/normal/as-expected assessment or learning conclusion from website counts.
- Learning is Meta's status for one selected ad set. Unknown means unknown, not completed or
  healthy. Learning and pixel activity do not establish a universal event threshold or a cause.
- Native fatigue evidence needs its exact source, scope, metric and period. Frequency alone
  proves neither saturation nor fatigue; do not fabricate scores, recommendations or diagnostic
  fields. If the tool is unavailable, retain usable performance without a fatigue verdict.
- Label explanations as observed or still to verify. Suggest one useful next action based on
  the evidence; any campaign/budget change follows the separate approval rules.
