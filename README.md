# ad-copy-from-library

An Ad Copy Library: a Claude automation I built at a marketing agency. It turns every Meta and Google ad the agency runs into a scored, tagged library, so the team can see which copy works and reuse it across clients.

## The problem

The agency runs hundreds of ads for many clients across several markets and languages. There was no easy way to see which copy patterns worked where, and winning copy for one client never reached the others.

## How it works

A scheduled Claude task runs every week, using the Meta Ads, Google Ads, Google Sheets, Google Docs and Slack connectors.

**Weekly**
1. Pulls ads from every Meta and Google Ads account in the library.
2. Refreshes spend, clicks and results (last 90 days) for ads already in the sheet.
3. Adds new ads over a minimum spend and tags their copy in its own language.
4. Scores every ad against a median benchmark and ranks it Top 20%, Middle or Bottom 20%.

**Monthly**
5. Compares top ads with the rest, split by region and by vertical, and flags patterns that stopped working.
6. Writes a one-page insights summary and logs each finding with its evidence.
7. Posts a short summary with roll-out actions to the team's Slack channel.

A companion **skill** then lets anyone on the team ask Claude for new ads for a client. It reads the library live, picks the winning patterns for that market, and returns drafts with a compliance check.

## The library sheet

One row per ad. Main columns:

Date added, Platform, Client, Region, Market, Language, Campaign, Ad ID, Status, Objective, Headline, Primary text, Description, CTA, Purpose, Hook, Main angle, All angles, Offer, Service, Emoji, Bullet list, Number in hook, Length, Spend (90d), Impressions, CTR, Link clicks, Results, Cost per result, Benchmark, Benchmark level, Score, Tier, Data quality, Needs review.

## Tags

| Group | Tags |
|---|---|
| Purpose | Customer acquisition, Brand/awareness, Recruitment (kept, not scored) |
| Hook (first line) | Question, Pain point, Offer first, Urgency, Social proof, Aspiration, Statement/intro, n/a (search ad) |
| Main angle | Price/value, Reassurance, Aspiration, Trust/expertise, Convenience, Family, General |
| Offer | Gift/bonus, Monthly price/financing, Fixed-price intro offer, % discount, Free consultation, Price shown, No offer |
| Style | Emoji, Bullet list, Number in hook, Length (Short under 125 characters, Medium 125 to 400, Long over 400) |

Any tag that is a guess is flagged for a human spot check.

## Scoring

- **Score** = benchmark cost per result divided by the ad's cost per result. For awareness ads it is the ad's CTR divided by the benchmark CTR. Above 1 means better than the median.
- **Benchmark** = the client's median for that objective when the client has 3 or more scored ads, otherwise the market median.
- **Tier** = Top 20%, Middle or Bottom 20% of scores within the same objective.
- **Data quality**: ads under a minimum spend are not added, and lead and search ads with fewer than 3 results are not tiered.

## Files

| File | What it is |
|---|---|
| `prompts/weekly-ad-copy-library.md` | The prompt for the weekly scheduled task. |
| `skills/ad-copy-from-library/SKILL.md` | The skill that writes new ad copy from the library. |

Placeholders like `[SHEET_ID]`, `[MANAGER_ACCOUNT_ID]` and `[SLACK_CHANNEL_ID]` replace the real IDs. No client names, account IDs or ad data are included.
