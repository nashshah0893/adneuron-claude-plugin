# Adneuron for Claude

Work with Google, Meta (Facebook and Instagram), LinkedIn, Amazon, TikTok and Pinterest ads
through Adneuron's hosted service. This plugin adds
workflows for reporting, diagnosis, budget review, keyword planning, campaign creation,
media and explicitly confirmed campaign management. Actual operations depend on the connected
account, permissions and live Adneuron availability; a listed tool does not enable every format.

What the server's tools can do: send (customer lists, CRM stages, test leads, feedback),
publish (create, upload, boost and turn on ads), delete (remove campaigns, ad groups, ads and
more), pay (no tool makes payments) and change access (link Google Merchant Center, connect an
ad account). Claude asks for your yes before each change; details are below.

## Requirements

- An Adneuron account. Reports and changes need a connected Google, Meta, LinkedIn, Amazon,
  TikTok or Pinterest ad account; `getting-started` helps connect one.
- An eligible Claude surface and any organization approval required for its plugins/connectors.
- The exact account permissions, selected assets and operation availability returned by Adneuron.

## Workflows

| Skill | Use it for | Example |
|---|---|---|
| `getting-started` | Where you are in setup: connecting or fixing an ad account, a Google manager's client accounts, then a first step such as a report, a waste check, a budget check or a first campaign | I just signed up. Where do I start? |
| `ad-performance-report` | Account/campaign results, compatible comparisons and readable charts | How did my ads perform last week? |
| `budget-review` | Budget ownership, compatible spend pacing and user-target scenarios | How are we pacing against this month's budget? |
| `performance-diagnosis` | Changes, pixel events, selected ad-set learning and creative evidence | Why did results change, and what can we verify? |
| `waste-audit` | Each platform's waste checks and the stored findings, with evidence and uncertainty | Where is my LinkedIn ad money not working? |
| `keyword-planning` | Google, Pinterest and Amazon keyword ideas, volumes and cost estimates | Plan Search keywords for my plumbing business. |
| `campaign-creation` | Draft → show every setting → explicit yes → created paused | Help me create a Meta carousel campaign. |
| `campaign-media` | Choose, check and upload images/videos with an explicit yes; use them in ads | Upload this image to my Meta account. |
| `campaign-management` | Pause/resume, budgets, settings, targeting, keywords, ads and removal, each after an explicit yes | Lower this campaign's daily budget to 40 a day. |

Platform skills explain each platform's own structure, tools and rules:

| Skill | Platform | Example |
|---|---|---|
| `google-ads` | Search, Display, Demand Gen, Performance Max and Shopping | Add negative keywords to my Search campaign. |
| `meta-ads` | Facebook and Instagram: image, video, carousel, boosted posts and catalogs | Boost my latest Instagram post. |
| `linkedin-ads` | Campaign groups, campaigns, lead generation and B2B targeting | Create a LinkedIn lead gen campaign for IT directors. |
| `amazon-ads` | Sponsored Products, Brands and Display; ACOS and TACOS | Which search terms are costing me money on Amazon? |
| `tiktok-ads` | Video and Smart+ campaigns, Spark ads | Make a TikTok video campaign for my new product. |
| `pinterest-ads` | Image, video, carousel, catalog and Pin campaigns | Which Pinterest ads are getting saves but no visits? |

Skills follow the tools' current inputs and actual results. Pending or unverified
capabilities are not promised. Missing data stays unknown; fractional results, currencies,
actual dates, attribution and provisional periods remain visible.

## How changes work

Reporting is not permission to change an account. Before any change, Claude shows exactly what
will change (current and new values, in the account currency) and waits for your explicit yes.
New campaigns are created paused; turning one on is a separate change you confirm. Uploading
media creates no ad. Adding the plugin grants no authority to change anything, and
Adneuron's own checks (permissions, account access, availability) still apply to every change.

## What the server's tools can do

The plugin has one connector, `adneuron-compact`, at `https://mcp.adneuron.ai/compact/mcp`, the
same server as the Adneuron connector in the Claude directory. It lists the cross-platform tools
by name and reaches every platform tool through that platform's read, create, update and remove
tools. Its tools read your ad accounts, and some of them change them. Claude asks for your
explicit yes before each change; the server can't see that yes itself.

