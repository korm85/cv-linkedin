# CV & LinkedIn Project — Design Spec
**Date:** 2026-05-27
**Subject:** Michael Korenevsky — PM / Technical Product Manager positioning
**Target roles:** PM / Technical Product Manager where domain expertise is a competitive advantage: industrial AI, defense tech, med tech, enterprise software (SaaS secondary)

---

## Goal

Audit and rewrite the LinkedIn profile and CV to maximize recruiter engagement and hiring chance for target roles. Domain expertise (industrial AI, additive manufacturing, aerospace/defense, med tech) is the differentiator — not SaaS delivery or AI buzzwords.

---

## Source Materials

| File | Purpose |
|------|---------|
| `linkedin_audit_handoff.md` | Audit scope, hard rules, output format |
| `Background.md` | Product data: AMVero + Simulation Suite metrics |
| `Profile.pdf` | Full LinkedIn profile export (current state) |
| `about.txt` | Current About section (confirmed live) |

---

## Hard Rules (non-negotiable, apply to all deliverables)

- No invented metrics — all figures must be interview-defensible
- No em dashes
- "Senior" only in the Oqton Senior Product Manager title — not in headline or summary
- No QA-to-PM narrative in summary or About
- Max 6 bullets per role — adjust existing, do not add new ones
- Plain, specific language — no AI buzzwords ("Agentic AI Workflows", "AI-Powered" as a generic)
- Do not mirror job description wording unless it genuinely matches experience
- Industrial AI / defense / med tech / enterprise = primary positioning
- B2B SaaS = secondary, delivery model descriptor only, not a lead differentiator

---

## Deliverable 1 — `linkedin_audit.md`

Prioritized audit covering all 8 scope items from the handoff. Format per item:
- **Current state** — exact text or description
- **Problem** — why it hurts recruiter engagement or misrepresents positioning
- **Proposed fix** — ready-to-paste rewrite or specific action

### Priority Order

| # | Section | Root Issue |
|---|---------|-----------|
| 1 | Headline | "Agentic AI Workflows" is a buzzword; no domain vertical signal |
| 2 | Experience — Oqton PM title | Simulation Suite role just says "Product Manager" — no product context |
| 3 | Featured section | Likely empty — biggest missed opportunity for a PM with two shipped products |
| 4 | About | Weak hook, weak closer ("make a real impact"), "OpenClaw" confuses recruiters, no vertical mention |
| 5 | Skills | Top 3 pinned (Launch / Development / Discovery) are generic — no domain or AI product signal |
| 6 | Open to Work | Public banner — recruiter-only is better for senior roles |
| 7 | Activity | Only reposts for 4+ months — zero original thought leadership signal |
| 8 | Recommendations | None visible — gap for 4+ years at Oqton with two product launches |

Photo, banner, and custom URL are also noted (URL is clean; photo/banner need visual review).

---

## Deliverable 2 — `Michael_Korenevsky_LinkedIn.md`

Complete rewritten LinkedIn profile — every section that needs changing gets ready-to-paste copy. Sections already strong stay untouched (experience bullet content for the most part is solid; focus on title, headline, About, and skills rewrites).

### Sections in scope for rewrite

**Headline**
- Remove "Agentic AI Workflows"
- Replace generic "AI-Powered Enterprise Products" with domain verticals
- Keep "GTM & Launch" — it's specific and differentiating
- Target: ~80 chars, scan-readable, domain-forward

**About**
- New hook: lead with domain and the type of problems, not a generic "I build" statement
- Keep the 5-customers/5-months metric and the $150K savings — both are strong
- Remove "OpenClaw" (unknown tool, confuses recruiters)
- Replace "Figma Make" with "Figma" (the tool; "Make" is a mode not a product)
- Replace closer with something specific to target roles/industries
- No QA-to-PM narrative, no em dashes, no "Senior"

**Experience — Oqton PM title**
- Rename to reflect the Simulation Suite product: "Product Manager, 3DXpert Simulation Suite" or similar
- Bullets stay largely intact (already strong and within 6-bullet limit)

**Skills — Top 3 pinned**
- Replace with domain-relevant skills that match target role searches
- Candidates: "Product Strategy", "Industrial AI", "Enterprise SaaS" / "B2B Product Management"

**Open to Work note** (advisory, not a rewrite)
- Recommend switching from public banner to recruiter-only

**Featured section** (advisory + content suggestions)
- Recommend 2-3 items: AMVero case study or product post, Simulation Suite whitepaper link, portfolio site

---

## Deliverable 3 — CV Alignment Review

Read existing CV (`/home/michaek/Documents/Michael Korenevsky CV.pdf`) and confirm:
- Bullet quality and metrics are consistent with LinkedIn rewrites
- Oqton PM role title matches LinkedIn fix
- No QA-to-PM narrative
- No em dashes
- Flag any CV-specific issues not present in LinkedIn

If CV needs changes, produce `Michael_Korenevsky_CV_updated.md` with tracked diffs.

---

## What Is NOT in Scope

- Writing original LinkedIn posts or thought leadership content
- Redesigning the CV format or template
- Updating the portfolio site
- Fabricating new metrics or case studies not grounded in Background.md

---

## File Output Structure

```
CV and LinkedIn/
  linkedin_audit.md              # Prioritized audit with current/problem/fix
  Michael_Korenevsky_LinkedIn.md # Full rewritten profile, ready to paste
  Michael_Korenevsky_CV_notes.md # CV alignment review + diffs if needed
  docs/superpowers/specs/
    2026-05-27-cv-linkedin-design.md  # This file
```
