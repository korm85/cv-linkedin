# CV & LinkedIn — Michael Korenevsky

LinkedIn profile audit and CV alignment project for PM / Technical Product Manager positioning.

**Target roles:** Industrial AI · Defense Tech · Med Tech · Enterprise Software

---

## What's here

| File | Purpose |
|------|---------|
| `linkedin_audit.md` | 8 prioritized issues with ready-to-paste fixes |
| `Michael_Korenevsky_LinkedIn.md` | Full rewritten LinkedIn profile, paste-ready |
| `Michael_Korenevsky_CV_notes.md` | CV alignment review — issues and fixes |
| `Background.md` | Product metrics and customer data (source of truth) |
| `Profile.pdf` | LinkedIn profile export used as baseline |
| `CLAUDE.md` | Context file for Claude Code sessions — hard rules, setup, key facts |

---

## How this was built — the workflow

This project used a structured 4-phase workflow powered by the **Superpowers** plugin for Claude Code. The same approach works for any positioning, writing, or audit project.

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│   1. BRIEF          2. DESIGN          3. PLAN          4. EXECUTE │
│                                                                 │
│   Load sources  →  Brainstorm  →  Write tasks  →  Work through │
│   Define rules     Get approval    Bite-sized       each task   │
│   Set scope        Write spec       steps           one by one  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Phase 1 — Brief

Loaded all source materials before touching anything:
- `linkedin_audit_handoff.md` — audit scope, hard rules, output format
- `Background.md` — ground truth for every metric and customer name
- `Profile.pdf` — current LinkedIn profile export
- `about.txt` — confirmed live About section text

Hard rules were established upfront and enforced throughout (no invented metrics, no em dashes, no QA-to-PM narrative, max 6 bullets per role, no AI buzzwords). Rules come before content — they prevent drift.

### Phase 2 — Design (`superpowers:brainstorming`)

Ran a structured brainstorm session before writing a single word of copy:
- Clarified domain priority (industrial AI > defense > med tech > enterprise > SaaS)
- Proposed 3 approaches (audit only / audit + rewrites / full overhaul), user chose audit + rewrites
- Identified the core positioning problem: domain expertise was invisible everywhere it mattered
- Wrote a design spec to `docs/superpowers/specs/` — one source of truth for all decisions

The brainstorm surfaces the *why* behind every change. Without it, rewrites become cosmetic.

### Phase 3 — Plan (`superpowers:writing-plans`)

Translated the design spec into a 10-task implementation plan saved to `docs/superpowers/plans/`. Each task:
- Names the exact file to create or modify
- Lists steps at 2–5 minute granularity
- Includes a verification checklist before moving on

No placeholders. No "fill in later." Every step contains the actual content needed to execute it.

### Phase 4 — Execute (`superpowers:executing-plans`)

Worked through tasks in order, marking each complete before starting the next. When blockers appeared (LinkedIn page behind auth wall, PDF needed instead of live scrape), the plan adapted without losing track of what was done and what wasn't.

---

## Key design decisions

| Decision | Reasoning |
|----------|-----------|
| Domain-first headline | "Industrial AI · Defense · Med Tech" signals competitive advantage; generic labels ("AI-Powered Enterprise Products") don't stop a recruiter |
| Named the Simulation Suite role | Two identical "Product Manager" titles at the same company made the physics simulation work invisible — naming it makes it scannable |
| Kept all metrics from source | Every number is interview-defensible. Invented metrics fail the moment a recruiter asks "how did you measure that?" |
| Removed QA-to-PM narrative | Framing PM as a career transition signals it's the second act, not the core identity — irrelevant to target employers |
| About section: domain hook first | Opens with the type of problem (industrial AI, regulated supply chains) before the résumé content — recruiter stops reading if the first sentence doesn't match |

---

## Continuing in Claude Code

Clone this repo, open the folder in Claude Code, and the `CLAUDE.md` loads automatically with:
- All hard rules
- Source file map
- Key facts and metrics
- Full environment setup (plugins, skills, hooks)

To run the same workflow on a new project: install Superpowers, invoke `superpowers:brainstorming`, and follow the 4-phase loop.
