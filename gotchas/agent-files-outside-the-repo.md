---
domain: [workflow, multi-agent, hygiene]
type: gotcha
author: batracs-autonomous-charging-system
---
# Agents scatter files outside the repository

## Context
Several agents (Claude Code, Codex, Gemini/Antigravity) working in parallel on one laptop for a
week left: ~40 GB of worktrees whose branches were long merged, 100+ helper scripts, logs and
handoffs in `/tmp`, packet captures loose in `~` that notes cited as evidence, source builds of
libraries that were in use from apt anyway, installers, `(1)` duplicates in Downloads, and print
exports on the Desktop that existed nowhere else. None of it in Git, none of it backed up, and
the cleanup took two sessions (BATRACS, 28-29 Nov 2026).

## Solution
Give every kind of file one home and check it mechanically:
- Working files: the tool's session scratchpad, or a git-ignored `.scratch/<date>-<topic>/` in
  the repository. Delete or move it before the last commit of the session.
- Evidence a note will cite: `experiments/*/results/` or the project's asset store, the same day,
  with a README. Never cite a path in `~`.
- Exports for the user: the asset store, or the exact place the user names.
- Downloads: the project's staging inbox. Tools: apt / venv / uv; delete tarballs after install.
- Worktrees: only under `.claude/worktrees/`, removed in the session that merges the branch.
- A read-only check script (BATRACS: `.ai/scripts/laptop_hygiene.py`) run at session start and
  before a machine switch; for Claude also a PreToolUse write guard on `~`, Desktop, Downloads,
  the `/tmp` root.

## Gotchas / Warnings
- A rule in AGENTS.md alone is not enough (see `rules-need-enforcement-layers.md`): Codex and
  Gemini have no hooks here, so the check script is what catches them.
- Before deleting anything found: copy, verify hashes, then remove; leave personal files alone.
- Cloud-synced asset stores are only a backup once the sync client has uploaded.
