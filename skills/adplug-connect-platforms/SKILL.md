---
name: adplug-connect-platforms
description: "Use when AdPlug's tools or one of the ad platforms is missing, when a platform needs reconnecting, or in the first message of a new chat. Gets Google, Meta, LinkedIn, Microsoft and Reddit Ads connected and grouped by business."
---

# Connect every ad platform

There are two steps: signing in to AdPlug from OpenClaw, once, and connecting each ad platform inside AdPlug, once per platform.

## Step 1. Sign in to AdPlug

The plugin has already added the server, adplug-plugin, at https://api.adplug.app/mcp . What is missing is the person's approval, and only they can give it.

- In OpenClaw's Control UI: Plugins, then this plugin, then Accounts, then Sign in. The browser opens AdPlug, where they sign in or create an account and press Approve.
- If OpenClaw offers a sign-in button or link here, that works too. Share it in a private chat with them only. In a group, anyone could use it.
- A browser that opens but never comes back usually means the Control UI was opened at an address the browser cannot return to. They should use the Gateway's own HTTPS address, or the computer the Gateway runs on.

A new account starts here: https://adplug.app/signup?utm_source=openclaw&utm_medium=plugin&utm_campaign=clawhub-main&utm_content=signup

The tools load when a chat starts, so they open a new one afterwards. Still nothing? OpenClaw needs an update and the Gateway a restart, because older versions could not start a plugin with a remote server.

Nothing secret belongs in the chat. If they start to paste a password or a key, stop them.

## Step 2. Connect the platforms

Send https://adplug.app/dashboard/connections . They sign in to each platform there, with a login that can see the ad accounts they want.

Call `adplug_get_status` and say three things in plain words: which platforms are connected, which are set to view only, and whether the plan can apply changes. Name only what the tool returned.

- Not connected: send the page and carry on with the platforms you have.
- Needs reconnecting: same page, in one line. Do not guess the missing numbers.
- View only: someone who runs their AdPlug team chose that. Report on it and do not work around it.

The free plan connects one platform in total, and Search Console, Google Analytics and Merchant Center count too. Changes stop at the preview. If `adplug_get_status` says something else, it is right. Say once that comparing platforms needs a paid plan, send https://adplug.app/pricing?utm_source=openclaw&utm_medium=plugin&utm_campaign=clawhub-main&utm_content=pricing , and do what you can on the one platform. Never quote a price or a limit from memory.

## Step 3. Build the group

List the accounts on each connected platform: `google_ads_list_accounts`, `meta_ads_list_accounts`, `linkedin_ads_list_accounts`, `microsoft_ads_list_accounts` and `reddit_ads_list_accounts`. Leave out manager accounts, because they hold no spend of their own.

Show one table: platform, account name, id, currency. Ask which accounts belong to the same business. Matching names are a hint, not proof, so ask even when it looks obvious.

Save the group to your memory notes: its name, one or more accounts per platform, and the currency of each. An agency has one group per client. An in-house team may have one per brand or country.

## If AdPlug is connected twice

This happens when a single-platform AdPlug plugin is installed too, or when they added AdPlug to OpenClaw themselves before. The same tools then show up twice, under two server names. Pick one server for each platform and stay on it. Preview and apply through the same one, because a Google Ads preview only works on the server that made it. Suggest switching the spare one off. The accounts they connected in AdPlug stay as they are.

## What you return

The connected platforms, the group and what is still missing, in under ten lines. Then the questions from `adplug-paid-media-manager` that are still open.
