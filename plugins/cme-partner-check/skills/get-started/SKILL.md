---
name: get-started
description: The home screen for CME Partner Check. Introduces it, shows setup status and account details with options and tips, and guides setup one step at a time - connecting Firecrawl so more pages can be read, signing in to or setting up a CME Partner Check account, and running a first check. Use when someone is new to CME Partner Check, asks how to get started, what it does or how to set it up, wants to connect Firecrawl for partner checks, wants to set up, sign in to or check the plan or approval of their CME Partner Check account, asks what is left to set up or what else it can do, or wants to see or manage their account, saved partners, saved rules or last results. To check a named partner, use partner-check instead.
---

# Get started with CME Partner Check

Help the person reach a useful first check quickly. Both setup steps are optional, so never make them a condition for checking a partner.

## How to guide

- One step per message, then stop and wait. Use plain words, and offer choices where the app supports them.
- Look before you ask. Skip whatever is already done, and say it's done.
- If they asked only about one part, such as Firecrawl or their account, go straight to that step.
- "Skip" is always fine. Move on without asking again.
- Never ask for a password, sign-in code or API key. If they paste one, don't use or repeat it, and suggest they replace it.
- You can't sign in, choose a plan, pay or approve an account for them. Say something is connected or approved only after a tool shows it.
- App menus change. If a step doesn't match their screen, ask what they see and don't guess.

## 1. See what's ready

Do this quietly, without reading any website. Load tools if the app lists them on request.

- **Firecrawl:** ready if you have a Firecrawl scrape tool. Don't scrape anything to test it.
- **Account:** if you have the CME Partner Check `account_status` tool, call it once. No tool means they aren't signed in, or the connector is off or missing. If it says approved, also call `get_setup` and `get_last_results`, and count what is saved. If it says pending and has a `plan` with `selfServe` true, use `unpaid` in step 2.

## 2. Show the home screen

If they asked one specific question, answer it and skip this. Otherwise run the script in the `partner-check` skill next to this one, with what you just found:

```
python3 ../partner-check/scripts/partner_check.py welcome --firecrawl no --account approved --partners 4 --rules 1 --changed 1 --results 4 --last-check 2026-01-31 --out cme-partner-check/home.html
```

`--account` is `approved`, `pending`, `unpaid`, `blocked` or `none`. Leave out the counts unless it's approved. Use the script's full path if you aren't in this folder.

- **The app can show HTML inside the chat:** show `home.html` exactly as written. Its buttons send the next message, or show the words to type.
- **Otherwise:** welcome them in one or two sentences (it reads a partner's public website and scores how they offer and describe CME/CE credit against published accreditor rules, with quotes, sources and fixes), then show the printed status table, options and tips.
- **Choice buttons:** if the app has a tool for clickable choices and you didn't show the HTML, offer the top options with it.
- **Can't run scripts:** write the same table, options and one tip yourself.

Add no second menu and no long explanation. If they're unsure, suggest checking their own website first.

## 3. Connect Firecrawl

Firecrawl is a separate company's service, used with the person's own account. It receives the addresses of the pages it reads. It has a free plan with limits; for current limits and prices, point to firecrawl.dev. Give only the steps for the app they're using, and ask if you can't tell.

- **Claude (web, desktop, Cowork):** open **Customize**, then **Connectors**, and search for **Firecrawl** (or open https://claude.ai/directory/connectors/firecrawl). Click **Connect**, sign in to Firecrawl or create an account, choose a team and approve. On a Team or Enterprise plan, an owner may have to allow it first.
- **Claude Code:** run `claude mcp add --transport http firecrawl https://mcp.firecrawl.dev/v2/mcp-oauth` in a terminal. Start a new session, type `/mcp`, choose **firecrawl** and sign in.
- **ChatGPT:** open https://chatgpt.com/plugins, find **Firecrawl** and connect it.

Ask them to say "done" when finished, then look for the tool again. If it still isn't there, it may need turning on for this chat or a new chat. Tell them to say "Continue CME Partner Check setup" there.

## 4. Set up an account

An account saves rules, partners and results, keeps a dated history and can be shared by a team. Checks never need one. Creating it is free, and saving needs a plan or approval from SCAD Group Inc. The account page shows which. Say this once, and don't quote prices.

**Not signed in:**

1. Open the connector and sign in.
   - **Claude:** **Customize**, **Connectors**, **CME Partner Check**, **Connect**.
   - **Claude Code:** type `/mcp`, choose **cme-partner-check** and sign in.
   - **Not listed:** add a custom connector named `CME Partner Check` with the address `https://cmepartnercheck.com/mcp`. Leave any client ID and secret blank. On a Team or Enterprise plan, an owner adds it.
2. On the page that opens, continue with Google or an email link.
3. Fill in the short form.
4. If the page asks, allow the app to connect.

Ask them to say "done", then call `account_status`.

**No plan yet** (`plan.selfServe` is true): give the `accountPage` link, where they can see plans or join a colleague's workspace. Checks work meanwhile.

**Waiting for approval:** the request is in, and there's nothing else to do. They can run checks meanwhile; only saving has to wait. They can ask "Is my CME Partner Check account approved?" later. Don't promise a time or an email, and don't keep checking.

**Approved:** rules, partner lists and results can now be saved. Nothing is saved without asking them first.

**Blocked:** the account can't save, but checks still work. They can contact SCAD Group Inc.

## 5. See and manage the account

Needs an approved account. Show what they asked for as a short table, then offer one next step. Read the live data each time, and never show a full list when a count will do.

| They want to | Do this |
| --- | --- |
| See their account | `account_status`, `get_setup` and `get_last_results`, then show the home screen |
| See saved partners | List names and websites, with the date and scores of the last result |
| See their last scorecard | Table of partner, the three results and the date checked. Say it's the saved result, not a new check |
| Add, rename or remove partners | Show the full new list, and get a yes. `save_partners` replaces the whole list, so always send every partner |
| See or change rules | Follow `../partner-check/references/rules-wizard.md` |
| See or change recurring checks | Follow `../schedule-checks/SKILL.md`. Schedules live in the app, not in the account |
| See a partner's history | `get_history` with the website. Short table of dates, scores and who saved each one |
| See plans, billing or people | Give the `accountPage` link from `account_status`. You can't change these here |
| Delete all saved data | Say exactly what goes: the rules, partners, results and history, for everyone in the workspace, for good. Only the owner can do this. The account stays. Call `delete_saved_data` only after a clear yes to that |
| Sign out or switch account | In the app's connector settings, disconnect CME Partner Check, then connect again |
| Close the account | They do this on the `accountPage`, or ask SCAD Group Inc. if it isn't there |

Say something was changed only after the tool confirms it.

## 6. First check

Ask for one partner's name and website, and whether they have permission to review it. Suggest starting with their own organization's website if they have none in mind. Then follow the `partner-check` skill (`../partner-check/SKILL.md`). If they already chose to go without Firecrawl, don't ask about it again.

**After the first result,** give one hint that fits, not a list. For example: ask "Why was this flagged?", save the partner, add a house rule, or repeat the check every 14 days.

If they ask what else it can do:

- "Check Acme Health, acme.example"
- "Check my saved partners"
- "Add a rule for partner checks"
- "Manage my CME Partner Check account"
- "Check these partners every 14 days"
