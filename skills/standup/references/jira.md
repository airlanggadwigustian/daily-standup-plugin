# Jira recipes for one day

Use the Atlassian connector (`searchJiraIssuesUsingJql`), a Jira CLI, or the Jira search page. Dates are `"YYYY-MM-DD"`; the second date is exclusive.

## Anything I touched that day

```text
issuekey in updatedBy(currentUser(), "2026-12-11", "2026-12-12")
```

## Status changes I made

```text
status CHANGED BY currentUser() DURING ("2026-12-11", "2026-12-12")
```

To get the from/to status, read the issue changelog for that date.

## Tickets I created

```text
reporter = currentUser() AND created >= "2026-12-11" AND created < "2026-12-12"
```

## Today: open and in-progress tickets

```text
assignee = currentUser() AND statusCategory in ("To Do", "In Progress")
  AND status not in ("Blocked", "On Hold")
ORDER BY statusCategory DESC, priority DESC, updated DESC
```

Add `AND sprint in openSprints()` when the project uses sprints.

## Blockers (`full` mode only)

```text
assignee = currentUser() AND status in ("Blocked", "On Hold")
```

Status names differ per site; check the project's workflow if a query returns nothing.
