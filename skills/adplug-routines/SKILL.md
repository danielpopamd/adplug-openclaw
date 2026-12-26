---
name: adplug-routines
description: "Use when someone wants checks or reports across their ad platforms on a schedule, or asks for one of them right away, like the morning check. Sets up four OpenClaw automations that read and report and never change anything."
---

# Four checks on a schedule

## Setting them up

Offer all four, read the times back and create only the ones they want. Make each one an OpenClaw automation with its own isolated session, reporting back to this chat, in the person's time zone. They can see, pause or delete them on the Automations page. Do not call ad tools while you set them up, and do not run them straight away. No access to automations in this chat? Tell them. Each check also runs when they ask for it by name.

One automation covers one group: the ad accounts of one business. An agency sets it up once per client. Put this at the top of each automation's prompt, with the group's name and accounts filled in:

"Use the AdPlug skills. Read and report only. Do not preview or change anything. Business: ... Accounts: ... Result that counts: ... Target: ... Monthly budget: ..."

A run in its own session cannot see this chat, which is why those details go in the prompt. At the end of a run, save the date and the rows you raised to your memory notes, so the next run can say what is still open. If there is no note, mention that briefly and continue.

## Every run

- Follow `adplug-house-rules` and `adplug-scoreboard`.
- Name the business, the dates and the platforms you read in the first lines.
- A platform that is not connected gets one line. Report on the others and never fill in its numbers.
- If `adplug_get_status` shows few requests left this month, keep the two reports and say once that the other checks should be paused.
- The person answers later, in chat, with row numbers. You preview then, from fresh numbers.

## 1. Morning check

Every day at 07:30, weekends included. Follow `adplug-morning-check`: alarms only, with the platforms read together. Most days that is a single line.

## 2. Weekly report

Mondays at 09:00, using the weekly part of `adplug-report`. The report comes first, ready to forward. Then "For you": the decisions, and the changes in the log that are due for a check.

## 3. Budget check

Every Thursday at 09:00. Two questions. Will the month end on budget, by platform and in total, at the pace of the last seven days? And, only if no budget moved in the last two weeks, is there money on one platform that would do more on another? Use the checks in `adplug-move-budget` on the last 28 full days. With no clear case the answer is "Keep the split." With one, bring that move and the evidence for both sides, and ask if they want to see the preview.

## 4. Monthly report

On the 3rd of every month at 09:00, because results from the last days of a month arrive late. Follow the monthly part of `adplug-report` for the last calendar month. Add offers that differ between platforms or have ended, from `adplug-same-offer`. If the shop or CRM number is missing, write the report without it, say what that means, and ask for it at the end.
