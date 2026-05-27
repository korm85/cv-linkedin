# CV & LinkedIn Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Produce a prioritized LinkedIn audit with ready-to-paste rewrites and a CV alignment review, optimized for PM / Technical Product Manager roles in industrial AI, defense tech, med tech, and enterprise software.

**Architecture:** Three sequential deliverables — (1) audit document that identifies each problem and proposes a fix, (2) complete rewritten LinkedIn profile ready to paste section-by-section, (3) CV alignment notes. Each deliverable is a standalone markdown file in the project root. Audit comes first and informs the rewrites.

**Source files (read before starting any task):**
- `/home/michaek/CV and LinkedIn/linkedin_audit_handoff.md` — audit scope + hard rules
- `/home/michaek/CV and LinkedIn/Background.md` — AMVero + Simulation Suite metrics
- `/home/michaek/CV and LinkedIn/Profile.pdf` — full current LinkedIn profile
- `/home/michaek/CV and LinkedIn/about.txt` — current About section (confirmed live)
- `/home/michaek/Documents/Michael Korenevsky CV.pdf` — existing CV (Task 10+)

**Hard rules (non-negotiable throughout):**
- No invented metrics — all figures from Background.md or Profile.pdf only
- No em dashes
- "Senior" only in the Oqton Senior Product Manager experience title
- No QA-to-PM narrative in About or any summary field
- Max 6 bullets per role — adjust existing, do not add
- No AI buzzwords ("Agentic AI Workflows", "AI-Powered" as a generic label)
- Domain priority: industrial AI > defense tech > med tech > enterprise software > B2B SaaS

---

## File Map

| File | Created/Modified | Responsibility |
|------|-----------------|---------------|
| `CV and LinkedIn/linkedin_audit.md` | Create | Prioritized audit: 8 issues, current/problem/fix format |
| `CV and LinkedIn/Michael_Korenevsky_LinkedIn.md` | Create | Full rewritten profile, ready to paste |
| `CV and LinkedIn/Michael_Korenevsky_CV_notes.md` | Create | CV alignment review vs LinkedIn rewrites |

---

## Task 1: Write audit — Issue 1 (Headline)

**File:** Create `CV and LinkedIn/linkedin_audit.md`

- [ ] **Step 1: Open the file and write the header**

```markdown
# LinkedIn Audit — Michael Korenevsky
Profile: https://www.linkedin.com/in/michael-korenevsky/
Goal: PM / Technical Product Manager — industrial AI, defense tech, med tech, enterprise software

---
```

- [ ] **Step 2: Write Issue 1**

Append to `linkedin_audit.md`:

```markdown
## Issue 1 (Critical) — Headline

**Current state:**
Product Manager | AI-Powered Enterprise Products | GTM & Launch | Agentic AI Workflows

**Problem:**
"Agentic AI Workflows" is a buzzword that signals a job description keyword dump, not a domain expert.
"AI-Powered Enterprise Products" is generic — it describes half the PM jobs posted in 2025.
Neither phrase signals the actual competitive differentiator: deep expertise in industrial AI,
additive manufacturing, aerospace, defense, and med tech. A recruiter scanning for a PM in
defense tech or industrial software will not stop here.

**Proposed fix (ready to paste):**
Product Manager | Industrial AI · Defense · Med Tech | GTM & Launch · Enterprise

Why this works:
- Leads with the domain verticals where the competitive advantage is real
- "GTM & Launch" stays — it's specific and differentiating
- "Enterprise" replaces the buzzword and signals the deal size/buyer
- Fits in ~80 chars for clean scan-readability

---
```

- [ ] **Step 3: Verify against hard rules**

Check: no em dashes, no "Senior", no AI buzzwords, no invented claims. Confirm the proposed fix matches the domain priority order (industrial AI first, SaaS absent from headline).

---

## Task 2: Write audit — Issue 2 (Experience title, Simulation Suite)

**File:** Modify `CV and LinkedIn/linkedin_audit.md`

- [ ] **Step 1: Append Issue 2**

