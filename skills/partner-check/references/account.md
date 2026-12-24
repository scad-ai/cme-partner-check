# Account

An account is optional. It saves the person's own rules, partner list and past results between chats, keeps a dated history, and lets a team share them. Checks, scores, reports and the latest standard rules never need one.

**Tools, when the connector is available:** `account_status`, `get_setup`, `save_rule`, `change_rule`, `delete_rule`, `save_partners`, `save_results`, `get_last_results`, `get_history`, `delete_saved_data`. Some may be missing on an older connection. Work with what is there.

- **No account tools:** say that saving isn't connected in this chat, and offer to set it up with step 4 of `../../get-started/SKILL.md`. Otherwise offer the rules file and the report to keep and attach next time.
- **Not signed in:** the app shows its own sign-in for the CME Partner Check connector. They sign in and request access there.
- **Pending:** read the tool's `message` and `plan`.
  - `plan.state` is `none` and `plan.selfServe` is true: saving needs a paid plan. Say so once, in one line, with the `accountPage` link. Never quote a price; the page has it.
  - `plan.state` is `ended`: saved work can be read and deleted, but nothing new can be saved.
  - Otherwise: SCAD Group Inc. approves the account by hand. Say it's waiting.

  Then carry on without saving. Don't check again and again, and never hold back a check or a finding because there is no plan.
- **Blocked:** say the account can't save, and carry on.
- **Error or no answer:** try once more, then carry on without saving and say so.

**Shared workspaces:** if `workspace.people` is more than 1, say that a change to partners or rules affects everyone in the workspace. Only its owner can delete all data. People and billing are managed at `accountPage`, not here.

**Saved partners:** with `save_partners`, include `provider`, `accreditor`, `credits` and `nameInStatement` when the person gave them, so nobody is asked again.

**History:** for “show the history for Acme”, call `get_history` with the website and show a short table of dates, scores and who saved each check. The full record downloads from `accountPage`.

Ask before saving a partner list or results for the first time in a chat. In a scheduled run, save if its instructions say to. After saving, confirm in one line what was saved. Never say something was saved unless the tool said so.
