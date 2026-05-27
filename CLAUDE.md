# CV & LinkedIn Project — Claude Code Context

## What this is

LinkedIn profile audit and CV alignment project for Michael Korenevsky.
Target: PM / Technical Product Manager roles where domain expertise is a competitive advantage.
Domain priority: industrial AI > defense tech > med tech > enterprise software > B2B SaaS (secondary).

## Hard rules — enforce in every deliverable

- No invented metrics — all figures must come from Background.md or Profile.pdf
- No em dashes
- "Senior" only in the Oqton Senior Product Manager experience title — not in headline or summary
- No QA-to-PM narrative in About or any summary field
- Max 6 bullets per role
- No AI buzzwords ("Agentic AI Workflows", "AI-Powered" as a generic label, "Agentic")
- "OpenClaw" is not a real tool — remove wherever found
- "Figma Make" is a Figma mode, not a product — use "Figma" only

## Source files (read-only, do not modify)

| File | Purpose |
|------|---------|
| `Background.md` | AMVero + Simulation Suite metrics, named customers, case studies |
| `Profile.pdf` | Full LinkedIn profile export (current state at project start) |
| `about.txt` | Current live About section text |
| `linkedin_audit_handoff.md` | Original audit scope and hard rules brief |

## Deliverables

| File | Status | Purpose |
|------|--------|---------|
| `linkedin_audit.md` | Complete | 8 prioritized issues with current/problem/fix format |
| `Michael_Korenevsky_LinkedIn.md` | Complete | Full rewritten profile, paste-ready section by section |
| `Michael_Korenevsky_CV_notes.md` | Complete | CV alignment review with tracked issues |
| `docs/superpowers/specs/2026-05-27-cv-linkedin-design.md` | Complete | Design spec |
| `docs/superpowers/plans/2026-05-27-cv-linkedin.md` | Complete | Implementation plan |

## Key facts (from Background.md)

- AMVero: AI anomaly detection for additive manufacturing (aerospace, defense, medical)
  - 5 enterprise customers in 5 months: Baker Hughes, Thales, 3D Systems, Elos Medtech, Beehive
  - 98% reduction in manual data review time
  - ~$150,000 annual labor savings per machine
  - 90% model accuracy
- Simulation Suite (3DXpert): physics-based thermo-mechanical predictive simulation
  - Knauf Industries: near 100% distortion compensation
  - Emerson: 80% deviation reduction

## Environment setup — replicate this session

### Plugins (install via `claude plugin install`)

From the official marketplace:
```
claude plugin install superpowers
claude plugin install frontend-design
claude plugin install feature-dev
claude plugin install claude-md-management
claude plugin install playwright
claude plugin install figma
claude plugin install product-tracking-skills
claude plugin install ralph-loop
claude plugin install code-simplifier
```

From the obra marketplace (external superpowers variant):
```
claude plugin install superpowers@obra
```

### Skills used in this project

From `superpowers`:
- `superpowers:brainstorming` — explored design before writing
- `superpowers:writing-plans` — produced the implementation plan
- `superpowers:executing-plans` — executed tasks inline

### Hooks

**SessionStart hook** — injects model routing rules at the start of every session.

Create `~/.claude/hooks/global-session-start.sh`:
```bash
#!/usr/bin/env bash
jq -n '{"hookSpecificOutput":{"hookEventName":"SessionStart","additionalContext":"GLOBAL: Start every response with [Model: Haiku/Sonnet/Opus]. Route subagents: Haiku=search/reads, Sonnet=code (default), Opus=architecture. Announce every Agent spawn."}}'
```

Make it executable: `chmod +x ~/.claude/hooks/global-session-start.sh`

Then add to `~/.claude/settings.json` under `hooks.SessionStart` for matchers `startup`, `resume`, and `compact`:
```json
{
  "matcher": "startup",
  "hooks": [{ "type": "command", "command": "${HOME}/.claude/hooks/global-session-start.sh", "timeout": 10 }]
}
```

### Other settings

- `remoteControlAtStartup: true` — enables remote session on start (connect via claude.ai/code or Claude mobile app)
- `skipDangerousModePermissionPrompt: true` — suppresses repetitive permission prompts in trusted environments