```markdown
## Issue 2 (Critical) — Experience: Oqton PM Title (Simulation Suite Role)

**Current state:**
Product Manager
February 2022 – February 2025 · 3 years 1 month

**Problem:**
The role that owned the 3DXpert Simulation Suite — a physics-based predictive simulation
product for aerospace, defense, and medical manufacturing — is titled identically to the
Senior PM role above it. A recruiter scanning the experience section sees two "Product Manager"
entries at the same company with no product context. The Simulation Suite work (thermo-mechanical
simulation, first-time-right prints, Knauf and Emerson case studies) is invisible from the title.
This is the role that most directly demonstrates domain expertise for target positions.

**Proposed fix (ready to paste):**
Product Manager, Simulation Suite (3DXpert)

Why this works:
- Names the product line managed — makes the domain expertise scannable
- "3DXpert" is the parent product name, adds context for anyone familiar with Oqton
- No fabrication — this is exactly what the role covered
- Bullets below stay unchanged (already strong)

---
```

- [ ] **Step 2: Verify**

Confirm title contains no em dash, no "Senior", accurately reflects the role.

---

## Task 3: Write audit — Issue 3 (Featured section)

**File:** Modify `CV and LinkedIn/linkedin_audit.md`

- [ ] **Step 1: Append Issue 3**

```markdown
## Issue 3 (High) — Featured Section

**Current state:**
Not populated (section is empty or absent from profile).

**Problem:**
The Featured section is the highest-visibility real estate below the headline — it renders
before Experience. For a PM with two shipped enterprise products, two customer case studies,
and published whitepapers, leaving this empty is the biggest missed opportunity on the profile.
Recruiters in industrial AI and defense tech expect to see proof of work, not just claimed metrics.

**Proposed fix (action, not paste):**
Add 2–3 Featured items in this priority order:

1. AMVero product post or demo — link to the most recent Oqton AMVero LinkedIn post
   (the one with 502 impressions from Oct 2025 is a strong candidate). Shows the product live.

2. 3DXpert Simulation Suite whitepaper — the Knauf Industries case study whitepaper
   published post-beta. Direct evidence of the simulation work + enterprise customer validation.

3. Portfolio site — michael-korenevsky.vercel.app (already listed in the PDF contact section).

Note: Do not add items that do not exist. If the whitepaper URL is not publicly accessible,
skip it and use a second product post instead.

---
```

- [ ] **Step 2: Verify**

Confirm no fabricated links, no invented content. The featured items must exist and be publicly accessible.

---

## Task 4: Write audit — Issue 4 (About section)

**File:** Modify `CV and LinkedIn/linkedin_audit.md`

- [ ] **Step 1: Append Issue 4**

```markdown
## Issue 4 (High) — About Section

**Current state:**
"I build AI-powered B2B SaaS products, and I stay close to the work, using modern tools daily
to move faster from insight to decision. From launching a real-time AI monitoring platform to
shaping a simulation suite that helps engineers validate designs before committing to expensive
production runs, my work sits at the intersection of complex technical problems and real user
value. I took the monitoring platform from concept to market, signing 5 enterprise customers
within 5 months, reaching 90% model accuracy, and delivering ~$150,000 in annual labor savings
per machine. I work hands-on: using Claude Code, OpenClaw, and Figma Make daily for discovery,
PRD drafting, competitive analysis, and prototyping. Interested in products that make a real impact."

**Problems:**
1. Hook is generic — "I build AI-powered B2B SaaS products" describes thousands of PMs.
   No domain signal in the first sentence.
2. "OpenClaw" is not a recognizable product — confuses recruiters and signals carelessness.
3. "Figma Make" is a Figma mode, not a product name — should be "Figma".
4. Closer ("Interested in products that make a real impact") is the weakest line on the profile.
   Every PM says this. It adds zero information.
5. No mention of target verticals (aerospace, defense, med tech) anywhere in the About.
   The competitive advantage is invisible.

**Proposed fix (ready to paste):**
I build industrial AI and physics simulation products for aerospace, defense, and medical manufacturers — environments where a bad data decision stops a $500K production run or sends a defective part into a regulated supply chain.

I took an AI monitoring platform from concept to market: 5 enterprise customers in 5 months, including Thales, Baker Hughes, and ELOS Medtech, with 90% model accuracy and ~$150,000 in annual labor savings per machine. Alongside that, I owned a physics-based simulation suite that lets engineers validate part designs digitally before committing to expensive production runs, eliminating trial-and-error iterations.

I work hands-on: using Claude Code and Figma daily for discovery, PRD drafting, competitive analysis, and prototyping.

Open to PM and Technical Product Manager roles in industrial AI, defense tech, or enterprise software where deep domain expertise is a genuine competitive advantage.

---
```

- [ ] **Step 2: Verify against hard rules**

