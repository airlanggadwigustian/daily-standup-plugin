# daily-standup

A Claude Code plugin that writes your **daily standup**:

- **Yesterday**: what you actually did on the **previous working day**, from your own git commits and Jira activity.
- **Today**: what is on your plate, from your **open and in-progress** Jira tickets.

Ask *"bikin daily dong"* or *"what did I work on yesterday?"* and get something like this (sample format, fake tickets), ready to paste:

```text
Daily Mon 14 Dec

Yesterday (Fri 11 Dec)
- [ABC-5239] Update ... → Done
- [ABC-5240] Edit ... → MR
- [ABC-5241] Create ...

Today
- [ABC-5242] Update ... (In Progress)
- [ABC-5243] Create ... (To Do)
```

## How it works

1. **Picks the day**: yesterday on Tuesday to Friday, last Friday on Monday (weekend commits are included if there are any). You can ask for another date.
2. **Reads your git history**: only commits authored with **your email**, across all branches of the repositories you name. Merges, snapshot or AI checkpoint commits, and duplicate amends or cherry-picks are skipped.
3. **Reads Jira** (optional): tickets you updated or moved that day, with the status change.
4. **Merges** commits and Jira activity into **one bullet per ticket**, finished items first.
5. **Lists today's work**: your Jira tickets in To Do, Open, or In Progress (active sprint if you use sprints), In Progress first, up to 10. Tickets you finished yesterday are left out.
6. **Shows** the result in the chat.

Nothing is invented. If there is no activity, it says so and asks whether you want to add meetings or reviews by hand.

## Privacy

This plugin contains only instructions (one skill). It has no hooks, no MCP server, no scripts, and no network calls of its own. When you use it, Claude works with access you already have:

- **Git, read only:** reads the history of the local repositories you name. It never commits, pushes, or changes files. Fetching from the remote happens only if you agree.
- **Jira, read only:** searches your own tickets through the Jira access you already connected.
- **Your settings:** uses the "Daily standup" note you asked Claude to remember, if any, and saves that note only with your permission.

The standup is shown only in your Claude session. The plugin does not post to Slack, Teams, email, or any other service, does not store your data, and does not send data anywhere other than the git and Jira services you already use.

## Requirements

- Claude Code
- Git and local copies of your repositories
- For the Today part and Jira status changes: Jira access for Claude, for example the Atlassian connector. Without Jira you still get the Yesterday part from git.

## Installation

Add **Daily Standup** from the Claude plugin directory, or add this GitHub repository as a plugin marketplace in Claude Code and install the plugin from it. After installing, start a new Claude Code session.

## Usage

Open Claude Code in your project folder and just ask:

> What did I work on yesterday?
>
> Bikin update daily dong

You can also add:

| Add to your request | Result |
|---|---|
| nothing | Yesterday (previous working day; Monday covers Friday) plus Today |
| a date, for example 2026-12-09 or "jumat" | Use that day for the Yesterday part |
| "kemarin aja" or "yesterday only" | Only the Yesterday part |
| "full" or "lengkap" | Also adds Blockers (tickets in Blocked or On Hold) |

## First-time setup

On the first run, Claude asks for your git email or emails, the repositories to read, your Jira projects, and the language. At the end it offers to remember them as a short "Daily standup" note, so you are not asked again. You can also tell Claude directly, for example:

> Remember for my daily standup: my work git email, repos web-admin and mobile-app, Jira projects ABC and XYZ, Indonesian with English tech terms.

## Tips

- Put the ticket key in the commit message or branch name, for example "[ABC-123] fix login" or a branch named ABC-123-fix-login. That is how commits and Jira tickets are matched.
- Run it before standup, read it for 10 seconds, then paste.
- Work outside git and Jira (meetings, code review, support) is not visible to the plugin. Add it by hand.

## See also

- perf-checkin: draft your yearly performance check-in from the same sources, by the same author.

## License

MIT, see the LICENSE file. © 2026 Airlangga Dwi Gustian
