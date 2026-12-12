---
name: campaign-creation
description: Helps the user plan and create a new ad campaign on Google, Meta (Facebook and Instagram), LinkedIn, Amazon, TikTok and Pinterest with Adneuron. Drafts the campaign, shows every setting, gets the user's explicit yes, and creates it paused. Turning it on is a separate, confirmed step.
---

# Create a campaign with the user

Read the Adneuron working rules in this skill's references folder. Use the server's current tools; this skill never enables a campaign type the server doesn't offer.

## Choose what to build

1. Resolve the account and its currency with `list_accounts`. Use the conversation and, when
   useful, `get_brand_profile`. If the goal is missing, ask what people should do after seeing
   the ad; don't default everyone to purchases.
2. On Google or Meta, call `select_google_campaign_type` or `select_meta_campaign_type`: they
   list the campaign types Adneuron can create now, what each needs and which tools to call. On
   LinkedIn, Amazon, TikTok or Pinterest, the platform's skill lists its create tools; check the
   chosen tool's inputs for what it needs. Recommend one that fits and say why. If the
   type the user wants isn't offered, say so; don't switch silently.

## Draft

1. Draft the campaign from the user's brief: name, budget and currency, schedule, locations and
   audience, keywords or targeting, ads and copy, landing page. `get_ad_copy_context` helps
   write the ad's words.
   Label what you suggested and why.
2. Look up IDs with the server's tools: the platform's targeting search, Pages or profiles the
   ad runs as, pixels or conversion tags, audiences, products, and images or videos already in
   the account. Never
   invent an ID or hash.
3. For new images or videos, use the `campaign-media` skill first.
4. Say any default the user hasn't seen. On Google, Meta, LinkedIn, TikTok and Pinterest a
   location left out defaults to the United States, also when adding an ad group, ad set or
   LinkedIn campaign: say so before asking for the yes. Ask any
   question or notice the create tool's inputs ask for (for example Pinterest's AI
   disclosure or LinkedIn's EU political-ads notice) before the yes too.

## Confirm and create

1. Show the complete campaign: account, campaign type, budget and currency, schedule, locations
   and audience, ad groups/ad sets, keywords, every ad's copy and media, and that it will be
   created paused. A daily budget is an average, and some days spend more; a lifetime budget is
   a total.
2. Get the user's explicit yes for exactly what you showed. Then call the matching create tool
   once with exactly those values.
3. If anything changes after the yes, show the new version and ask again.
4. If the reply says the same campaign was just created, show it and ask whether they want
   another; don't resend on your own.

## After creating

- Report what the reply says was created, with its IDs and status. Created paused is not
  approved by the platform or serving.
- If the result is partial or uncertain, say what's known and read the object back with the platform's list or details tool before anything else; don't resend;
  don't create it again to "retry".
- Turning the campaign on is a separate change: offer it, and if the user wants it, follow the
  `campaign-management` skill (show it, get a yes, then resume).
