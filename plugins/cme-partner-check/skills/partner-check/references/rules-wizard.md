# Rule wizard

Works as plain chat questions. If the app can show choices to click, use that for the choices. Ask one question at a time and skip anything the person already answered. Never save before they say yes.

## Add a rule

1. **What should I catch?** Turn the answer into a short title and one clear sentence that starts "The passage ...".
2. **Exact words, or meaning?** Offer: "Specific words or phrases" or "The meaning, however it's worded". Suggest one. Exact words count toward the score when they're found. Meaning is judged by Claude, so it shows as "Needs review" until a person agrees.
3. **Give me one example that breaks it, and one that's fine.** If they're stuck, suggest a pair and ask them to correct it. The fine example should be close to the line.
4. **How serious is it?** Critical (40 points), High (20) or Medium (10).
5. **What should the partner do instead?** Suggest a fix.

Decide the area yourself: `messaging` for how credit is worded, `offer` for how CME is provided. Write the rule:

```json
{"id": "MY-01", "title": "...", "area": "messaging", "severity": "high", "check": "words", "words": ["exact phrase"], "test": "The passage ...", "fix": "...", "bad": ["..."], "good": ["..."]}
```

`check` is `words` (exact phrases, needs `words`) or `judge` (meaning). Passages about credit or rewards are always reviewed. If a `judge` rule is about something else, such as a product name, also give it `words`: passages with those words are then reviewed too, but the words alone never count as a problem. Use the next free number after `MY-`.

**Test it before saving:** `python3 SCRIPT test-rule rule.json`. For a `judge` rule, the script lists the examples without their answers. Decide each one from the rule's sentence alone, then compare. If any is wrong, say which, suggest clearer wording and test again.

Show the finished rule and the test result in a few lines, then ask: "Save this rule?"

## Change a rule

1. Show the list with `python3 SCRIPT rules [--custom FILE]`, or go straight to the rule they named. Details: `rules --id AC-01`.
2. Ask what to do: change the wording, change how serious it is, turn it off or on, or reset it to the standard version.
3. Show **Before** and **After**. For a standard rule, say that this changes only their copy and that reports will mark it "Changed by you". For a critical standard rule being turned off, also say what will no longer be caught.
4. Ask: "Save this change?"

Standard rules can change only `title`, `test`, `fix`, `severity` and `enabled`. Their own rules can change in any field or be deleted. Test any new wording as above.

## Saving

Keep everything in one file, passed as `--custom` to `passages` and `report`:

```json
{"rules": [ ...their own rules... ], "changes": {"AM-01": {"severity": "high"}, "AP-02": {"enabled": false}}}
```

Resetting a standard rule means removing it from `changes`.

- **Approved account:** save with `save_rule`, `change_rule` or `delete_rule`, then confirm what the tool returned.
- **No account or pending:** the file works for this chat. Say so, offer the file to keep and attach next time, and mention once that an account saves rules between chats.
