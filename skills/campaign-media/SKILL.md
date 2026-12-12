---
name: campaign-media
description: Helps the user choose, check and upload images and videos for ads on Google, Meta (Facebook and Instagram), LinkedIn, Amazon, TikTok and Pinterest with Adneuron, and use them in ads. Shows exactly what will be uploaded and gets the user's explicit yes first. Uploading alone creates no ad.
---

# Campaign images and videos

Read the Adneuron working rules in this skill's references folder. Choosing, uploading, using media in an ad and turning an
ad on are separate steps. Say which one is about to happen before it happens.

## Choose media

1. Resolve the account and what the media is for (platform, ad format, placement or role).
2. Offer images and videos already in the account first, using the platform's library tools
   (for example `discover_meta_assets`, `list_google_image_library`,
   `list_linkedin_image_library`, `list_amazon_assets`, `list_tiktok_video_library` or
   `list_pinterest_image_library`).
3. For new media, check the upload tool's inputs for what it accepts, such as an existing
   asset ID or media the user attached. If you can't pass the user's media, ask for another form
   the tool accepts or offer an account image. Never invent a hash or asset ID.
4. When the upload tool offers a check-only mode, use it first to measure size and format and
   preview the media. Compare it with the platform's guidance for the intended placement and
   tell the user about any mismatch. Offer an edited version only if the user agrees.

## Upload

Each platform has its own upload tools: `upload_google_images`, `upload_meta_images`,
`upload_linkedin_images`, `upload_linkedin_video`, `upload_linkedin_document`,
`upload_amazon_images`, `upload_amazon_video`, `upload_tiktok_images`, `upload_tiktok_video`,
`upload_pinterest_images` and `upload_pinterest_video`. Amazon uploads declare whether the media
shows an AI-generated person or voice: ask the user. A TikTok video ad also needs a cover image
of the same shape.

1. Show the account and the exact files and their roles, and get the user's explicit yes.
2. Call the upload tool once. Report each item separately: uploaded (with its ID), failed (with
   the reason), or unconfirmed. Don't call a whole batch ready when only part of it is.
3. A video may still be processing after upload: check its status with the platform's video status tool (for example
   `get_meta_video_status` or `get_linkedin_video_status`) and don't
   upload it again.
4. If an upload is unconfirmed, it may or may not have applied. Ask the user to check in the
   ad platform before trying again, and read the object back with the platform's list or details tool before anything else; don't resend.

## Use media in ads

- Uploading attaches nothing. Adding media to a campaign or ad is a separate change: show the
  exact campaign, ad and media, get the user's yes, then use the matching tool (for example
  `update_google_ad_assets`, the matching add-ad tool or `update_meta_ad`). A new ad in a campaign
  that is on can start showing once the platform approves it: say so before the yes.
- A whole new campaign belongs in the `campaign-creation` skill; changes to existing ads belong
  in `campaign-management`.
