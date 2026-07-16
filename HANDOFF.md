# HANDOFF.md — Claude ⇄ Codex handoff

This file is the single source of truth for handing work between AI agents
(Claude Code and Codex CLI). Both agents' instruction files (`CLAUDE.md` and
`AGENTS.md`) point here.

## Protocol

**When the user says "hand over", "handover", "hand off to Codex", or
"hand off to Claude", the current agent MUST:**

1. Commit all work in progress to the current working branch with a clear
   message, and push it. Never hand off uncommitted work — the other agent
   may run on a different machine.
2. Update the **Current handoff** section below: set every field, overwrite
   the previous handoff entirely.
3. Commit and push this file as its own commit
   (`handoff: <one-line summary>`).
4. Confirm to the user that the handoff is ready, naming the branch.

**When picking up work (user says "take over", "pick up the handoff", or you
start a session and `Status` below is `READY`):**

1. Read the Current handoff section, then `git log -10` on the named branch
   and any open PR for it.
2. Set `Status` to `PICKED UP by <agent> on <date>` (commit that small edit).
3. Continue from **Next steps**. Respect **Decisions already made** — do not
   re-litigate them; ask the user before reversing one.

## Rules for both agents

- The working branch, not `main`/default, carries in-flight work. Name it in
  the handoff.
- Anything not written here or in the code is lost between agents. No shared
  memory is assumed (claude-mem is Claude-side only unless cloud sync is set
  up).
- Keep entries concise and factual. This is a baton, not a diary.

---

## Current handoff

- **Status:** NONE — no handoff pending
- **From / to:** —
- **Date:** —
- **Branch:** —
- **What was being worked on:** —
- **State:** — <!-- done / in-progress / blocked, with detail -->
- **Decisions already made:** —
- **Next steps:** —
- **Gotchas / warnings:** —
