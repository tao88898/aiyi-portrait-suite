# SYNC.md — how to sync future learning to the repo

## After each learning round

1. Add a dated entry to references/learning-log.md: date, round number, item, source, what was learned, what changed, root-cause label A-E if a failure was logged.
2. Update references/heel-anatomy.md and references/prompt-templates.md only with details verified from at least two real sources or photos. Single-source items stay flagged in the log, never promoted.
3. If a new gap appears, add it to references/learning-queue.md with a queue number (next after Q30). Do not hunt a gap without a queue entry; do not re-hunt a closed gap without a new source type.
4. If a number or rule changed, update NUMBERS.md in the same sync, with source and date, and flag conflicts instead of hiding them.
5. If the master prompt changed, update MASTER-PROMPT.txt in the same sync, copy-paste ready, and note the change in the log.
6. If a new failure appeared, add it to FAILURES.md with a label, date, cause and fix.
7. Update INDEX.md if a file was added or renamed. Update VERSION.md: new date, new snapshot scope, new total file count.
8. Commit and push the whole folder intact. Do not split, rewrite or clean the batch files; the messy process is part of the record.

## After each daily autonomous learning run

1. Do steps 1-7 above for that day's run, in one sync, the same day.
2. The daily run is supplementary learning only; it does not replace a round sync.
3. Record the daily run's date and what it covered in references/learning-log.md, even if it found nothing new; "no new verified detail" is a valid log entry.

## Re-count rule (user, 2026-12-03)

- Total files in the local folder must equal total files visible in the GitHub repo — no loss, no change to the subdivision rules.
- Re-count method: list local files by directory, list remote files via GitHub contents API at the head commit, compare git blob SHA + size per path. Last full re-count: 2026-12-03 00:07 CST — local 94 = remote 94, all 94 SHA identical, 0 diffs, 0 images/videos.

## Safety on every sync

- No passwords, UUIDs, subscription links, emails, account names, tokens, or node deployment content. High heels only.
- No original user photos and no 7 heel-reference photos. Describe them in text only.
- Check every new file for those items before pushing.
