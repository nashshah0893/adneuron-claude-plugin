---
name: getting-started
description: Gets a new Adneuron user from sign-up to their first useful answer, based on where they are in setup — no ad account yet, a connection to fix, no campaigns yet, or ready for next steps such as finding wasted spend. Use when the user is new, has no connected ad account, asks what Adneuron can do, how to start or how to connect Google, Meta (Facebook or Instagram), Amazon, LinkedIn, TikTok or Pinterest. Changes nothing in any ad account.
---

# Getting started with Adneuron

Read the Adneuron working rules in this skill's references folder first. One exception to
them: in this skill, the first call is `get_started`, not `list_accounts`, because it also
answers when no account is connected yet.

## Find where the user is

Call `get_started` first. It is free (it never counts toward the plan) and reads the
workspace's real state. Its `stage` says where the user is:

| `stage` | What it means | What to do |
|---|---|---|
| `connect_account` | No ad account connected yet | Connect one (below) |
| `no_ad_account_shared` | They signed in on the platform but ticked no ad account | Give `retry_url`; they connect again and tick at least one account |
| `choose_client_accounts` | Only a Google manager account is connected (it has no results of its own) | Offer `list_accessible_customers`, then `retry_url` to add client accounts |
| `fix_connection` | Accounts are connected, but Adneuron can't read any of them | Say what `needs_attention` says; give its `reconnect_url` as a link where one is given; for a paused sync without one, offer `sync_account_data` |
| `first_campaign` | An account's first download has finished and it has no campaigns yet | Offer to plan the first campaign (`campaign-creation`) |
| `next_wins` | Connected | Offer the step `offer` names (see After that) |
| `sample_workspace` | The workspace shows fictional sample data | Say so; to use real ads they switch to their own workspace at adneuron.ai |

Data syncs in the background: never ask the user to wait
for a sync or to run a report before going on.

Say where they are in your own words, from the table above. Offer one step at a time: the
user is new, so don't list every tool or every platform's features. Where the reply shows a
card with buttons, let it; don't repeat the whole checklist in text.

If the reply has `upgrade_url`, the plan's calls for this period are used up: say that
first. Reports and changes wait for the reset or an upgrade (`upgrade_url`); getting
started, connecting accounts, usage and sync stay free. If `needs_attention` lists accounts,
mention them briefly: give the `reconnect_url` where one is given; for a paused sync without
one, offer `sync_account_data`.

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

When `stage` is `next_wins`, or the reply has `offer` set to `out_of_calls`, offer the one
step `offer` names, one step at a time. Every other stage has no `offer`: do what the stage
table says for it.

| `offer` | Offer | Then follow |
|---|---|---|
| `see_performance` | A first look at their results: how their ads are doing | `ad-performance-report` |
| `find_waste` | Finding wasted spend | `waste-audit` |
| `check_budgets` | Checking where the budget should go | `budget-review` |
| `create_campaign` | Planning a new campaign | `campaign-creation` |
| `all_done` | Every step is done: connecting another platform, or ask what they want to work on | — |
| `out_of_calls` | The plans (`upgrade_url`); see above | — |

Never offer a step in `steps` marked `"done": true` or `"ready": false`. New campaigns are
created paused, and the user sees the full plan before anything is created.

`connect_another` lists platforms not connected yet; mention it once, briefly, when the
steps are done or the user asks.

## Never

- Never make a change from this skill. Every change follows `campaign-management` or
  `campaign-creation`: show the exact change, get the user's yes, then make one call.
- Never claim a step is done that `get_started` shows as open.