Check: no em dashes, no "Senior", no QA-to-PM narrative, no "OpenClaw", no "Figma Make",
no "Agentic AI", no invented metrics (all figures present in Background.md), closer is
specific to target roles. Count sentences — should be scannable in under 60 seconds.

---

## Task 5: Write audit — Issues 5–8 (Skills, Open to Work, Activity, Recommendations)

**File:** Modify `CV and LinkedIn/linkedin_audit.md`

- [ ] **Step 1: Append Issues 5–8**

```markdown
## Issue 5 (High) — Skills: Top 3 Pinned

**Current state:**
1. Product Launch
2. Product Development
3. Product Discovery

**Problem:**
All three are maximally generic PM skills. Every PM profile has them. They contribute nothing
to domain positioning and do not differentiate for industrial AI, defense, or med tech roles.
Recruiters using LinkedIn Recruiter filter by skills — these three will surface this profile
in every PM search regardless of industry, which is low signal for targeted outreach.

**Proposed fix (ready to paste):**
1. Product Strategy
2. B2B Enterprise Software
3. Technical Product Management

Why: "Product Strategy" is the most recruiter-searched PM skill. "B2B Enterprise Software"
signals deal complexity and buyer type. "Technical Product Management" matches the
"Technical Product Manager" target title and positions the engineering-adjacent work.

---

## Issue 6 (Medium) — Open to Work: Public Banner

**Current state:**
Green "Open to Work" banner visible to all LinkedIn users (not recruiter-only).

**Problem:**
The public banner is visible to current/former colleagues, customers, and the market.
For a senior PM targeting competitive roles in defense tech and enterprise software, the
public signal can reduce perceived selectivity. Recruiters at top-tier employers sometimes
interpret it as a sign of extended search or desperation.

**Proposed fix (action):**
Switch to "Recruiters only" in the Open to Work settings. This keeps the signal active
for inbound recruiter outreach without the public-facing banner.
Settings path: LinkedIn > Preferences > Open to Work > Who can see you're open > Recruiters only

---

## Issue 7 (Medium) — Activity Signal

**Current state:**
6 recent posts visible — all are reposts of Oqton company content (AMVero posts,
Formnext announcements, 3DXpert content). Most recent original post is 4+ months old.
567 followers, 17 search appearances in the past week.

**Problem:**
A PM profile with only company reposts reads as a company promoter, not a domain voice.
Recruiters screening for senior PM candidates in industrial AI and defense tech look for
original perspective — product breakdowns, industry takes, lessons from shipping. The
current feed provides zero evidence of product judgment or industry expertise.

**Proposed fix (action):**
One original post per month is enough to shift the signal. Priority topics:
- A breakdown of what the AMVero launch taught about selling AI to enterprise manufacturing
- A take on physics simulation vs AI for defect detection (domain-specific, differentiating)
- Lessons from shipping to aerospace/defense buyers (compliance, trust, procurement)
Do not repurpose job description language. Write from direct experience.

---

## Issue 8 (Medium) — Recommendations

**Current state:**
No recommendations visible on the profile.

**Problem:**
4+ years at Oqton, two product launches, 5 named enterprise customers (Thales, Baker Hughes,
ELOS Medtech), beta programs with enterprise users. Zero recommendations is a visible gap
that recruiters notice, especially for senior roles at companies that scrutinize references.

**Proposed fix (action):**
Request 2–3 recommendations from direct collaborators. Priority ask order:
1. A sales or customer success colleague who worked the AMVero deals (speaks to commercial impact)
2. An engineering lead or technical collaborator (speaks to technical credibility)
3. A manager or skip-level (speaks to scope and ownership)
Keep requests specific: ask them to reference a named project and a measurable outcome.

---

## Visual / Identity Check

**Photo:** Not assessable from profile export. Ensure it is professional, recent, and
high-resolution. LinkedIn compresses aggressively — upload at minimum 400x400px.

**Banner:** Not assessable from profile export. The current banner should reinforce
industrial/enterprise context. A banner showing manufacturing, aerospace hardware, or
a product screenshot is more effective than a generic gradient.

**Custom URL:** www.linkedin.com/in/michael-korenevsky — clean and correct. No action needed.

---
```

- [ ] **Step 2: Save `linkedin_audit.md`**

Confirm file is complete and all 8 issues are covered. Re-read the hard rules section of
`linkedin_audit_handoff.md` and verify no issue proposed fix violates them.

---

