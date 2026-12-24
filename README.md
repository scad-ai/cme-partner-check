# CME Partner Check

Give it a partner's name and website, or a list of up to 10. It reads their public pages and returns the evidence for each finding, then a scorecard. A free plugin by SCAD Group Inc.

[Website](https://cmepartnercheck.com) | [Sample report](https://cmepartnercheck.com/sample) | [The rules it uses](https://cmepartnercheck.com/rules)

## Install

Built for Claude, and it also installs in other AI tools. This GitHub repository is the only place it's published, and updates come from here.

| Tool | How to add it |
| --- | --- |
| Claude (web, desktop, Cowork) | On the [Plugins page](https://claude.ai/customize/plugins), select **Add**, then **Add marketplace**, enter `scad-ai/cme-partner-check`, and add CME Partner Check |
| Claude Code | `claude plugin install cme-partner-check --marketplace scad-ai/cme-partner-check` |
| ChatGPT Business, Enterprise or Edu | A workspace admin opens **Admin**, then **Plugins**, selects **Add**, then **Import marketplace**, and enters `https://github.com/scad-ai/cme-partner-check` |
| Codex | `codex plugin marketplace add scad-ai/cme-partner-check && codex plugin add cme-partner-check@scad-group` |
| Gemini CLI | `gemini extensions install https://github.com/scad-ai/cme-partner-check` |
| GitHub Copilot CLI | `copilot plugin marketplace add scad-ai/cme-partner-check && copilot plugin install cme-partner-check@scad-group` |
| VS Code with Copilot | Run **Chat: Install Plugin from Source** from the Command Palette and enter `https://github.com/scad-ai/cme-partner-check` |

If a command isn't recognized, update the tool first. On a work plan, an owner or admin may have to allow plugins. Results can differ between AI tools, so review every finding.

Then say "Get started with CME Partner Check".

## What it assesses

- **Eligibility:** signs that the partner makes, sells or markets healthcare products. This starts a human review and is never a ruling.
- **Messaging:** how CME/CE credit is worded.
- **How CME is offered:** the accredited provider, required statements, joint providers, rewards and product promotion.

The standard rules come from ACCME, Joint Accreditation, AMA PRA, ANCC, ACPE, ADA CERP, AAFP, AAPA, AANP, ASWB ACE, NBCC, COPE, CDR, AGD PACE, ASHA, BOC and MOC documents. Each finding shows the source's own words, where to find them, and a link.

## How to read a finding

- **Confirmed:** an exact text check found it, or a named person agreed.
- **Needs review:** The AI app judged it, and a person hasn't decided yet.

Neither is a ruling. Severity and points are set by SCAD Group Inc., not by the accreditor, and only confirmed findings lower a score. No accreditor has reviewed or endorsed these checks. Ask "Which rules did you use?" or "Why is this high?" at any time. All the rules are at https://cmepartnercheck.com/rules.

## Try it

- "Get started with CME Partner Check" for a home screen with your setup, options and tips
- "Manage my CME Partner Check account"
- "Check Acme Health, acme.example"
- "Check these partners" followed by a list of names and websites
- "Add a rule for partner checks"
- "Compare with last week's partner report"
- "Check these partners every 14 days"

Before each check, you confirm the partners, say who the accredited provider is if you know, and choose which rules to use: all of them, or only the boards you pick.

## Setup

Say "Get started with CME Partner Check" and it guides you through both optional steps.

It works without an account. For the fullest results, connect your own Firecrawl connector. Without it, the report is marked "Limited check", because pages that need a browser to load may be missed.

An optional account saves your own rules, partner list and past results between chats, keeps a dated history and lets a team share them. Checks are free and never need it. Saving needs a paid plan or approval from SCAD Group Inc.

Recurring checks use your app's own scheduled tasks and show what changed since the last one. They work best with an active account.

## Keeping the rules up to date

When a check starts, the plugin asks https://cmepartnercheck.com for standard rules published since its own. It sends only the date of the rules it has, never a partner, website or finding, and needs no account. What comes back is reference data: rule wording, severity and sources. It is checked against a list before use and can't change how the plugin works. If the service can't be reached, the check uses the built-in rules and the report says so.

## Data and permission

Only check websites you have permission to review. The plugin reads public pages on the websites you list and nothing behind a login. If you connect Firecrawl, it receives the page addresses. Page text stays in your chat and working folder. If you use an account, it stores your rules, partner list, a record of changes and past findings, including short quotes and page links. People you invite to your workspace can see them.

A person should review every finding before acting on it. This is not legal advice.

## Privacy, terms and license

[Privacy](https://cmepartnercheck.com/privacy) and [Terms](https://cmepartnercheck.com/terms) cover the plugin, website and accounts. The plugin is free to use. SCAD Group Inc. keeps all other rights: see [LICENSE](LICENSE). For help, go to https://cmepartnercheck.com/support.
