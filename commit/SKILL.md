---
name: commit
description: Use when the user asks to commit or push changes to git. Covers staging, message authoring, and always pushes after committing.
---

# Commit and Push

## Sequence

**Step 1 — Gather context (run in parallel):**
```bash
git status
git diff
git log --oneline -5
```

**Step 2 — Draft commit message:**
- Use conventional prefix: `feat`, `fix`, `chore`, `docs`, `refactor`, `test`
- Focus on *why*, not what (the diff shows the what)
- Keep subject line under 72 chars

**Step 3 — Stage specific files by name:**
```bash
git add src/app/api/projects/route.ts src/lib/auth/utils.ts
```
Never use `git add -A` or `git add .` — avoids accidentally staging `.env` or binaries.

**Step 4 — Commit via HEREDOC:**
```bash
git commit -m "$(cat <<'EOF'
fix: use serviceClient for project insert to bypass RLS

Co-Authored-By: Claude Opus 4.6 <noreply@anthropic.com>
EOF
)"
```

**Step 5 — Verify:**
```bash
git status
```

**Step 6 — Push:**
```bash
git push
```
Always push after committing. Never force-push to main/master.

## Rules
- Never use `--no-verify` or `--no-gpg-sign`
- Never amend published commits — create a new commit instead
- If a pre-commit hook fails: fix the issue, re-stage, new commit (not --amend)
- Never commit `.env` or credential files — warn the user if asked
