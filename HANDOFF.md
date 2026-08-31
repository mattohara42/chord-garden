# HANDOFF — chord-garden

Short-lived "where we left off" notes.

---

## Pending from the 2026-08-31 branch audit

This repo came out of the audit **effectively clean** — one stale ref, no
unmerged work, no open PRs.

### One stale branch to delete

`claude/getting-started-tb32z1` is a squash-merged leftover: its content is
already in `main`, only the ref survives (squash-merging rewrites the SHA,
so git still reports the branch as "ahead").

```
git push origin --delete claude/getting-started-tb32z1   # was 89bc819
```

Recoverable if that's ever wrong: `git push origin 89bc819:refs/heads/claude/getting-started-tb32z1`

Enabling **Settings → General → "Automatically delete head branches"** stops
these accumulating.
