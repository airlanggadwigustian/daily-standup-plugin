# daily-standup

A [Claude Code](https://code.claude.com/docs/en/overview) plugin that writes your **daily standup** from what you actually did on the **previous working day**: your own git commits and your Jira activity.

Ask *"what did I work on yesterday?"* and get this, ready to paste:

```text
**Update Thu 11 Dec**
- [ABC-5239] Update unit test SearchSalesModal for activeOnly filter → Done
- [ABC-5423] Sales: disable Supervisor field when editing level "Sales" → MR
- [ABC-5049] District & Sub-District: fix value for inactive parent
```

## How it works

1. **Picks the day**: yesterday on Tuesday–Friday, last Friday on Monday (weekend commits are included if there are any). You can pass another date.
2. **Reads git**: commits authored by **your email only**, across all branches of the repos you list. Merges, snapshot/AI-checkpoint commits, and duplicate amends/cherry-picks are skipped.
3. **Reads Jira** (optional): tickets you updated or moved that day, with the status change.
4. **Merges** commits and Jira activity into **one bullet per ticket**, finished items first.
5. **Shows** the result in the chat. It never posts to Slack, Teams, or anywhere else unless you explicitly ask.

Nothing is invented. If there is no activity, it says so and asks whether you want to add meetings or reviews by hand.

## Requirements

- [Claude Code](https://code.claude.com/docs/en/quickstart) installed and signed in
- `git` and local clones of your repositories
- Optional: Jira access for Claude (Atlassian connector recommended, or a Jira CLI)

## Installation

### Option A – install from this repository (recommended)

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

### Option B – try it without installing

```bash
git clone https://github.com/airlanggadwigustian/daily-standup-plugin.git
claude --plugin-dir ./daily-standup-plugin
```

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
| `/daily-standup:standup` | Previous working day (Monday → Friday) |
| `/daily-standup:standup 2026-12-09` | A specific date |
| `/daily-standup:standup jumat` | Last Friday (natural language works) |
| `/daily-standup:standup full` | Also adds **Today** (from your active sprint) and **Blockers** |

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
│   ├── marketplace.json   # lets people install from this repo
│   └── icon.png
└── skills/
    └── standup/
        ├── SKILL.md       # the workflow Claude follows
        └── references/
            ├── git.md     # one-day git queries
            ├── jira.md    # one-day JQL
            └── setup.md   # CLAUDE.md settings block
```

## See also

- [perf-checkin](https://github.com/airlanggadwigustian/perf-checkin-plugin): draft your yearly performance check-in from the same sources.

## License

[MIT](LICENSE) © 2026 Airlangga Dwi Gustian
