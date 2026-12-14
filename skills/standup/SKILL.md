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

- Use only data you fetched in this session from git and Jira. Never copy the sample output from this plugin's README or from these instructions; the ticket keys there are fake.
- If you cannot read the git history or reach Jira, stop and say exactly what is missing (no repository path, git not available, no Jira access, no author email). Do not produce a standup without data.
- Before writing, state the date you used for Yesterday, its weekday, and the sources, for example "Fri 11 Dec 2026, 3 commits in one repository, 2 Jira updates".
- Only read. Do not commit, push, change tickets, or post the standup anywhere unless the user asks for that exact action.

**Options the user may give**

- A date (for example 2026-12-11, "kemarin", "jumat") overrides the default day.
- "full" or "lengkap" also adds a Blockers section (see the end).
- "yesterday" or "kemarin aja" outputs only the Yesterday part.

## 1. Pick the day

Use the user's local time zone.

- Tuesday to Friday: yesterday.
- Monday: last Friday. If the user has commits on Saturday or Sunday, include them too and label them with the date.
- If that day was a public holiday or has no activity, go back to the last day that has activity and say which date you used.

## 2. Know who and where

First check what the user has already told you in this project, such as saved notes or remembered preferences with a "Daily standup" section. Otherwise ask once for:

- the git author email or emails they commit with
- the repositories to read (default: the current folder)
- the Jira site and project keys, if Jira is available
- the output language (for example English, Bahasa Indonesia, or Indonesian with English tech terms)

Offer to remember the answers so the next run needs no questions. See [references/setup.md](references/setup.md).

## 3. Collect

### Git, per repository

Follow [references/git.md](references/git.md). In short: list the user's own non-merge commits on all branches for that one day, with time, branch names, and subject.

- Skip merge commits, snapshot or checkpoint commits, and commits that only touch lockfiles, test reports, or generated files.
- Collapse amends and cherry-picks: the same subject counts once.
- Take the ticket key from the subject or branch name, for example the ABC-123 part.

### Jira, if available

Follow [references/jira.md](references/jira.md). Find tickets the user updated, moved, or created that day, and record each status change, such as In Progress to Done.

### Today: open and in-progress tickets

Also from [references/jira.md](references/jira.md): tickets assigned to the user that are To Do, Open, or In Progress, excluding Blocked and On Hold.

- If the project uses sprints, limit to the active sprint; if that returns nothing, drop the sprint limit.
- In Progress first, then To Do. Show the status, and the priority when it is High or above.
- Show at most 10 and say how many more there are.
- Leave out tickets that were finished yesterday.
- Without Jira access, use the user's local branches with unmerged commits as a hint, and say it is a hint.

## 4. Merge and write

- One bullet per ticket. Combine its commits and its Jira status change into one line.
- Work without a ticket key gets its own bullet, described from the commit subject.
- Order: finished items first (Done or merged), then in progress.
- Keep each bullet to one line, in plain words.
- Use the user's language. Keep ticket keys and component names exactly as written.

Format:

```text
Daily <today, e.g. Mon 14 Dec>

Yesterday (<day, e.g. Fri 11 Dec>)
- [ABC-123] <what was done> → <status or "MR">
- [ABC-130] <what was done>
- <work without ticket>

Today
- [ABC-140] <summary> (In Progress)
- [ABC-145] <summary> (To Do, High)
```

Translate the section titles to the user's language (for example "Kemarin" and "Hari ini").

Show it in the chat, ready to copy.

If there is no activity at all, say so and ask whether the user worked on something outside git and Jira (meetings, reviews, support) to add by hand.

## 5. Optional: full

Only when the user asks for "full" or "lengkap", add:

- **Blockers**: tickets assigned to the user in Blocked or On Hold status. Otherwise write "[fill in if any]".
