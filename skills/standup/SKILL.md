---
name: standup
description: Write the user's daily standup - what they did on the previous working day (Monday covers Friday) from their own git commits and Jira activity, plus what to do today from their open and in-progress Jira tickets - ready to paste into a standup channel.
when_to_use: User asks for their daily standup, daily update, "what did I do yesterday", "what should I do today", laporan harian, or update daily.
argument-hint: "[date, e.g. 2026-12-11] [full]"
---

# Daily Standup

Write the user's standup in two parts:

- **Yesterday**: the previous working day only. Every bullet comes from a commit the user authored or Jira activity by the user on that day.
- **Today**: the user's Jira tickets that are open or in progress.

Never invent work.

**Hard rules**

- Use only data you fetched in this session from git and Jira. Never copy the sample output from this plugin's README or from these instructions; the ticket keys there (`ABC-…`, `DEMO-…`) are fake.
- If you cannot run git or reach Jira, stop and say exactly what is missing (no repo path, git not found, no Jira connector, no email). Do not produce a standup without data.
- Before writing, state the date you used for Yesterday, its weekday, and the sources: e.g. "Fri 11 Dec 2026 · 3 commits in avantrade-fe-admin · 2 Jira updates".

Arguments: `$ARGUMENTS`

- A date (`2026-12-11`, `kemarin`, `jumat`) overrides the default day.
- `full` / `lengkap` also adds a "Blockers" section (see the end).
- `yesterday` / `kemarin aja` outputs only the Yesterday part.

## 1. Pick the day

Use the user's local time zone.

- Tuesday–Friday → yesterday.
- Monday → last Friday. If the user has commits on Saturday or Sunday, include them too and label them with the date.
- If yesterday was a public holiday or has no activity, go back to the last day that has activity and say which date you used.

## 2. Know who and where

Check the project's `CLAUDE.md` or the user's memory for a "Daily standup" section first. Otherwise ask once for:

- git author email(s)
- repository paths (default: the current directory)
- Jira site and project keys, if Jira is available
- output language (e.g. English, Bahasa Indonesia, or Indonesian with English tech terms)

Offer to save the answers to `CLAUDE.md` so the next run needs no questions. Example block in [references/setup.md](references/setup.md).

## 3. Collect

### Git (per repo)

See [references/git.md](references/git.md). In short:

```bash
git fetch --all --quiet   # optional, only if the user agrees
git log --all --no-merges --author="<email>" \
  --since="<day> 00:00" --until="<day+1> 00:00" \
  --format='%h|%ad|%s' --date=format:'%H:%M'
```

- Skip merge commits, snapshot/checkpoint commits, and commits that only touch lockfiles, test reports, or generated files.
- Collapse amends and cherry-picks: same subject = one item.
- Pull the ticket key from the subject or branch name (`[ABC-123]`, `ABC-123-...`).

### Jira (if available)

See [references/jira.md](references/jira.md). Look for tickets the user moved, commented on, or created that day:

```text
issuekey in updatedBy(currentUser(), "<day>", "<day+1>")
status CHANGED BY currentUser() DURING ("<day>", "<day+1>")
```

Record the status change (`In Progress → Done`, `→ Ready for Test`, ...).

### Today: open and in-progress tickets

Tickets assigned to the user that are not done:

```text
assignee = currentUser() AND statusCategory in ("To Do", "In Progress")
  AND status not in ("Blocked", "On Hold")
ORDER BY statusCategory DESC, priority DESC, updated DESC
```

- If the project uses sprints, add `AND sprint in openSprints()`. If that returns nothing, drop it.
- In Progress first, then To Do / Open. Show the status and priority if it is High or above.
- Limit to the 10 most relevant; mention how many more there are.
- Tickets already finished yesterday must not appear here.
- Without Jira access, use the user's local branches with unmerged commits as a hint and say it is a hint.

## 4. Merge and write

- One bullet per ticket. Combine its commits and its Jira status change into one line.
- Work without a ticket key gets its own bullet, described from the commit subject.
- Order: finished items first (Done/merged), then in progress.
- Keep each bullet to one line, plain words, no file paths unless they help.
- Use the user's language. Keep ticket keys and component names exactly as written.

Format:

```text
**Daily <today, e.g. Mon 14 Dec>**

**Yesterday (<day, e.g. Fri 11 Dec>)**
- [ABC-123] <what was done> → <status or "MR">
- [ABC-130] <what was done>
- <work without ticket>

**Today**
- [ABC-140] <summary> (In Progress)
- [ABC-145] <summary> (To Do, High)
```

Translate the section titles to the user's language (e.g. "Kemarin" / "Hari ini").

Show it in the chat, ready to copy. Do not post it anywhere unless the user explicitly asks for that exact action.

If there is no activity at all, say so and ask whether the user worked on something outside git/Jira (meetings, review, support) to add by hand.

## 5. Optional: `full`

Only when the argument is `full` / `lengkap`, add:

- **Blockers**: tickets assigned to the user in Blocked / On Hold status. Otherwise write `[fill in if any]`.
