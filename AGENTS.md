# AGENTS.md

Canonical instructions for every AI coding agent working in this repository (Codex, Claude, or any other model/harness). Human contributors should follow them too.

## Project

A free, desktop-browser creative game for children: character creation, fashion design on garment templates, dress-up, makeovers and a photo studio. No accounts, no backend, no purchases, no scores.

- Product intent: @docs/vision.md is the source of truth. Read it before proposing features or architecture.
- Decisions: `docs/adr/` holds architecture decision records (ADRs). Read the relevant ones before changing an area. Format and the bar for writing one: `.agents/skills/domain-modeling/ADR-FORMAT.md`.

## Status

Pre-implementation. No toolchain, package manifest or source code exists yet.

- Do not assume a package manager, framework version, test runner or folder layout. The first scaffold must be agreed with the user and recorded in an ADR.
- When the toolchain lands, fill in **Commands** below in the same change.

## Commands

None yet. Once scaffolded, list here the exact commands for: install, dev server, typecheck, lint, unit tests, build. Agents verify with these and nothing else.

## Technical direction (from the vision; refine via ADRs)

- Client-side only: React + TypeScript, rendered with native SVG. No game engine.
- Runs fully offline after load. Persistence is local to the device (e.g. IndexedDB/localStorage).
- **Content catalogue** is separate from application code: character parts, garment templates, patterns, stickers, scenes. Adding content must not require changing core logic.
- All character and garment artwork shares one coordinate frame and an explicit layer order. Customisable garment regions are individually addressable SVG elements.
- **Saved creations are data, not artwork.** A saved garment, character, outfit or picture stores catalogue IDs plus the player's choices. It never copies or edits a template.
- Saved-data formats are versioned from the first release; later activities must load creations saved by earlier versions.

## Product constraints that bind code

These follow from the vision's guiding principles. Violating one is a bug.

- No runtime network requests other than the app's own static assets: no analytics, telemetry, error-reporting services, ads, third-party CDNs or fonts, remote config, or AI/API calls.
- No accounts and no collection of personal information.
- No scores, ratings, timers, failure states, locked content, currencies or purchases.
- Every creative action is reversible: undo, redo and reset are first-class, not afterthoughts.
- Interface is icon-first for young children: large mouse targets, immediate visual feedback, minimal reading. Keyboard support where it is natural.
- Appearance options are presented neutrally. Makeover features are framed as play, never as fixing or improving a character.
- Desktop/laptop browsers are the target. Mobile and tablet are out of scope for now.

## Artwork and licensing

- Every third-party or AI-assisted asset needs a recorded source, licence and attribution before it is committed. Reject assets whose licence forbids redistribution or modification.
- AI tools may help produce artwork during development. The shipped game must never depend on them.

## Working agreements

- Stay inside the requested scope. Propose larger changes before making them.
- Prefer small, reviewable commits with an imperative subject line (`Add garment region schema`).
- Keep this file current: if you change a command, convention or architectural rule, update it in the same change.
- Docs use British English, matching the vision.
- Never commit secrets, `.env` files or personal data.

## Agent skills

### Issue tracker

GitHub Issues on `tucktuck101/AJ-Fashion-game`, via the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

The five default roles, each label named after its role (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`). See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: `GLOSSARY.md` and `docs/adr/` at the repo root. See `docs/agents/domain.md`.

## Vendor neutrality

This repository must work the same with any agent or model.

- `AGENTS.md` (this file) is the single source of truth for agent instructions.
- `CLAUDE.md` only imports this file, for tools that read `CLAUDE.md` instead of `AGENTS.md`. Do not add content there. When a skill says to edit `CLAUDE.md`, edit this file instead.
- `.omp/RULES.md` is a short list of hard rules that the omp harness keeps in context for long sessions and passes to subagents. Keep it consistent with this file.
- Project skills live in `.agents/skills/` (read by omp and Codex). Provenance and update steps are in `.agents/skills/README.md`. Do not put skills in `.claude/skills/` or `.codex/skills/`.
- Do not add other vendor-specific instruction files (`.cursorrules`, `.github/copilot-instructions.md`, `.claude/CLAUDE.md`, …). If a tool needs one, make it a pointer to this file.
- Personal, uncommitted notes go in `AGENTS.local.md` (gitignored).
