# Git recipes for one day

Replace `<email>` and the dates. Dates are local time.

## Commits by me on one day

```bash
D=2026-12-11; N=2026-12-12
git log --all --no-merges --author="<email>" \
  --since="$D 00:00" --until="$N 00:00" \
  --format='%h|%ad|%D|%s' --date=format:'%H:%M'
```

`%D` shows branch names, which often contain the ticket key.

## Several repos at once

```bash
for r in ~/work/repo-a ~/work/repo-b; do
  echo "== $(basename "$r")"
  git -C "$r" log --all --no-merges --author="<email>" \
    --since="$D 00:00" --until="$N 00:00" --format='%h|%s'
done
```

## Which files changed (to describe work without a clear subject)

```bash
git show --stat --format='%s' <hash>
```

## Skip noise

- Root commits and commits touching hundreds of files (snapshots, AI-agent checkpoints).
- Commits that only change lockfiles, `coverage/`, `test-results/`, or generated code.
- Duplicate subjects from amends or cherry-picks: keep one.

## Ticket key from subject or branch

```bash
grep -oE '[A-Z][A-Z0-9]+-[0-9]+' <<< "<subject or branch>" | sort -u
```
