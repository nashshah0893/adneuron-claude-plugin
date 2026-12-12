---
name: waste-audit
description: Finds ad money that isn't working with Adneuron: the waste checks for Meta (Facebook and Instagram), LinkedIn and Pinterest, the stored waste findings, and pointers for Google, Amazon and TikTok, plus connection health. Use for suspected wasted spend, an account audit or connection health. Suggests fixes; makes no change without the user's yes.
---

# Waste and data-health review

Read the Adneuron working rules in this skill's references folder first.

## Choose the check

| Question | Tool |
|---|---|
| Waste on Facebook or Instagram | `find_meta_waste`; product-level questions: `find_meta_catalog_waste` |
| Waste on LinkedIn | `find_linkedin_waste` |
| Waste on Pinterest | `find_pinterest_waste` |
| The workspace's stored findings | `scan_for_waste` |
| Google: searches that spend without results | `analyze_google_search_terms`, `analyze_google_pmax_search_terms` |
| Amazon: search terms and targets that cost without sales | `get_amazon_search_terms`, `get_amazon_target_performance` |
| TikTok: tired ads and budget split | `detect_tiktok_creative_fatigue`, `optimize_tiktok_budget` |
| Is the data fresh and the connection working? | `get_platform_connection_health` |

The Meta, LinkedIn and Pinterest checks read the account's own results. With no account given they return one
line per account of that platform: let the user pick one. Show their display as it is, then
the fix choices, and wait for the user to ask for one. Pass the user's target cost per result or ROAS only when
they gave one; never assume a target.

## Stored findings (`scan_for_waste`)

- Findings come from the last waste scan, which runs when the user presses Scan now on
  Adneuron's Opportunities page after a sync. If none appear, ask the user to run that scan. A
  sample workspace has no live scan.
- An empty list is not proof that no waste exists. A finding without a money figure is not
  estimated: say so, never that nothing was wasted.
- Findings are grouped by currency, each currency highest first; never rank or add amounts
  across currencies. At most 100 are listed: when the reply says the list is cut short, say so.
- A finding's account, campaign or period is only what the finding itself shows; don't attach it
  to the selected account because a name sounds relevant.

## Present

1. Lead with the money at stake and what it is based on: account, currency, dates and the
   check that found it.
2. Show a compact table of findings with their severity and the suggested fix, keeping unknowns
   visible.
3. A finding is a suggestion, not a measured cause. Never apply a fix on your own. If the user
   wants one, follow `campaign-management`: show the exact change, get their yes, make one call.
