## Progress Update as of 2026-12-09 Pacific
*(Most recent updates at top)*

### Summary of changes since last update
Cut PR #119 down in response to the knightwatch review. The tracked `.beads/hooks/*` are gone: they vendored Sparkle/roborev machine-wide hook logic, and the copied roborev preamble in `pre-push` exited before the beads dispatcher could run. Those hooks are now ignored as machine-local, and the long multi-entry chronicle is collapsed to this record.

### Detail of changes made:
- The branch adds beads tracking (`.beads/config.yaml`, `.beads/metadata.json`, ignores), shared agent instructions (AGENTS.md, CLAUDE.md, `.agents/skills/beads`) and agent hook wiring (`.claude/settings.json`, `.codex/`).
- The branch's own agentsview test-isolation fix was dropped at merge time in favor of main's #70, which solves the same problem.
- `.beads/hooks/` and `.beads/interactions.jsonl` are ignored. Each machine installs its own hooks with `bd hooks install`; roborev and Sparkle hooks stay with their own installers.

### Beads activity:
- None.

### Potential concerns to address:
- The PR is still over knightwatch's complexity budget (mostly the generated AGENTS.md, CLAUDE.md and the beads skill), so it carries `needs-owner-ok`.
