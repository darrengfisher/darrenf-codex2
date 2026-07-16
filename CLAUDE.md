# CLAUDE.md

Guidance for AI assistants (and humans) working in this repository.

> **Current state:** This repository is currently **empty** — it has no source
> code, build configuration, or commit history yet. This file is a **starter
> scaffold**. The sections below are placeholders marked with `TODO`. As real
> code lands, replace the placeholders with concrete, verified facts. Do **not**
> document tools, commands, or structure that don't actually exist in the repo.

## How to use this file

- Keep it **accurate over comprehensive**. Every command and convention listed
  here should be one you have actually run or observed in the codebase.
- When you add a new top-level area (a service, package, or app), document it
  under [Repository structure](#repository-structure).
- When you establish or discover a workflow (build, test, lint, run), record the
  exact command under [Development workflows](#development-workflows).
- Remove the "Current state" banner above once the repo has real content.

## Project overview

<!-- TODO: What is this project? What does it do, and who is it for?
     Describe the problem it solves and the high-level architecture in 2-4
     sentences once the codebase exists. -->

_Not yet documented — repository is empty._

## Repository structure

<!-- TODO: Map the top-level layout once files exist, e.g.:

  /src        Application source
  /tests      Test suites
  /scripts    Dev/CI helper scripts
  /docs       Documentation

  Note the entry points and where the important logic lives. -->

_Not yet documented — repository is empty._

## Development workflows

<!-- TODO: Fill these in with the project's actual commands once tooling is
     added. Verify each command runs before listing it. -->

| Task    | Command            | Notes |
| ------- | ------------------ | ----- |
| Setup   | _TODO_             |       |
| Build   | _TODO_             |       |
| Test    | _TODO_             |       |
| Lint    | _TODO_             |       |
| Run     | _TODO_             |       |

## Conventions

<!-- TODO: Document conventions that are real and enforced, e.g. language &
     version, formatting/linting rules, naming patterns, commit message style,
     branching model, and how PRs are reviewed. -->

_Not yet documented — repository is empty._

## Git workflow

- The default development branch for assistant-driven work in this session is
  `claude/claude-md-docs-5aqgmk`.
- Commit with clear, descriptive messages.
- Do not open pull requests unless explicitly asked.

## Handoff protocol (Claude ⇄ Codex)

This repo is worked on by both Claude Code and Codex CLI. When the user says
**"hand over" / "handover" / "hand off"**, or when a session starts and
`HANDOFF.md` shows `Status: READY`, follow the protocol in
[`HANDOFF.md`](HANDOFF.md). Summary: commit + push everything before handing
off, write the baton into HANDOFF.md, and when picking up, read it first and
continue from its "Next steps" without re-litigating recorded decisions.
Codex's own instructions live in `AGENTS.md`.

## Installed tooling

- **impeccable** (frontend design skill): `.claude/skills/impeccable` for
  Claude Code, `.agents/skills/impeccable` + `.codex/hooks.json` for Codex.
- **claude-mem** (persistent memory plugin): enabled project-wide via
  `.claude/settings.json`; Claude Code–side only. Anything the other agent
  needs must be in code, commits, or `HANDOFF.md`.

## Notes for future updates

When this repository gains real content, an assistant should:

1. Re-analyze the full tree (languages, frameworks, package manifests, CI config).
2. Replace every `TODO` / "Not yet documented" placeholder with verified detail.
3. Confirm each documented command actually works before recording it.
4. Delete the "Current state" banner at the top of this file.
