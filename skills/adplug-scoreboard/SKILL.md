---
name: adplug-scoreboard
description: "Use whenever results from two or more ad platforms appear in one table, or when someone asks which platform works best or why the platforms claim more sales than the business made. Makes Google, Meta, LinkedIn, Microsoft and Reddit numbers fair to compare."
---

# One scoreboard for every platform

Follow `adplug-house-rules` in every step.

## Why the platforms never add up

Each platform counts a sale it had a hand in. One customer can click a Google ad, see a Meta ad, and be counted by both. So the platforms' own totals can add up to more than the business sold. That is normal, and it is why their conversions are never added up and called customers. The one place you add them is the gap line below, where they are called claims.

The referee is the count from outside: orders in the shop, or qualified leads in the CRM. Ask for it once, remember where it comes from, and ask for the new number each time you need it. If you can already read their shop or CRM, read it there.

## Make it fair before you compare

1. Same dates everywhere, written as start and end dates. For anything you will judge, ask how long a customer usually takes from the click to the sale or the lead, and end the period that far back, at least two days. The newer period always has fewer late results than the older one, so say so before you call it a drop. A weekly report may run to yesterday, but it informs. It does not judge.
2. For a comparison, read the two periods yourself, as two date ranges with the same number of days and the same weekdays. A calendar month is the exception: compare it per day. Do not mix one platform's built-in comparison with another's.
3. Same result. List what each platform counts now: the purchase, the demo, the form, the call. A lead on a form inside LinkedIn, Meta or Reddit is not the same as a demo booked on the site. If they differ, show them on separate lines.
4. Same way of counting. Write down how long after a click or a view each platform may claim a result. Google, Microsoft and LinkedIn set this per conversion. Meta sets it per ad set, and its default is a 7-day click and 1-day view window. Reddit has one window for the whole ad account. The default is a 28-day click and a 1-day view, so it can claim more than Meta does. Read the real window for each account with `reddit_ads_list_accounts` and write it next to the numbers. The 7-day setting on a Reddit ad group, or on a campaign that holds the budget, is what Reddit optimises for. It is not what Reddit reports. When Meta, LinkedIn or Reddit is judged against search, show their click-only number too. On Meta, ask `meta_ads_performance` for the `1d_click` and `7d_click` windows. On LinkedIn, the `conversion` report splits after a click from after a view. On Reddit, the `conversions` report splits after a click from after a view. Leads from LinkedIn's own forms have no such split.
5. Same money. One table per currency, unless they gave you a rate.

Each account reports in its own time zone. A day can start hours apart, so judge platforms against each other on weeks, not single days. The morning check reads single days because it only looks for things that broke.

## Where to read it

- Google Ads: `google_ads_account_performance` for the total, `google_ads_campaign_performance` for the campaigns, `google_ads_conversion_performance` for what is counted.
- Meta Ads: `meta_ads_performance`, by account and by campaign. The results column is the event each ad set aims for now, which may not be the result that counts. Read that result by its own name. Meta lists the same sale or lead under several names, so pick one and never add them.
- LinkedIn Ads: `linkedin_ads_performance`, with `campaign_group` for campaigns. Website conversions are in it. Leads from LinkedIn's own forms are in `lead_gen`. Read both.
- Microsoft Ads: `microsoft_ads_performance`, by account and by campaign, with `conversion` for what is counted.
- Reddit Ads: `reddit_ads_performance`, by account and by campaign, with `conversions` for purchases, leads and sign-ups. Leads from Reddit's own forms are a separate number in it. Results can take up to six hours to settle.

## The scoreboard

One row per platform: spend, share of spend, the result that counts, cost per result, change against the period before, and a note on how it counts. For a shop, add the sales value and the return on ad spend each platform claims. LinkedIn shows sales value only in its `conversion` report. Under the table, two lines from the referee:

- The blended cost: total spend divided by all real customers or qualified leads. For a shop, also total sales divided by total spend. No platform can inflate it, but customers who came without an ad make it look better than the ads really are. Say that, and follow its direction over time.
- The gap: what the platforms claim together against what the business counted.

If they have no outside number, say the scoreboard shows what each platform claims. Then judge each platform only against its own past and its own target.

## Read it by job

Search finds people who are already looking. Meta, LinkedIn and Reddit mostly reach people who are not. So the cost per result will differ, and the cheapest row is not always the best one. Brand search is the clearest case: it is cheap because those people already knew the name. Show brand search on its own line whenever you can tell it apart by the campaign name, and ask if you can't.

Google Search and Microsoft Search do nearly the same job. That is the fairest comparison you have.

## What you return

The table, the two referee lines, and at most three sentences on what the numbers support. Name anything that is not fair to compare, and why.
