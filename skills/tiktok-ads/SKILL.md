---
name: tiktok-ads
description: Works with TikTok Ads through the user's Adneuron-connected accounts — video and Smart+ campaigns, Spark ads from existing posts, ad groups, targeting, pixels, lead forms and video performance. Use when the user works with TikTok ads through Adneuron; it maps their request to Adneuron's TikTok tools and TikTok's own rules.
---

# TikTok Ads

Read the Adneuron working rules in this skill's references folder. Use this skill with the task
skills for reports, budgets, diagnosis, creation, media and changes. Each tool's own description
has the details; follow it.

## How TikTok is organized

A campaign holds the goal. Budgets, bids and targeting usually sit on the ad group, so the
campaign may have no budget of its own; with TikTok's campaign budget optimization (and always on
Smart+) the campaign holds it. An ad runs as a TikTok profile linked to the advertiser.

## Read

- Live lists: `list_tiktok_campaigns`, `list_tiktok_ad_groups`, `list_tiktok_ads`.
- One in full with results: `get_tiktok_campaign_details`, `get_tiktok_ad_group_details`.
- Video results (plays, 2- and 6-second views, full views, engagement): `get_tiktok_ad_performance`.
- Profiles and posts: `list_tiktok_identities`, `list_tiktok_identity_posts`.
- Audiences and tracking: `list_tiktok_custom_audiences`, `list_tiktok_saved_audiences`,
  `search_tiktok_targeting`, `get_tiktok_audience_insights`, `list_tiktok_pixels`.
- Leads: `list_tiktok_lead_forms`, `get_tiktok_lead_submissions`.
- Media: `list_tiktok_video_library`, `list_tiktok_image_library`.

## Create

Each create is one confirmed call that makes the campaign paused with its ad group and ad on:
- `create_tiktok_video_campaign` for Traffic, Reach, Video views and Community interaction.
- `create_tiktok_smart_plus_campaign` for Sales, Lead generation and App promotion; Smart+
  chooses placements and widens targeting itself.

A location left out targets the United States, on a create or a new ad group: say so before the yes. Write the ad's words with
`get_ad_copy_context` and show them first. `resume_tiktok_campaign` turns it on.

One level at a time: `add_tiktok_ad_group`, `add_tiktok_ad`. Supporting creates:
`create_tiktok_pixel`, `create_tiktok_test_lead`.

## Change

- `pause_tiktok_campaign`, `resume_tiktok_campaign`, `update_tiktok_campaign`,
  `update_tiktok_ad_group`, `update_tiktok_ad`, `update_tiktok_ad_group_targeting`.
- Removal is permanent: `remove_tiktok_campaign`, `remove_tiktok_ad_group`, `remove_tiktok_ad`.

## Media

A video ad is a library video or a video uploaded first (`upload_tiktok_video`), and needs a
cover image of the same shape (`upload_tiktok_images`). A Spark ad boosts an existing post and
needs no cover.

## Analysis

`detect_tiktok_creative_fatigue` and `optimize_tiktok_budget` read and suggest; they change
nothing. On the user's yes, apply each budget change with `update_tiktok_campaign` or
`update_tiktok_ad_group`.
