# 0001. Vendor-neutral agent instructions

- Status: accepted
- Date: 2026-12-12

## Context

The project is developed mostly by AI coding agents, using both OpenAI Codex and Anthropic Claude models in the omp harness, and possibly other tools later. Each tool looks for instructions in different places. Copies of the same instructions in several files drift apart.

## Decision

- Root `AGENTS.md` is the only place for agent instructions. Codex and omp read it natively.
- Root `CLAUDE.md` contains only `@AGENTS.md`, so tools that read `CLAUDE.md` load the same content.
- `.omp/RULES.md` holds a few hard product rules. omp keeps it in context for the whole session and passes it to subagents, which do not receive `AGENTS.md`.
- No other vendor-specific instruction files. Product intent lives in `docs/vision.md` and decisions in `docs/decisions/`, so they are readable by any tool and by people.

## Consequences

- One file to maintain. Switching agents or models needs no migration.
- `.omp/RULES.md` repeats a few rules from `AGENTS.md` in different words and must be kept consistent by hand.
