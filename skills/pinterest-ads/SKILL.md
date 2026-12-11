---
name: pinterest-ads
description: Works with Pinterest Ads through the user's Adneuron-connected accounts — image, video, carousel, catalog and existing-Pin campaigns, ad groups, keywords, targeting, audiences, conversion tags, lead forms and promotions. Use when the user works with Pinterest ads or promoted Pins through Adneuron; it maps their request to Adneuron's Pinterest tools and Pinterest's own rules.
---

# Pinterest Ads

Read the Adneuron working rules in this skill's references folder. Use this skill with the task
skills for reports, budgets, diagnosis, creation, media and changes. Each tool's own description
has the details; follow it.

## How Pinterest is organized

A campaign holds the objective and spend cap, and holds the budget when it uses campaign budget
optimization. Otherwise an ad group holds the budget; it always holds the bid, schedule,
placements, keywords and targeting. An ad promotes a Pin.

## Read

- Live lists: `list_pinterest_campaigns`, `list_pinterest_ad_groups`, `list_pinterest_ads`,
  `list_pinterest_pins`, `list_pinterest_boards`, `list_pinterest_keywords`.
- One in full with results: `get_pinterest_campaign_details`, `get_pinterest_ad_group_details`.
- Results: `get_pinterest_ad_performance` keeps Pin clicks and outbound clicks apart and reports
  saves; also `get_pinterest_keyword_performance` and `get_pinterest_product_performance`.
- Planning: `research_pinterest_keywords`, `search_pinterest_targeting`, `get_pinterest_trends`,
  `get_pinterest_audience_estimate`, `get_pinterest_audience_insights`, `get_pinterest_bid_floors`,
  `forecast_pinterest_campaign`, `get_pinterest_ad_preview`.
- Tracking, audiences and leads: `list_pinterest_conversion_tags`,
  `get_pinterest_conversion_tag_stats`, `list_pinterest_audiences`, `list_pinterest_lead_forms`,
  `get_pinterest_lead_submissions`.
- Catalogs and promotions: `list_pinterest_catalogs`, `list_pinterest_products`,
  `list_pinterest_product_groups`, `list_pinterest_promotions`.
- Media: `list_pinterest_image_library`, `list_pinterest_video_library`.

## Create

Each create is one confirmed call that makes the campaign paused with its ad group and ad on:
`create_pinterest_image_campaign`, `create_pinterest_video_campaign`,
`create_pinterest_carousel_campaign`, `create_pinterest_catalog_campaign`, and
`create_pinterest_pin_campaign` to promote a Pin the account already has. A new ad's Pin is
ad-only unless a board is given. A location left out defaults to the United States, on a create or a new ad group: say so before
the yes. When a create or `add_pinterest_ad` makes a new Pin, ask the AI disclosure question it
requires; never assume the answer. `resume_pinterest_campaign` turns it on.

One level at a time: `add_pinterest_ad_group`, `add_pinterest_ad`;
`duplicate_pinterest_campaign` makes a copy. Supporting creates: `create_pinterest_audience`,
`create_pinterest_conversion_tag`, `create_pinterest_lead_form`, `create_pinterest_test_lead`,
`create_pinterest_catalog_product_group`, `create_pinterest_promotion`.

## Change

- One object: `pause_pinterest_campaign`, `resume_pinterest_campaign`,
  `update_pinterest_campaign`, `update_pinterest_ad_group`, `update_pinterest_ad`,
  `update_pinterest_ad_group_targeting`, `update_pinterest_ad_group_keywords`,
  `update_pinterest_negative_keywords`, `update_pinterest_ad_group_product_groups`,
  `update_pinterest_catalog_product_group`, `update_pinterest_lead_form`,
  `update_pinterest_promotion`.
- Up to 20 under one card and one yes: `update_pinterest_ad_groups`, `update_pinterest_ads`. The
  first call shows the card and returns a code for it; after the user's yes, the second call
  sends only that code, within 15 minutes; an item that changed since the card isn't sent. The
  reply lists each item as done, already done, failed or not sent: say which.
- Removal archives, and Pinterest cannot undo it: `remove_pinterest_campaign`,
  `remove_pinterest_ad_group`, `remove_pinterest_ad`. `remove_pinterest_promotion` deletes a
  promotion permanently.

## Media and lists

`upload_pinterest_images` and `upload_pinterest_video` add media; `upload_pinterest_customer_list`
sends the user's own list only when they ask.

## Analysis

`find_pinterest_waste`, `detect_pinterest_creative_fatigue` and `optimize_pinterest_budget` read
and suggest; they change nothing. Never apply a fix without the user's yes.
