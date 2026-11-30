---
name: "ad-copy-from-library"
description: "Write new Meta or Google ad copy for a client based on what works in the agency's Ad Copy Library. Use when asked to write, draft or brainstorm ads, hooks or headlines for a client."
---

# Ad copy from the Ad Copy Library

The agency's Ad Copy Library is a Google Sheet with every Meta and Google ad it has run for its clients, tagged and scored:
https://docs.google.com/spreadsheets/d/[SHEET_ID] (ID [SHEET_ID])

Tabs: Ads (one row per ad: copy, tags, results, Score, Tier), Clients, Tag list (tag meanings), Patterns, Insights log.
Monthly findings also live in the Google Doc "Ad Copy Insights" (newest month at the top).

## 1. Get the brief
You need: client, platform (Meta or Google), the service or product, and anything special (offer, deadline, audience). If the client or service is missing, ask once. Infer market, language and region from the Clients tab. Write in the market's language.

## 2. Find what works
Read the Ads tab with the Google Sheets connector. Use only rows with Data quality = OK.
- Pull the Top 20% ads for the same market and the same service. If fewer than 5, widen to the same region, then to the same vertical.
- Also pull this client's own best and worst ads, if any.
- Note which Hook, Main angle, Offer, Emoji, Bullet list and Length show up most in the top ads vs the rest.
- Read the newest month in "Ad Copy Insights" and the Insights log tab, and follow any "roll out" actions for this client.
Tell the user in 2 to 4 lines what patterns you are using and how many ads they are based on. If it is fewer than 10 ads, say it is an early signal.

## 2b. Google only: pull the ad groups and keywords
Google ads must match the keywords in their ad group, or Ad Strength and Quality Score drop. Do this before writing any Google copy:
- Find the client's Google account ID in the Clients tab. Use the Google Ads connector (search on `ad_group_criterion`) to list every enabled ad group in enabled campaigns with its active, non-negative keywords and match types. Pull 90 days of impressions, clicks and conversions per keyword (`keyword_view`) to see which keywords carry the volume.
- Never write from the ad group name alone. The name can be misleading.
- Mine the keywords for facts such as locations, old brand names and landmarks.
- Write one RSA per ad group. If two ad groups only split match types for the same keywords, one RSA can serve both. Say so.
- Flag to the user anything odd you see: competitor names in the keywords, superlative keywords, or a broad ad group overlapping an exact one on the same keyword.

## 3. Write drafts
Default: 3 drafts, each using a different winning pattern.
- Meta: primary text, headline (max 40 characters), description, CTA, and a one line image or video idea.
- Google RSA: 15 headlines (max 30 characters each) and 4 descriptions (max 90 characters each). Check character counts with a script, and check there are no duplicate headlines.
  - Keyword relevance: at least 4 or 5 headlines contain the ad group's top keywords or close variants (different word order, singular and plural). Put the highest volume keyword in headline 1 and suggest pinning it there.
  - At least 2 descriptions include the main keyword naturally.
  - The rest of the headlines carry the winning patterns from step 2 so the ad is not just a keyword list.
  - For question keywords, answer the question in a headline or description.
  - Above each RSA, list the ad group's keywords so the reviewer can see the match.
  - Offer a Google Ads Editor CSV (Campaign, Ad group, Headline 1 to 15, Description 1 to 4, Ad status = Paused).
- Write in the client's language and voice. Look at the client's own past ads for tone, prices, offers and booking details. Never invent prices, offers or awards. If you need one, leave a [placeholder].
- Use patterns and angles only. Never copy another client's sentences.
- Label each draft: "Based on: [hook] + [angle] + [offer], from X top ads in [market]". For Google, also say which keywords it targets.
- Suggest an ad name: [AGENCY]_[client]_[pattern]_[date].

## 4. Compliance check
Flag, do not silently fix:
- Guaranteed or misleading results
- Exaggerated promises
- Pressure tactics and fake urgency
- Prices or offers without the conditions
Under each draft write "Compliance: OK" or list the flags. Remind the user a person must review before anything goes live. Never publish or create ads in an ad account.

## 5. Hand over
Show the drafts in the chat, ready to copy. Offer to adjust tone, length or angle, or to write variations for an A/B test.
