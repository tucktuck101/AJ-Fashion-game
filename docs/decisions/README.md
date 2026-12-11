# Architecture decision records

One file per decision: `NNNN-short-title.md`, numbered in order and never renumbered. To change a decision, add a new record that supersedes the old one and update the old record's status.

Write a record when a choice is costly to reverse: toolchain, data formats, the asset coordinate frame and layer order, persistence, licensing.

## Template

```markdown
# NNNN. Title

- Status: proposed | accepted | superseded by NNNN
- Date: YYYY-MM-DD

## Context

What forces are at play and why a decision is needed.

## Decision

What we will do.

## Consequences

What becomes easier or harder as a result.
```