Updating from 0.7.2 or 0.7.3: `adneuron-compact` stays as it was, and the second connector,
`adneuron` (every tool listed by name), is removed. If you had signed in only to `adneuron`, sign
in to `adneuron-compact` once. "Don't ask again" choices saved for `adneuron`'s tools don't carry
over; allowing one of the read, create, update or remove tools covers every tool it runs.
Updating from 0.7.0 or earlier: the connector is now named `adneuron-compact`, so Claude may ask
you to sign in to Adneuron once more.

- **Publish:** create campaigns, ad groups, ad sets and ads; boost an existing Facebook or
  Instagram post; copy a campaign; create lead forms, audiences, pixels, conversion tags,
  conversion actions and promotions; upload images, videos and documents to an ad account.
  New campaigns and copies are created paused, and turning one on makes it run publicly. An ad
  added to a campaign that's already running can start showing as soon as the platform
  approves it.
- **Change:** budgets, bids, targeting, keywords, schedules, settings and on/off status of
  campaigns, ad groups, ad sets and ads; apply or dismiss Google's recommendations.
- **Send:** send a customer list to LinkedIn or Pinterest to build an audience, CRM stages to
  LinkedIn's conversion tracking, a test lead to a Pinterest or TikTok lead form, a request to
  a LinkedIn member to approve sponsoring their post, and your feedback to the Adneuron team.
- **Delete:** remove campaigns, campaign groups, ad groups, ad sets, ads, asset groups,
  promotions, conversion actions and custom conversion goals; delete a Google shared negative
  keyword list; archive LinkedIn lead forms; archive LinkedIn campaigns (a campaign can be
  turned back on); and remove keywords, negative keywords and targeting.
  - Removing a campaign, ad group or ad can't be undone on any platform. Google, TikTok and
    LinkedIn remove it, and its past results stay in reports. Amazon and
    Pinterest archive it permanently (a Pinterest draft is deleted). Meta archives it by
    default, keeping its results in reports, or deletes it permanently when you ask.
  - Removing a Google asset group, and deleting a Google custom conversion goal, a shared
    negative keyword list or a Pinterest promotion, is permanent. A removed Google conversion
    action is archived and can be turned back on, if Google allows it. Removing a conversion
    action or goal held in a Google manager account affects every account that uses it.
- **Pay:** no tool makes a payment or charges you. Turning a campaign on, raising a budget or
  changing bids lets the ad platform spend more from your own ad account, billed by that
  platform. An Amazon budget rule raises a budget later, on its schedule or event, without
  asking again.
- **Change access:** link or unlink a Google Merchant Center account to a Google Ads account,
  and give you a link to connect another ad account, which you finish on the platform's own
  sign-in page. No tool changes who can use your ad accounts or your Adneuron workspace.

Reports, lookups, suggestions and waste checks change nothing.

## Usage, privacy and support

Use `get_usage` for current limits and usage; see [plans](https://adneuron.ai/pricing).
Adneuron calls can count toward your plan; `get_started`, `connect_account` and `get_usage`
never do. Reuse results while following necessary continuation
and recovery; do not bypass a limit or retry an ambiguous write.

The plugin sends requests to Adneuron's hosted service. Confirmed operations can involve
the connected ad platforms, including selected media uploads. Account results and previews enter
your Claude conversation; the user's selected media may be retained/processed as described in
Adneuron's [privacy policy](https://adneuron.ai/privacy). Only when the user asks, a customer list
can be sent to LinkedIn or Pinterest and CRM stages to LinkedIn (emails and mobile IDs
hashed; Pinterest partner IDs as given; a LinkedIn contact list's names, job titles, companies
and countries go as plain text unless the user picks emails only), and lead form answers from Meta, LinkedIn, TikTok or Pinterest can be read into the
conversation. Never transfer account data to unrelated services
without the user's request. [Terms of service](https://adneuron.ai/terms).
[Support](https://adneuron.ai/support).
