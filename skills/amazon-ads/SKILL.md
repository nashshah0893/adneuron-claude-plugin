---
name: amazon-ads
description: Works with Amazon Ads through the user's Adneuron-connected accounts — Sponsored Products, Sponsored Brands and Sponsored Display campaigns, keywords and product targets, portfolios, budget rules, search terms, ACOS and TACOS reports. Use when the user works with Amazon ads or advertising products on Amazon through Adneuron; it maps their request to Adneuron's Amazon tools and Amazon's own rules.
---

# Amazon Ads

Read the Adneuron working rules in this skill's references folder. Use this skill with the task
skills for reports, budgets, diagnosis, creation, media and changes. Each tool's own description
has the details; follow it.

## How Amazon is organized

A campaign is Sponsored Products, Sponsored Brands or Sponsored Display, holds the budget and can
sit in a portfolio. Ad groups hold the product ads and the targets (keywords, products,
categories or audiences). Sellers name products by SKU; vendors and authors by ASIN.

## Read

- Live lists: `list_amazon_campaigns`, `list_amazon_ad_groups`, `list_amazon_ads`,
  `list_amazon_targets`, `list_amazon_portfolios`, `list_amazon_budget_rules`,
  `list_amazon_brands`, `list_amazon_assets`.
- One in full with stored results: `get_amazon_campaign_details`, `get_amazon_ad_group_details`.
- Reports from synced data: `get_amazon_search_terms`, `get_amazon_target_performance`,
  `get_amazon_placement_performance`, `get_amazon_advertised_products`,
  `get_amazon_purchased_products`, `get_amazon_total_sales`, `get_amazon_tacos`,
  `get_amazon_search_query_performance`, `get_amazon_brand_search_terms`,
  `get_amazon_brand_metrics`, `get_amazon_store_insights`.
- Today's budget use, live: `get_amazon_budget_usage`.
- Amazon's own suggestions: `get_amazon_bid_recommendations`,
  `get_amazon_budget_recommendations`, `get_amazon_keyword_recommendations`,
  `get_amazon_target_recommendations`, `get_amazon_headline_recommendations`,
  `search_amazon_targeting`.
- Why an ad was rejected: `list_amazon_ads` with its review details.

## Create

Check products first with `check_amazon_product_eligibility`. Each create is one confirmed call
that makes the campaign paused with its ad group, ads and targets on:
`create_amazon_sp_campaign`, `create_amazon_sb_campaign`, `create_amazon_sd_campaign`. Their
check-only mode shows the plan (and for Brands and Display, Amazon's own review) without creating
anything. `resume_amazon_campaign` turns it on. Ask whether targeting is automatic or manual, and
ask each keyword's match type; never assume.

One level at a time: `add_amazon_ad_group`, `add_amazon_ad`. Also `create_amazon_portfolio` and
`create_amazon_budget_rule`.

## Change

- `pause_amazon_campaign`, `resume_amazon_campaign`, `update_amazon_campaign`,
  `update_amazon_ad_group`, `update_amazon_ad`, `update_amazon_portfolio`,
  `update_amazon_budget_rule`.
- Keywords and targets: `update_amazon_ad_group_targeting`, `update_amazon_campaign_targeting`.
  A new target starts on unless paused, so it can spend at once if its ad group and campaign are on.
- Removal archives, and Amazon cannot undo it: `remove_amazon_campaign`, `remove_amazon_ad_group`,
  `remove_amazon_ad`.

## Media

`upload_amazon_images` and `upload_amazon_video` add images and videos to the Amazon library.
Each upload declares whether it shows an AI-generated person or voice: ask the user, never assume.

## Amazon's rules to keep in mind

- Amazon tools work once Amazon has approved Adneuron's access for the account; if a tool says
  access is pending, tell the user.
- ACOS and TACOS come from Amazon's attributed sales; the right budget depends on the business's
  margins, so Adneuron gives facts, not a budget.
