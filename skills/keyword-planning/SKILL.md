---
name: keyword-planning
description: Researches keyword ideas, search volume and cost estimates with Adneuron — Google Keyword Planner, Pinterest keywords and trends, and Amazon's keyword suggestions. Use for search volume, keyword themes, budget options or planning a Search, Pinterest or Amazon campaign; does not promise traffic or create a campaign automatically.
---

# Keyword and campaign planning

Read the Adneuron working rules in this skill's references folder first.

1. Resolve a connected Google Ads account with `list_accounts`; Keyword Planner uses that
   account's access. Gather the business/service, location and language from existing context.
   Ask only for essential missing details; do not silently assume US or English from API defaults.
2. Call `research_keywords` with the relevant account, up to 20 seed keywords, country and language,
   following the live schema. Show returned volume, competition, CPC/currency and limitations as
   historical estimates, never guaranteed clicks, sales or current auction prices.
3. Group ideas by intent and relevance. Low volume alone does not make a high-intent keyword
   unsuitable. Present a short, reasoned shortlist and clearly label suggested negatives.
4. When useful, call `get_budget_recommendation` for a chosen shortlist (maximum 20 keywords)
   and location. Describe returned Conservative/Moderate/Aggressive tiers as modelled scenarios;
   estimated traffic shares are assumptions, not outcomes or a reason to spend more automatically.
5. For a new campaign, use `select_google_campaign_type` and its actual supported-family guidance.
   Do not rank unsupported campaign types or promise a full Performance Max lifecycle.
6. Present a concise keyword table, optional scenario comparison, suggested structure and one
   follow-up. If the user wants to create the campaign, continue with `campaign-creation`
   (show the full campaign, get an explicit yes, create it paused). Do not default to manual
   Google Ads instructions when Adneuron can handle it; if it cannot, explain that limitation.

## Other platforms

- Pinterest: `research_pinterest_keywords` for keywords and their volume, `get_pinterest_trends`
  for what people search over time. A keyword Pinterest has no figure for is named in a note,
  not shown as zero.
- Amazon: `get_amazon_keyword_recommendations` and `get_amazon_target_recommendations` give
  Amazon's own suggestions for the account's products; ask each keyword's match type.

No native account changes occur during research. Approval of keyword ideas is not approval to
create, activate or change spend.
