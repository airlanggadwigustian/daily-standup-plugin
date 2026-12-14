# Reading one day of git history

Work in each repository the user named. Use the day chosen in step 1, from 00:00 to 24:00 local time.

## What to list

- Commits on **all branches**, not only the current one.
- Only commits whose **author email** matches the user's email or emails. Names differ between machines, emails do not.
- Leave out merge commits.
- For each commit keep: short hash, time, branch names that point at it, and subject.

## When the subject is unclear

Look at the list of files the commit changed and describe the work from that (for example "Sales form: validation and unit test").

## What to skip

- Root commits and commits that touch hundreds of files at once (snapshots, AI agent checkpoints).
- Commits that only change lockfiles, coverage output, test reports, or generated code.
- Duplicates from amends or cherry-picks: keep one per subject.

## Ticket keys

Take the key from the subject or the branch name. A key is uppercase letters and digits, a hyphen, then digits, for example ABC-123. A commit may mention more than one key.

## Several repositories

Repeat the same steps per repository and put the repository name in brackets only when the user works on more than one.

## Fetching

Fetching from the remote is optional. Do it only if the user agrees, and never pull, merge, commit, or push.
