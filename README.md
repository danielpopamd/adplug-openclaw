# AdPlug: Google, Meta, LinkedIn, Microsoft and Reddit Ads

Find out which ad platform should get more of your budget. Google Ads, Meta Ads, LinkedIn Ads, Microsoft Ads and Reddit Ads are compared on the same dates and the same result. It's for agencies and in-house teams who have to explain the split to a client or a boss. You see every change before it's made, and you decide.

## Compare your ad platforms fairly

Accounts are grouped by business or client, then compared on the same dates and the same result, with one currency per table. Two platforms can claim the same sale, so their conversions aren't added up and called customers. Give the agent the order or lead count from your shop or CRM, and it goes by that.

- Run one morning check, alarms only. If results drop everywhere at once, it looks at the website or tracking first.
- Forward one weekly or monthly report to your boss or client.
- Move budget: lower one platform, check it, then raise the other.
- Compare one offer or audience on each platform.
- Keep one change log, and ask to put a setting back to its old value.

The checks and rules come from how Daniel Popa, who founded AdPlug, runs ad accounts. He's spent 12 years in PPC and managed more than $100M in ad spend.

## Prompts to start with

- "Check tracking, wasted spend and tired ads across my ad platforms, last 30 days. Which five problems cost me the most?"
- "Where would next month's budget work hardest across my ad platforms? Preview the moves, but don't apply them."
- "Write last month's client report across every platform: results against the month before, why they moved and what's next."

## Scheduled checks

Ask the agent to set up any of these as OpenClaw automations: a morning check, a weekly report, a Thursday budget check and a monthly report. They're set up to read and report, nothing more.

## Approve changes first

The agent is told to preview a change and wait until you agree. On Google Ads, AdPlug also refuses a change that has no preview. When the agent builds a campaign, it's told to leave it paused (a draft on LinkedIn) until you switch it on. The post behind a Reddit ad is different. It's published from your business profile as soon as it's made, stays out of feeds until an ad promotes it, and its text and picture can't be edited later. So the agent is told to show you the whole post first.

The free plan connects one platform and is view only (changes are previewed, not applied), so comparing platforms and applying changes need a [paid plan](https://adplug.app/pricing).

## Install and connect

You need a free AdPlug account. You also need a login for each ad platform you want to connect, with access to its ad accounts.

1. Run:

   ```
   openclaw plugins install clawhub:@danielpopamd/adplug
   ```

2. Go to Plugins in OpenClaw, pick this one and choose Sign in under Accounts. Log in to AdPlug in your browser (or [create an account](https://adplug.app/signup?utm_source=openclaw&utm_medium=plugin&utm_campaign=clawhub-main&utm_content=signup), it's free) and press Approve.
3. Connect each ad platform once: https://adplug.app/dashboard/connections
4. Open a new chat and ask.

Signing in happens in your browser, never in the chat. Plugin not starting? Your OpenClaw is probably out of date, so update it.

## This plugin or a single one?

This one already covers all five, so adding a single ads plugin shows the same tools twice. The single ones go deeper on search terms, creative fatigue and lead forms. Search Console and Google Analytics are separate plugins.

```
openclaw plugins install clawhub:@danielpopamd/google-ads-assistant
openclaw plugins install clawhub:@danielpopamd/linkedin-ads-assistant
openclaw plugins install clawhub:@danielpopamd/meta-ads-assistant
openclaw plugins install clawhub:@danielpopamd/google-search-console-assistant
openclaw plugins install clawhub:@danielpopamd/google-analytics-assistant
```

[All integrations](https://adplug.app/integrations?utm_source=openclaw&utm_medium=plugin&utm_campaign=clawhub-main&utm_content=integration) | [Privacy](https://adplug.app/privacy) | [Terms](https://adplug.app/terms)
