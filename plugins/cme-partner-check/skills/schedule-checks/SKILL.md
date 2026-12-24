---
name: schedule-checks
description: Sets up, changes or stops recurring CME Partner Check runs on a schedule, such as every 3, 7, 14 or 30 days, each returning a simple scorecard of what changed. Use when someone wants to schedule, repeat, automate or monitor partner checks every so many days, weekly or monthly, or asks about their existing partner check schedule. For a single check now, use partner-check.
---

# Schedule partner checks

Set up a check that runs by itself every few days and reports what changed. Ask one thing at a time and keep each message short.

## 1. Agree on the plan

You need these things. Take what they already said and ask for the rest together:

- **Partners:** names and websites, up to 10 for each schedule. With an approved account, offer their saved list from `get_setup`.
- **How often:** any number of days. Suggest 7 if they're unsure. Partner websites rarely change daily.
- **Time of day** and time zone.
- **Which rules:** all rules (recommended), or the boards they pick. Every run uses the same choice.
- **Accredited provider and credit types** for each partner, if they know them.
- **Permission** to review these websites on a repeating basis.

## 2. Check that it can compare

Each run needs the last result.

- **Approved account:** best choice. It works in any app and with the computer off. The scheduled task needs the CME Partner Check connector.
- **No approved account:** reports must be kept in a folder the task can open, which usually means the computer must be on. Offer to set up an account with step 4 of `../get-started/SKILL.md`. With neither, runs still work but can't show what changed. Say so before scheduling.

## 3. Create the task

Apps usually offer daily or weekly, not "every N days". So the app wakes the task, and the check decides who is due:

| They want | Set the app to | What happens |
| --- | --- | --- |
| Every day | Daily | Checks each time |
| Every 7 days | Weekly | Checks each time |
| 14, 21, 28 days | Weekly | On other weeks it answers "Nothing is due" and stops |
| Any other number | Daily | On other days it answers "Nothing is due" and stops |

"Monthly" means 28 days, or 30 if they prefer. If the extra "Nothing is due" runs would bother them, suggest a number that fits weekly. Any number that isn't 1 or 7 needs an earlier result to count from, so it needs an approved account or a folder.

Write the task so it works with nobody there:

> Use CME Partner Check to run the repeat partner check, every [N] days, for: [names and websites, with each one's accredited provider and credit types if known]. The user confirmed permission for repeat reviews of these websites on [date]. Rules: [all rules, including my own / only these boards]. Don't ask questions. First check who is due, and stop with one line if nobody is. Use Firecrawl if it's connected, otherwise do a limited check. Compare with the last saved results [in the account / in FOLDER], save the new ones, and start with what changed. Don't send this to anyone.

Show the partners, the rules, how often, the time and the task text. When they agree, create it:

- **You have a tool for scheduled tasks:** use it, then confirm the name, how often it runs and the next run from what the tool returned. Tell them if that tool's schedules expire or run only while the app is open.
- **You don't:** say so, and give the text to paste. In Claude: **Scheduled**, then **New task**. In ChatGPT: **Scheduled**, then **New task**; not every ChatGPT plan can use this plugin in a task. In Claude Code, suggest creating it in the Claude app, because schedules inside a session stop when it closes.

Never say it's scheduled unless a tool confirmed it.

## 4. Make sure the first run works

- Offer one check now. It proves the setup and becomes the starting point.
- The Firecrawl and CME Partner Check tools must be allowed to run without asking, or a run may stop and wait.
- Scheduled runs use their plan's allowance and Firecrawl credits.

## Change or stop

Use the app's scheduled task tool, or send them to its **Scheduled** page to edit, pause or delete the task. To change how often, update both the app's setting and the number of days in the text. Confirm only what the tool shows. Stopping a schedule doesn't delete saved results.
