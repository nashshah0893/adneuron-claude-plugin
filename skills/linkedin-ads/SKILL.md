---
name: linkedin-ads
description: Works with LinkedIn Ads through the user's Adneuron-connected accounts — campaign groups, campaigns and ads, image, video, carousel, text, document, event, conversation and lead generation formats, audiences, conversions and lead forms. Use when the user works with LinkedIn ads through Adneuron; it maps their request to Adneuron's LinkedIn tools and LinkedIn's own rules.
---

# LinkedIn Ads

Read the Adneuron working rules in this skill's references folder. Use this skill with the task
skills for reports, budgets, diagnosis, creation, media and changes. Each tool's own description
has the details; follow it. Use LinkedIn's own words when you talk about it.

## How LinkedIn is organized

A campaign group holds campaigns; Adneuron's reports call the group a campaign. A LinkedIn
campaign holds the budget, bid and targeting, like an ad set elsewhere. Ads sit in a campaign and
run as a Company Page (`list_linkedin_pages`).

## Read

- Live lists: `list_linkedin_campaign_groups`, `list_linkedin_campaigns`, `list_linkedin_ads`.
- One in full with LinkedIn's own results: `get_linkedin_campaign_group_details`,
  `get_linkedin_campaign_details`.
- Audiences and reach: `list_linkedin_audiences`, `search_linkedin_targeting`,
  `get_linkedin_audience_estimate`, `get_linkedin_audience_insights`.
- Conversions and leads: `list_linkedin_conversions`, `list_linkedin_lead_forms`,
  `get_linkedin_leads`.
- Media: `list_linkedin_image_library`, `list_linkedin_video_library`, `get_linkedin_video_status`.

## Create

These make a group, a paused campaign and its ad in one confirmed call:
`create_linkedin_image_campaign`, `create_linkedin_video_campaign`,
`create_linkedin_carousel_campaign`, `create_linkedin_text_campaign`,
`create_linkedin_document_campaign`, `create_linkedin_event_campaign`,
`create_linkedin_conversation_campaign`, `create_linkedin_thought_leader_campaign`, and for lead
generation `create_linkedin_lead_gen_campaign`, `create_linkedin_lead_gen_video_campaign` and
`create_linkedin_lead_gen_carousel_campaign`. `resume_linkedin_campaign` turns a campaign on.
A location left out defaults to the United States and the language to English, on a create or a
new campaign: say so before the yes. Show any notice the create tool's description requires, such as the EU political-ads one.

One level at a time: `create_linkedin_campaign_group`, `add_linkedin_campaign`,
`add_linkedin_ad`; `duplicate_linkedin_campaign` makes a paused copy. Supporting creates:
`create_linkedin_conversion`, `create_linkedin_lead_form`, `create_linkedin_retargeting_audience`.

## Change

- One object: `pause_linkedin_campaign`, `resume_linkedin_campaign`, `update_linkedin_campaign`,
  `update_linkedin_campaign_group`, `update_linkedin_ad`, `update_linkedin_campaign_targeting`,
  `update_linkedin_conversion`, `update_linkedin_lead_form`. A single change's reply has a
  change card: show its lines (old to new).
- Up to 20 under one card and one yes: `update_linkedin_campaigns`, `update_linkedin_ads`,
  `create_linkedin_campaign_groups`, `remove_linkedin_campaigns`. The first call shows the card
  and returns a code for it; after the user's yes, the second call sends only that code, within
  15 minutes. An item that changed since the card isn't sent: say so.
- Offer pausing or archiving beside removal; both can be undone. Archive with
  `update_linkedin_campaign` (status ARCHIVED). Removal is permanent: `remove_linkedin_campaign`, `remove_linkedin_campaign_group`,
  `remove_linkedin_ad`.

## Media and audiences

Creates take an image or video link uploaded in the same call. `upload_linkedin_images`,
`upload_linkedin_video` and `upload_linkedin_document` add media first. `upload_linkedin_audience_list`
and `upload_linkedin_crm_stages` send the user's own lists only when they ask.

## Analysis

`find_linkedin_waste`, `optimize_linkedin_budget` and `forecast_linkedin_campaign` read and
suggest; they change nothing.

## LinkedIn's rules to keep in mind

- Some LinkedIn features need LinkedIn's approval of Adneuron's access. The tool tries, and a
  refusal says what to do meanwhile: pass that on.
- A campaign bidding for conversions needs to know which conversion first.