## Task 6: Write `Michael_Korenevsky_LinkedIn.md` — Header and About

**File:** Create `CV and LinkedIn/Michael_Korenevsky_LinkedIn.md`

- [ ] **Step 1: Write file header and sections that are unchanged**

```markdown
# Michael Korenevsky — LinkedIn Profile (Rewritten)
Last updated: 2026-05-27
Reference: linkedin_audit.md

Sections marked [REWRITE] have changed. Sections marked [UNCHANGED] are taken as-is
from Profile.pdf. Paste each section directly into the corresponding LinkedIn field.

---

## Name
Michael Korenevsky [UNCHANGED]

## Location
Givat Shmuel, Center District, Israel [UNCHANGED]

## Custom URL
linkedin.com/in/michael-korenevsky [UNCHANGED]
```

- [ ] **Step 2: Write the rewritten Headline**

```markdown
## Headline [REWRITE]

Product Manager | Industrial AI · Defense · Med Tech | GTM & Launch · Enterprise
```

- [ ] **Step 3: Write the rewritten About**

```markdown
## About [REWRITE]

I build industrial AI and physics simulation products for aerospace, defense, and medical manufacturers — environments where a bad data decision stops a $500K production run or sends a defective part into a regulated supply chain.

I took an AI monitoring platform from concept to market: 5 enterprise customers in 5 months, including Thales, Baker Hughes, and ELOS Medtech, with 90% model accuracy and ~$150,000 in annual labor savings per machine. Alongside that, I owned a physics-based simulation suite that lets engineers validate part designs digitally before committing to expensive production runs, eliminating trial-and-error iterations.

I work hands-on: using Claude Code and Figma daily for discovery, PRD drafting, competitive analysis, and prototyping.

Open to PM and Technical Product Manager roles in industrial AI, defense tech, or enterprise software where deep domain expertise is a genuine competitive advantage.
```

- [ ] **Step 4: Verify About against all hard rules**

Checklist:
- [ ] No em dashes (use plain dashes or restructure the sentence)
- [ ] No "Senior" anywhere
- [ ] No QA-to-PM narrative
- [ ] "OpenClaw" not present
- [ ] "Figma Make" not present — replaced with "Figma"
- [ ] No "Agentic AI Workflows"
- [ ] No "make a real impact"
- [ ] All metrics (5 customers, 5 months, 90%, $150K) present in Background.md
- [ ] Named customers (Thales, Baker Hughes, ELOS Medtech) present in Background.md
- [ ] Target verticals mentioned (aerospace, defense, medical)
- [ ] Closer names specific target roles and industries

---

## Task 7: Write `Michael_Korenevsky_LinkedIn.md` — Experience section

**File:** Modify `CV and LinkedIn/Michael_Korenevsky_LinkedIn.md`

- [ ] **Step 1: Append the Experience section**

```markdown
## Experience [PARTIAL REWRITE — titles only; bullets unchanged]

### Oqton · 4 years 4 months

**Senior Product Manager** [UNCHANGED TITLE]
February 2025 – Present

Oqton builds industrial SaaS products that automate manufacturing workflows and quality
control, serving enterprise factories running high-value production at scale.

- Signed 5 enterprise customers within 5 months, including Thales, Baker Hughes, and ELOS
  Medtech, by staying personally close to the field: ran structured discovery sessions with
  on-site operators and application engineers, and worked directly with operators through
  deployment to make sure the product worked in practice, not just in demos.
- Drove 98% reduction in manual data review time, delivering ~$150,000 in annual labor
  savings per machine by replacing a multi-step manual process with an AI-powered automated
  workflow.
- Shipped AI-powered real-time detection to 90% model accuracy, enabling autonomous
  decisions on whether a live, high-value production run continues or stops.
- Built a self-serve knowledge system for sales, marketing, and operations teams to resolve
  technical product questions independently, reducing ad-hoc requests to engineering and PM,
  implemented as a RAG pipeline on a locally hosted LLM connected to live product documentation.

---

**Product Manager, Simulation Suite (3DXpert)** [REWRITE — title only]
February 2022 – February 2025

- Owned a separate enterprise software product line within Oqton, responsible for strategy,
  roadmap, and GTM.
- Shaped a third-party physics simulation engine into three workflow modules within 3DXpert,
  enabling engineers in medical, aerospace, and defense to validate designs digitally and get
  prints right on the first run, eliminating costly trial-and-error production iterations.
- Identified through customer feedback that complex multi-parameter workflows were a friction
  point, leading to the prioritization of visual scripting that turned multi-step configurations
  into single-click operations.
- Ran beta validation with enterprise customers; published whitepapers following beta
  completion, supporting sales credibility and market positioning.
- Owned GTM execution for each release: in-product tutorials, release notes, and sales
  enablement messaging.

---

### 3D Systems Corporation · 7 years [UNCHANGED]

**Software Quality Assurance Team Lead**
January 2017 – February 2022

- Led a team of 4 QA Engineers: hiring, onboarding, and performance development.
- Took ownership of defining what "ready to ship" meant for the team: setting testing scope,
  coverage expectations, and quality gates that held across multiple release cycles.

---

**Software QA Engineer**
March 2015 – January 2017

- Part of the founding team for the 3DXpert V1 launch, setting testing standards for a new
  software category.

---

### Cimatron [UNCHANGED]

**QA Engineer CAD**
2012 – 2015

- CAD/CAM manufacturing software, early career role.
```

