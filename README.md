# Adneuron for Claude

Work with Google, Meta (Facebook and Instagram), LinkedIn, Amazon, TikTok and Pinterest ads
through Adneuron's hosted service. This plugin adds
workflows for reporting, diagnosis, budget review, keyword planning, campaign creation,
media and explicitly confirmed campaign management. Actual operations depend on the connected
account, permissions and live Adneuron availability; a listed tool does not enable every format.

## Requirements

- An Adneuron account and a connected Google, Meta, LinkedIn, Amazon, TikTok or Pinterest ad
  account for native operations.
- An eligible Claude surface and any organization approval required for its plugins/connectors.
- The exact account permissions, selected assets and operation availability returned by Adneuron.

## Workflows

| Skill | Use it for | Example |
|---|---|---|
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

Skills follow the live schema, actual results and returned next steps. Pending or unverified
capabilities are not promised. Missing data stays unknown; fractional results, currencies,
actual dates, attribution and provisional periods remain visible.

## How changes work

Reporting is not permission to change an account. Before any change, Claude shows exactly what
will change (current and new values, in the account currency) and waits for your explicit yes.
New campaigns are created paused; turning one on is a separate change you confirm. Uploading
media creates no ad. Adding the plugin grants no authority to change anything, and
Adneuron's own checks (permissions, account access, availability) still apply to every change.

## Usage, privacy and support

Use `get_usage` for current limits and usage; see [plans](https://adneuron.ai/pricing).
Adneuron calls can count toward your plan. Reuse results while following necessary continuation
and recovery; do not bypass a limit or retry an ambiguous write.

The plugin sends requests to Adneuron's hosted service. Confirmed operations can involve
the connected ad platforms, including selected media uploads. Account results and previews enter
your Claude conversation; the user's selected media may be retained/processed as described in
Adneuron's [privacy policy](https://adneuron.ai/privacy). Only when the user asks, a customer list
can be sent to LinkedIn or Pinterest and CRM stages to LinkedIn (emails and mobile IDs
hashed; Pinterest partner IDs as given; a LinkedIn contact list's names, job titles, companies
and countries go as plain text unless the user picks emails only), and lead form answers from Meta, LinkedIn, TikTok or Pinterest can be read into the
conversation. Never transfer account data to unrelated services
without the user's request. [Support](https://adneuron.ai/support).
