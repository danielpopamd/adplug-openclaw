---
name: adplug-morning-check
description: "Use for the daily morning check, or when someone asks if anything is wrong with their ads today. One pass over every connected ad platform. Reports alarms only."
---

# Morning check across platforms

Follow `adplug-house-rules` in every step.

## What it is

One check, one reply, every platform. Most days the reply should be this short: "All quiet. Google, Meta, LinkedIn, Microsoft and Reddit checked." Name only the platforms you really read.

It does not judge performance. One quiet day is not a trend.

## What to read

Yesterday against the same weekday in the last four weeks. For each connected platform, in the group:

1. Can the account run at all? An account on hold, a platform that needs reconnecting, on Meta an unpaid balance or a spending limit reached, and on Reddit an account that is not approved or has no working payment method. You can't see billing on every platform. If a whole account stops spending, say billing is the first thing to check by hand.
2. Spend. Far above or far below its usual weekday, by platform and then by campaign.
3. Stopped. A campaign that spent on its usual weekday and spent nothing yesterday, while it is still switched on.
4. Results. The result that counts went to zero on a platform that normally gets several a day. Yesterday's clicks may still turn into results, so on Google count conversions by the day they happened, and elsewhere wait for a second day at zero, unless every platform dropped together. On a small account, look at the last seven days before you call it an alarm.
5. Ads and pages. Newly rejected ads that were carrying spend. If you can open web pages, open the landing page behind the most spend on each platform and flag one that does not load.

Where to look:

- Google: `google_ads_daily_trends`, then `google_ads_campaign_performance`, with `by_conversion_date` for results. Its serving view gives Google's own reasons. Read it for the account, then for each campaign it flags, to see rejected ads.
- Meta: `meta_ads_performance` with `daily_account`, then `daily` for campaigns. `meta_ads_list` for ads with status DISAPPROVED and WITH_ISSUES. `meta_ads_diagnose` for a problem with the account itself. It also lists ads someone paused on purpose, so leave those out.
- LinkedIn: `linkedin_ads_performance` with `campaign_group` for campaigns (its `campaign` report is ad sets), one day at a time, and `linkedin_ads_list` for active ads with their review status.
- Microsoft: `microsoft_ads_performance` by day and by campaign, and `microsoft_ads_list` for the ads in the ad groups that carry the spend.
- Reddit: `reddit_ads_performance` with `daily_campaign`. `reddit_ads_diagnose` for approval, billing, rejected ads and a pixel that went quiet. Leave out what someone paused on purpose.

Raise the limit on a large account, or a list can stop early. If it did, say so.

## Read the platforms together

This is the part a single platform can't show:

- Results fell on every platform at once: suspect the website, the form, the checkout or the tracking, not the ads. Open the landing page if you can. This goes first.
- Results fell on one platform and the others held: look at that platform's tracking and recent changes.
- Spend jumped on one platform the day after a budget changed somewhere: check the change log before you raise an alarm.
- A sale, a holiday or a launch they told you about explains the move: say so in the same line.

## What you return

Nothing wrong: the one line.

Something wrong: one line per alarm, worst first, five at most. Each has the platform, the campaign, the number next to its usual number, and what you would do. If a platform could not be read, that is a line too. End with: reply with the row number and I will preview it.

If yesterday's alarm is not solved yet, repeat it in a few words with its age.
