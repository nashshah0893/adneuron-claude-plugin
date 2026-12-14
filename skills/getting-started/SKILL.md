---
name: getting-started
description: Gets a new Adneuron user from sign-up to their first useful answer, based on where they are in setup — no ad account yet, a connection to fix, no campaigns yet, or ready for next steps such as finding wasted spend. Use when the user is new, has no connected ad account, asks what Adneuron can do, how to start or how to connect Google, Meta (Facebook or Instagram), Amazon, LinkedIn, TikTok or Pinterest. Changes nothing in any ad account.
---

# Getting started with Adneuron

Read the Adneuron working rules in this skill's references folder first.

## Find where the user is

Call `get_started` first. It is free (it never counts toward the plan) and reads the
workspace's real state. Its `stage` says where the user is:

| `stage` | What it means | What to do |
|---|---|---|
| `connect_account` | No ad account connected yet | Connect one (below) |
| `no_ad_account_shared` | They signed in on the platform but ticked no ad account | Give `retry_url`; they connect again and tick at least one account |
| `choose_client_accounts` | Only a Google manager account is connected (it has no results of its own) | Offer `list_accessible_customers`, then `retry_url` to add client accounts |
| `fix_connection` | Accounts are connected, but Adneuron can't read any of them | Say what `needs_attention` says; give its `reconnect_url` as a link |
| `first_campaign` | The accounts have no campaigns yet | Offer to plan the first campaign (`campaign-creation`) |
| `next_wins` | Connected | Offer what `offer` names: a first look at results, or the next open step from `steps` |
| `sample_workspace` | The workspace shows fictional sample data | Say so; to use real ads they switch to their own workspace at adneuron.ai |

Data syncs in the background and reports refresh it as needed: never ask the user to wait
for a sync or to run a report before going on.

Lead with `headline` and `next_step` in your own words. Offer one step at a time: the
user is new, so don't list every tool or every platform's features. Where the reply shows a
card with buttons, let it; don't repeat the whole checklist in text.

If `next_step` says the plan's calls are used up, say that first: reports and changes wait
for the reset or an upgrade (`upgrade_url`), and getting started, connecting accounts,
usage and sync stay free. If `needs_attention` lists accounts, mention them briefly: give
the `reconnect_url` where one is given; for a paused sync without one, offer
`sync_account_data`.

## Connect an ad account

1. Ask which platform they advertise on, unless they said. If they're unsure, show the
   names from `connect_links`.
2. Give that platform's link: the `url` in `connect_links`, or call `connect_account` with
   the platform (`google_ads`, `meta`, `instagram`, `amazon_ads`, `linkedin`, `tiktok` or
   `pinterest`; also free).
3. Say what they'll see: the link opens Adneuron's Ad Accounts page (they sign in to
   Adneuron if asked) with the platform's Connect button picked out. They press Connect, sign
   in on the platform's own page and choose which ad accounts to share. The one exception:
   `connect_account` for Google gives Google's own sign-in link directly.
4. Connecting changes nothing in their ads. Never ask them to type a password or code into
   the chat.
5. Meta's Instagram login is for people with no Facebook login, and is in early access: only
   invited accounts can finish it until Meta approves it. Offer the Facebook login first.
6. ChatGPT Ads can't be connected yet. Say so plainly if asked.
7. When they say they're done, call `get_started` again to confirm and move on.

## After that

Once an account is connected, offer what `offer` names (the card's buttons), one step at a
time. It is a first look at their results ("How are my ads doing?") until a waste check can
answer, then the next open step from `steps` with its ready-to-ask `prompt`. Never offer a
step marked `"ready": false`.

- How are my ads doing: follow `ad-performance-report`.
- Find wasted spend: follow `waste-audit`.
- Check where the budget should go: follow `budget-review`.
- Plan a new campaign: follow `campaign-creation`. New campaigns are created paused, and the
  user sees the full plan before anything is created.

`connect_another` lists platforms not connected yet; mention it once, briefly, when the
steps are done or the user asks.

## Never

- Never make a change from this skill. Every change follows `campaign-management` or
  `campaign-creation`: show the exact change, get the user's yes, then make one call.
- Never claim a step is done that `get_started` shows as open.