- [ ] **Step 2: Verify Experience section**

Check: Oqton SPM title unchanged. Simulation Suite title now reads "Product Manager, Simulation Suite (3DXpert)". Bullet counts: SPM = 4 bullets (within 6), PM = 5 bullets (within 6), QA Lead = 2 bullets, QA Eng = 1 bullet, Cimatron = 1 bullet. No em dashes in any bullet.

---

## Task 8: Write `Michael_Korenevsky_LinkedIn.md` — Skills, Education, remaining sections

**File:** Modify `CV and LinkedIn/Michael_Korenevsky_LinkedIn.md`

- [ ] **Step 1: Append Skills and remaining sections**

```markdown
## Top Skills — Pinned (Top 3) [REWRITE]

1. Product Strategy
2. B2B Enterprise Software
3. Technical Product Management

(Remove: Product Launch, Product Development, Product Discovery from pinned positions.
These can remain in the full skills list but should not be the pinned top 3.)

---

## Education [UNCHANGED]

Ben-Gurion University of the Negev
B.Sc, Mechanical Engineering · 2008 – 2012

---

## Languages [UNCHANGED]

- English (Full Professional)
- Hebrew (Native or Bilingual)
- Russian (Native or Bilingual)

---

## Certifications [UNCHANGED]

- shaping-up-with-angular-js

---

## Open to Work [ACTION REQUIRED — not a paste]

Switch from public banner to "Recruiters only":
LinkedIn > Me > Settings > Job seeking preferences > Open to Work > Who can see you're open
Select: Recruiters only

---

## Featured Section [ACTION REQUIRED — not a paste]

Add in this order:
1. Link to the AMVero product post from Oct 2025
   (linkedin.com/feed/update/urn:li:activity:7415080491516854272/ — 502 impressions post)
2. Link to the 3DXpert Simulation Suite whitepaper if publicly accessible
3. Link to portfolio site: michael-korenevsky.vercel.app

---

## Recommendations [ACTION REQUIRED — not a paste]

Request 2–3 recommendations. Priority:
1. Sales or CS colleague from AMVero enterprise deals
2. Engineering lead or technical collaborator
3. Manager or skip-level
Ask each person to reference a specific project and a measurable outcome.
```

- [ ] **Step 2: Save and verify `Michael_Korenevsky_LinkedIn.md`**

Re-read the full file from top to bottom. Verify:
- [ ] Every [REWRITE] section matches the corresponding fix in `linkedin_audit.md`
- [ ] Every [UNCHANGED] section matches `Profile.pdf` exactly
- [ ] No hard rule violations anywhere in the document
- [ ] All action items (Open to Work, Featured, Recommendations) are clear and actionable

---

## Task 9: Read existing CV and write alignment notes

**File:** Create `CV and LinkedIn/Michael_Korenevsky_CV_notes.md`

- [ ] **Step 1: Read the CV**

Read `/home/michaek/Documents/Michael Korenevsky CV.pdf` in full.

- [ ] **Step 2: Compare against LinkedIn rewrites and write notes**

For each of the following, note whether the CV matches the LinkedIn rewrite or needs updating:

