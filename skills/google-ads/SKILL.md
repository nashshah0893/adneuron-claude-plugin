---
name: google-ads
description: Works with Google Ads through the user's Adneuron-connected accounts — Search, Display, Demand Gen, Performance Max and Shopping campaigns, keywords, negative keywords, assets, conversions and shared budgets. Use when the user works with Google Ads, Performance Max or Google Shopping through Adneuron; it maps their request to Adneuron's Google tools and Google's own rules.
---

# Google Ads

Read the Adneuron working rules in this skill's references folder. Use this skill with the task
skills: `ad-performance-report`, `budget-review`, `performance-diagnosis`, `keyword-planning`,
`campaign-creation`, `campaign-media` and `campaign-management`. Each tool's own description
has the details; follow it.

## How Google is organized

A campaign holds its budget (its own, or a shared budget used by several campaigns), bidding,
locations and schedule. Ad groups hold keywords and ads. Performance Max uses asset groups
instead of ad groups; Shopping uses product groups with a bid for each group of products.

## Read

- Live lists: `list_google_campaigns`, `list_google_ad_groups`, `list_google_ads`,
  `list_google_pmax_asset_groups`, `list_google_shared_budgets`,
  `list_google_shared_bid_strategies`, `list_google_conversion_actions`.
- One campaign in full: `get_google_campaign_details`; its targeting:
  `get_google_campaign_targeting` and `get_google_ad_group_targeting`.
- Targeting: `search_google_targeting` finds the IDs targeting needs.
- Keywords and search: `get_google_keywords`, `get_google_keyword_performance`,
  `analyze_google_search_terms`, `analyze_google_pmax_search_terms`,
  `get_google_negative_keyword_lists`, `get_google_pmax_search_themes`.
- Assets and review: `get_google_ad_assets`, `get_google_ad_policy_violations`,
  `get_google_change_history`, `get_google_recommendations`.
- Shopping and Performance Max: `get_google_shopping_product_groups`,
  `get_google_shopping_product_performance`, `get_google_pmax_asset_group`,
  `list_google_merchant_center_links`, `get_google_conversion_action_performance`.

## Create

Start with `select_google_campaign_type`: it lists the types Adneuron creates and each one's
create tool. Each create is one confirmed call that makes the campaign paused with its ad groups
(or asset groups) and ads on: `create_google_search_campaign`, `create_google_display_campaign`,
`create_google_demand_gen_campaign`, `create_google_pmax_campaign` (standard, or retail from a
Merchant Center feed) and `create_google_shopping_campaign`. `resume_google_campaign` turns it on.
A location left out defaults to the United States, on a create or a new ad group: say so before
the yes.

Add one level at a time with `add_google_ad_group`, `add_google_ad`,
`add_google_pmax_asset_group` and `add_google_shopping_ad_group`.

## Change

- On and off: `pause_google_campaign`, `resume_google_campaign`.
- Settings: `update_google_campaign`, `update_google_campaign_dates`, `update_google_ad_group`,
  `update_google_ad`, `update_google_shared_budget`, `update_google_shared_bid_strategy`.
- Targeting and keywords: `update_google_campaign_targeting`, `update_google_ad_group_targeting`,
  `update_google_ad_group_search_keywords`, `update_google_ad_group_display_keywords`,
  `update_google_negative_keywords`, `update_google_negative_keyword_list`,
  `update_google_campaign_negative_lists`.
- Schedule, devices and frequency: `set_google_campaign_ad_schedule`,
  `set_google_device_bid_adjustments`, `set_google_campaign_frequency_caps`.
- Assets (images, logo, sitelinks, callouts, call button, business name):
  `update_google_ad_assets`. Performance Max: `update_google_pmax_asset_group`,
  `update_google_pmax_asset_group_assets`, `update_google_pmax_asset_group_products`,
  `update_google_pmax_audience_signals`, `update_google_pmax_search_themes`,
  `update_google_pmax_brand`. Shopping: `update_google_shopping_product_groups`.
- Conversions: `create_google_conversion_action`, `update_google_conversion_action`,
  `update_google_campaign_conversion_goals`. `remove_google_conversion_action` archives one;
  `update_google_conversion_action` (status ENABLED) turns it back on.
- Removal is permanent: `remove_google_campaign`, `remove_google_ad_group`, `remove_google_ad`,
  `remove_google_pmax_asset_group`, `remove_google_custom_conversion_goal`.

## Media

Offer images already in the account first (`list_google_image_library`). `upload_google_images`
adds new ones. A Google video is a YouTube link or a video already in the account.

## Google's rules to keep in mind

- A shared budget is counted once, never once per campaign, and its period is not always daily.
- `update_google_recommendation` applies or dismisses Google's own recommendation only when the
  user asks for that exact recommendation.
