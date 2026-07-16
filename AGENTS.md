# AGENTS.md

Instructions for Codex CLI (and any non-Claude agent) working in this
repository.

## Handoff protocol (Claude ⇄ Codex)

This repo is worked on by both Claude Code and Codex CLI. When the user says
**"hand over" / "handover" / "hand off"**, or when you start a session and
`HANDOFF.md` shows `Status: READY`, follow the protocol in
[`HANDOFF.md`](HANDOFF.md). Summary: commit + push everything before handing
off, write the baton into HANDOFF.md, and when picking up, read it first and
continue from its "Next steps" without re-litigating recorded decisions.

## Installed skills

- **impeccable** (frontend design skill): lives at `.agents/skills/impeccable`
  (Codex discovery path) with its hook manifest at `.codex/hooks.json`.
  Approve the hook via `/hooks` on first use. The same skill is installed for
  Claude Code at `.claude/skills/impeccable`.
- **claude-mem** (persistent memory): Claude Code–side only. Do not assume
  shared memory; anything the next agent needs must be in code, commits, or
  `HANDOFF.md`.

## Conventions

- Develop on the working branch named in `HANDOFF.md` (or the branch the user
  designates), not the default branch.
- Commit with clear, descriptive messages and push before ending a session.
- See `CLAUDE.md` for repository documentation shared with Claude Code.