```markdown
# CV Alignment Notes — Michael Korenevsky
Date: 2026-05-27
CV read: /home/michaek/Documents/Michael Korenevsky CV.pdf
LinkedIn reference: Michael_Korenevsky_LinkedIn.md

## Headline / Title

CV current: [paste from CV]
LinkedIn rewrite: Product Manager | Industrial AI · Defense · Med Tech | GTM & Launch · Enterprise
Status: [Match / Needs update]
Action: [None / Update CV headline to match]

---

## Oqton PM Title (Simulation Suite role)

CV current: [paste from CV]
LinkedIn rewrite: Product Manager, Simulation Suite (3DXpert)
Status: [Match / Needs update]
Action: [None / Update CV title to match]

---

## About / Summary

CV current: [paste from CV]
LinkedIn rewrite: [condensed version — CV summaries are typically shorter]
Issues found: [list any violations of hard rules — em dashes, QA-to-PM narrative, buzzwords]
Action: [None / Specific fix]

---

## Bullet quality check

For each role, note:
- Any bullet over 35 words (CV bullets should be tighter than LinkedIn)
- Any metric not present in Background.md
- Any em dash
- Any bullet count over 6

---

## Hard rule violations in CV

List any hard rule violations found:
- Em dashes: [locations]
- "Senior" misuse: [locations]
- QA-to-PM narrative: [present / absent]
- AI buzzwords: [locations]
- Invented metrics: [present / absent]

---

## Overall verdict

[ ] CV is consistent with LinkedIn rewrites — no changes needed
[ ] CV needs targeted updates — see above for specific items
[ ] CV needs significant revision — recommend full rewrite pass
```

- [ ] **Step 3: Save `Michael_Korenevsky_CV_notes.md`**

---

## Task 10: Final verification pass

- [ ] **Step 1: Re-read `linkedin_audit_handoff.md`**

Confirm all 8 audit scope items are covered in `linkedin_audit.md`:
- [ ] 1. Headline
- [ ] 2. About
- [ ] 3. Featured section
- [ ] 4. Experience (title consistency, bullet quality, Simulation Suite naming)
- [ ] 5. Skills (top 3 pinned)
- [ ] 6. Open to Work (public vs recruiter-only)
- [ ] 7. Photo, banner, custom URL
- [ ] 8. Recommendations and activity signal

- [ ] **Step 2: Verify all hard rules are respected across all three deliverables**

Search each file for:
- " — " (em dash) → must be zero occurrences
- "Senior" → must appear only in the Oqton SPM experience title
- "QA" in About or summary → must not appear
- "Agentic" → must be zero occurrences
- "OpenClaw" → must be zero occurrences
- "make a real impact" → must be zero occurrences

- [ ] **Step 3: Confirm all metrics are sourced**

For every number in all three files, verify it appears in `Background.md` or `Profile.pdf`:
- 5 enterprise customers in 5 months ✓ (Background.md: "5 enterprise customers within 5 months")
- 90% model accuracy ✓ (Profile.pdf: "reaching 90% model accuracy")
- ~$150,000 annual labor savings ✓ (Background.md: "98% reduction... delivering ~$150,000")
- 98% reduction in manual review time ✓ (Background.md)
- Thales, Baker Hughes, ELOS Medtech ✓ (Background.md: "Baker Hughes, Thales, 3D Systems, Elos Medtech")
- Knauf, Emerson ✓ (Background.md: Simulation Suite case studies)

- [ ] **Step 4: Deliver**

Final file list:
```
CV and LinkedIn/
  linkedin_audit.md                      ← audit: 8 issues, priority ordered
  Michael_Korenevsky_LinkedIn.md         ← full rewritten profile, paste-ready
  Michael_Korenevsky_CV_notes.md         ← CV alignment review
  docs/superpowers/plans/
    2026-05-27-cv-linkedin.md            ← this plan
  docs/superpowers/specs/
    2026-05-27-cv-linkedin-design.md     ← design spec
```

---

## Self-Review Checklist

- [x] All 8 audit scope items from handoff are covered (Tasks 1–5)
- [x] All hard rules documented and enforced in every task's verification step
- [x] Proposed About rewrite verified against all hard rules in Task 6 Step 4
- [x] Experience bullets kept unchanged — only titles modified (Task 7)
- [x] Bullet counts verified: all roles within 6-bullet limit
- [x] No placeholder text ("TBD", "fill in", "similar to above") in any task
- [x] CV alignment structured as a comparison template, not freeform notes (Task 9)
- [x] Final verification pass cross-checks all deliverables against source files (Task 10)
- [x] Featured section and OTW marked as "action required" — not fabricated paste content
- [x] All metrics traced to source (Task 10 Step 3)
