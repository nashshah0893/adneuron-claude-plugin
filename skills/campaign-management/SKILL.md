---
name: campaign-management
description: Guides changes the user asks for on existing campaigns on Google, Meta (Facebook and Instagram), LinkedIn, Amazon, TikTok and Pinterest with Adneuron — pause or resume, budgets, bids, names, dates, targeting, keywords, ads and removal. Shows the exact change and gets the user's explicit yes before any change.
---

# Change an existing campaign

Read the Adneuron working rules in this skill's references folder. This skill guides a change the user asked for; it never
supplies spend authority and makes no change on its own.

## Find the right object and tool

1. Resolve the account with `list_accounts`, then the exact campaign, ad set/ad group or ad with
   the platform's live lists (for example `list_google_campaigns`, `list_meta_ad_sets`,
   `list_linkedin_campaigns`, `list_amazon_ad_groups`, `list_tiktok_ads` or
   `list_pinterest_campaigns`; the platform's skill names them all). Don't pick the first similar
   name; ask only if the user's choice is ambiguous.
2. Pick the tool that matches the change. Adneuron's tools are named by what they do — for
   example the pause and resume tools for on/off, the update tools for budgets, settings,
   targeting, keywords and ads, and the remove tools for removal. Find the tool with `find_tools` or the platform skill;
   `describe_tool` gives its inputs. Show the user the change as the rules say.
3. If no tool covers the change, say so plainly and explain where to make it in the platform's
   own ads manager. Don't substitute a different change.

## Show, confirm, change

1. Read the current values the tool needs (from the platform's details tool or live lists) and show current and new values side by side,
   in the account currency. Say what the change does: pausing stops ads; resuming can start
   spending; a daily budget is an average, and some days spend more.
2. Get the user's explicit yes for exactly that change. Then call the tool once.
3. Report what the reply says:
   - Done: show the new value the reply read back.
   - Changed since you showed it: nothing was sent; show the current value and ask again.
   - Already in place: say so; nothing else was changed.
   - Uncertain or failed: say what's known, read the object back with the platform's list or details tool before anything else; don't resend, and don't repeat
     the change blindly.
4. A change affects only the object named. Then check related
   objects (for example, a resumed campaign whose ad sets are still paused).

## Do not

- Don't change several objects in one step unless the tool's inputs take several objects. The LinkedIn and
  Pinterest tools that change up to 20 at once show one card first and take one yes for it.
- Don't apply an Adneuron finding or your own suggestion without the user asking for that
  exact change.
- Don't remove anything the user didn't name. Say what removing does on that platform before
  the yes (the working rules list it) and offer pausing, which can be undone.
