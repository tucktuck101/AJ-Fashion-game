# Vendor-neutral agent instructions

The project is built mostly by AI agents, using both Codex and Claude models in the omp harness, and each tool looks for instructions in different places. Copies of the same instructions in several files would drift apart, so root `AGENTS.md` is the only place for agent instructions. Codex and omp read it natively, and `CLAUDE.md` contains only `@AGENTS.md`.

## Consequences

- `.omp/RULES.md` repeats a few hard product rules because omp keeps it in context for long sessions and passes it to subagents, which do not receive `AGENTS.md`. It has to be kept consistent with `AGENTS.md` by hand.
- Skills live in `.agents/skills/`, the one location omp and Codex both read, and are vendored rather than installed as per-tool plugins. Updates are manual.
- When a vendored skill says to edit `CLAUDE.md` (for example `setup-matt-pocock-skills`), edit `AGENTS.md` instead.
- No other vendor-specific instruction files.
