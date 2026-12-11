# Hard rules for every task and subagent

Full context lives in the repository's root AGENTS.md and docs/vision.md.

- At runtime the game fetches only its own static files. Never add analytics, telemetry, ads, third-party CDNs or fonts, remote APIs or AI calls.
- No accounts and no personal data. Player creations are stored only on the player's device.
- No scores, ratings, timers, failure states, locked content or purchases.
- Catalogue templates are never modified by gameplay. Saved creations hold template IDs plus the player's choices.
- Every creative action must support undo, redo and reset.
- Third-party or AI-assisted artwork is committed only with its recorded source, licence and attribution.
