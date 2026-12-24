# Repeat checks

A repeat check is a normal check compared with an earlier result.

**Find the earlier result**

1. Approved account: `get_last_results` returns it. Write the returned `result` to a file.
2. Otherwise use a `report.html` or `result.json` the person attached or that is in the working folder. Use the newest.
3. If there is none, say this run is the starting point, and compare next time.

**If the instructions say "every N days"**, find out who is due before reading any website:

```
python3 SCRIPT due --every N --previous EARLIER --out due.json partners.json
```

Leave out `--previous` if there is no earlier result. If nothing is due, answer with one line such as "Nothing is due today. Next check: Acme Health on 2026-02-14." and stop. Otherwise check only the partners in `due.json`. If you can't run scripts, count the days from each partner's `checkedAt` yourself.

**Use the same rules as last time** unless the instructions or the person say otherwise. The earlier result's `ruleBoards` says which. If the rules differ, or the earlier report used the scoring from before version 1.1, the report says scores aren't compared. Also reuse the accredited provider and credit types from last time (`about` in `result.json`, or `get_setup`). What a person confirmed or dismissed last time still stands for the same words.

**Check and compare.** Re-read every page that had a finding last time, because a finding counts as fixed only when its page was read again. Pass the earlier file as `--previous` to `report`.

**Answer** as in step 6 of the main skill, starting with what changed: new, then fixed, then not re-checked. If nothing changed, say that in one line, show the scorecard, and stop. Don't list old findings again; the full report has them.

With an approved account, save the new results with `save_results`, using the contents of `RUN/saved.json`. If saving fails, say so, because the next run would compare with older results.
