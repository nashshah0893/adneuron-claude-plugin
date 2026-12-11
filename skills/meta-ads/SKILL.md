---
name: meta-ads
description: Works with Meta Ads (Facebook and Instagram) through the user's Adneuron-connected accounts — image, video, carousel, boosted post and catalog campaigns, ad sets, ads, audiences, pixels, lead forms and creative analysis. Use when the user works with Meta, Facebook or Instagram ads through Adneuron; it maps their request to Adneuron's Meta tools and Meta's own rules.
---

# Meta Ads (Facebook and Instagram)

Read the Adneuron working rules in this skill's references folder. Use this skill with the task
skills for reports, budgets, diagnosis, creation, media and changes. Each tool's own description
has the details; follow it.

## How Meta is organized

A campaign holds the goal and may hold the budget (campaign budget). An ad set holds the budget
when the campaign doesn't, plus the audience, placements and schedule. An ad holds the creative.
Never add a campaign budget to the budgets of its own ad sets.

## Read

- Live lists: `list_meta_campaigns`, `list_meta_ad_sets`, `list_meta_ads` (with
  `include_creative` for the creative).
- One campaign in full: `get_meta_campaign_details`; an ad set's audience:
  `get_meta_ad_set_targeting`; learning: `get_meta_ad_set_learning_status` for one selected ad set.
- Targeting: `search_meta_targeting` and `browse_meta_targeting` find the IDs targeting
  needs.
- Pages and identities: `list_meta_pages`, `list_meta_instagram_accounts`,
  `get_meta_advertiser_identities`. Tracking: `list_meta_pixels`, `get_meta_pixel_stats`.
- Audiences and leads: `list_meta_custom_audiences`, `get_meta_audience_insights`,
  `list_meta_lead_forms`, `get_meta_lead_submissions`.
- Catalogs and apps: `list_meta_catalogs`, `list_meta_product_sets`, `list_meta_products`,
  `check_meta_catalog_readiness`, `get_meta_catalog_performance`, `get_meta_catalog_funnel`,
  `get_meta_product_performance`, `list_meta_promotable_apps`, `get_meta_app_performance`.
- Recent creates: `get_meta_campaign_launch_status`.

## Create

Start with `select_meta_campaign_type`. Each create is one confirmed call that makes the campaign
paused with its ad set and ad on: `create_meta_image_campaign`, `create_meta_video_campaign`,
`create_meta_carousel_campaign`, `create_meta_catalog_campaign`, and `create_meta_post_campaign`
to boost a post from `list_meta_posts`. `resume_meta_campaign` turns it on. A location left out
defaults to the United States, on a create or a new ad set: say so before the yes. Ads shown in
the EU need a beneficiary Meta asks for: ask the user. If a create lists missing or invalid
fields, it created nothing: ask the user, then call again with everything.

Add one level at a time with `add_meta_ad_set` and `add_meta_ad`; `duplicate_meta_campaign` makes
a copy. Supporting creates: `create_meta_lead_form`, `create_meta_pixel`, `create_meta_product_set`.

If the ad could be about housing, employment, financial products and services, or social issues,
elections or politics (Meta's special ad categories), ask the user; never guess.

## Change

- On and off: `pause_meta_campaign`, `resume_meta_campaign`; an ad's status with `update_meta_ad`.
- Settings: `update_meta_campaign`, `update_meta_ad_set`, `update_meta_ad`,
  `update_meta_ad_set_targeting`, `update_meta_product_set`.
- Removal archives by default: `remove_meta_campaign`, `remove_meta_ad_set`, `remove_meta_ad`.
  An archived object can't be turned back on, but keeps its results in reports. Delete
  permanently only when the user says so; for a plain "delete", ask which they mean.

## Media

Offer images and videos already in the account first (`discover_meta_assets`).
`upload_meta_images` adds images; check its preview mode first when the format is unsure. A video
is one already in the account or a public link Meta fetches during the create; `get_meta_video_status`
says when it's ready.

## Analysis

`analyze_meta_ad_performance`, `detect_meta_creative_fatigue`, `find_meta_waste`,
`find_meta_catalog_waste` and `optimize_meta_budget` read and suggest; they change nothing. Meta
results (conversions, leads, ROAS) can be unavailable: say so, never treat them as zero.
