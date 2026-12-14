# daily-standup

A [Claude Code](https://code.claude.com/docs/en/overview) plugin that writes your **daily standup**:

- **Yesterday**: what you actually did on the **previous working day**, from your own git commits and Jira activity.
- **Today**: what is on your plate, from your **open and in-progress** Jira tickets.

Ask *"bikin daily dong"* or *"what did I work on yesterday?"* and get something like this (sample format, fake tickets), ready to paste:

```text
**Daily Mon 14 Dec**

**Yesterday (Fri 11 Dec)**
- [ABC-5239] Update ... → Done
- [ABC-5240] Edit ... → MR
- [ABC-5241] Create ...

**Today**
- [ABC-5242] Update ... (In Progress)
- [ABC-5243] Create ... (To Do)
```

## How it works

1. **Picks the day**: yesterday on Tuesday–Friday, last Friday on Monday (weekend commits are included if there are any). You can pass another date.
2. **Reads git**: commits authored by **your email only**, across all branches of the repos you list. Merges, snapshot/AI-checkpoint commits, and duplicate amends/cherry-picks are skipped.
3. **Reads Jira** (optional): tickets you updated or moved that day, with the status change.
4. **Merges** commits and Jira activity into **one bullet per ticket**, finished items first.
5. **Lists today's work**: your Jira tickets in To Do / Open and In Progress (active sprint if you use sprints), In Progress first, up to 10. Tickets you finished yesterday are left out.
6. **Shows** the result in the chat. It never posts to Slack, Teams, or anywhere else unless you explicitly ask.

Nothing is invented. If there is no activity, it says so and asks whether you want to add meetings or reviews by hand.

## What this plugin runs and sends

This plugin contains only instructions (a skill). It has no hooks, no MCP server, no scripts, and no network calls of its own. When you run it, Claude Code uses the tools you already have:

- **git (local, read-only):** `git log`, `git show`, and optionally `git fetch` (only if you agree) in the repositories you name. Nothing is committed or pushed.
- **Jira (read-only):** searches through the Jira access you already connected (for example the Atlassian connector), only for your own tickets on the chosen day and your open tickets.
- **Your settings:** reads a "Daily standup" block in `CLAUDE.md` if you created one. With your permission, it can write that block for you.

The standup is shown only in your Claude session. The plugin does not post to Slack, Teams, email, or any other service, does not store your data, and does not send data to any server other than the git and Jira services you already use.

## Requirements

- [Claude Code](https://code.claude.com/docs/en/quickstart) installed and signed in
- `git` and local clones of your repositories
- Jira access for Claude for the **Today** part and status changes (Atlassian connector recommended, or a Jira CLI). Without Jira, you still get **Yesterday** from git.

## Installation

### Install from this repository

In your terminal:

```bash
claude plugin marketplace add airlanggadwigustian/daily-standup-plugin
claude plugin install daily-standup@airlangga-standup
```

Or, inside a Claude Code session:

```text
/plugin install daily-standup --marketplace airlanggadwigustian/daily-standup-plugin
```

Restart Claude Code (or run `/reload-plugins`).

Check that it is installed:

```bash
claude plugin list
```

You should see `daily-standup@airlangga-standup` with `✔ loaded`.

### Update / uninstall

```bash
claude plugin update daily-standup@airlangga-standup
claude plugin uninstall daily-standup@airlangga-standup
```

## Usage

Open Claude Code in your project folder (or any folder) and either just ask:

> What did I work on yesterday?
>
> Bikin update daily dong

or run the command:

```text
/daily-standup:standup
```

### Options

| Command | Result |
|---|---|
| `/daily-standup:standup` | Yesterday (previous working day; Monday → Friday) + Today (open / in-progress tickets) |
| `/daily-standup:standup 2026-12-09` | Use a specific date for the Yesterday part |
| `/daily-standup:standup jumat` | Natural language works too |
| `/daily-standup:standup kemarin aja` | Only the Yesterday part |
| `/daily-standup:standup full` | Also adds **Blockers** (tickets in Blocked / On Hold) |

## First-time setup (optional, recommended)

On the first run, Claude asks for your git email(s), repository paths, Jira projects, and language. To skip these questions every day, save them in `CLAUDE.md` in the folder where you run Claude Code, or in `~/.claude/CLAUDE.md` for all folders:

```markdown
## Daily standup

- Git author emails: me@company.com, me@gmail.com
- Repositories:
  - C:\Project\client-a\web-admin
  - C:\Project\client-b\mobile-app
- Jira: mycompany.atlassian.net, projects ABC, XYZ
- Language: Indonesian with English tech terms
- Post to: copy only (do not send)
```

Claude can write this block for you after the first run.

## Tips

- Commit with the ticket key in the message or branch (`[ABC-123] ...`, `ABC-123-fix-login`). That is how commits and Jira tickets are matched.
- Run it before standup, read it for 10 seconds, then paste.
- Work outside git/Jira (meetings, code review, support) is not visible to the plugin. Add it by hand.

## Project structure

```
daily-standup-plugin/
├── .claude-plugin/
│   ├── plugin.json        # plugin manifest
│   └── marketplace.json   # lets people install from this repo
└── skills/
    └── standup/
        ├── SKILL.md       # the workflow Claude follows
        └── references/
            ├── git.md     # one-day git queries
            ├── jira.md    # one-day JQL + today's open tickets
            └── setup.md   # CLAUDE.md settings block
```

## See also

- [perf-checkin](https://github.com/airlanggadwigustian/perf-checkin-plugin): draft your yearly performance check-in from the same sources.

## License

[MIT](LICENSE) © 2026 Airlangga Dwi Gustian
