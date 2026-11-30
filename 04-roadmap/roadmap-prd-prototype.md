# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

## Roadmap

_Initiative: Velocity · Persona: Frontline Driver · Primary metric (M3): avg. daily time lost to workarounds, 31 → 15 min (−50%) · Guardrail: NPS must not drop · Pilot: 4 weeks, 3 accounts, 2 eng + 1 designer + 1 CS lead._

### Scoring

Value and Effort are 1–5. Quadrant: Value 4–5 = high value; Effort 1–2 = low effort. Splits: B1 → B1a (v1, Now) + B1 (full, Next); B3 → B3a (v1, Now) + B3 (full, Next).

| ID | Feature | Value (1–5) | Effort (1–5) | Quadrant | Bucket | Lane | Rationale |
|---|---|---|---|---|---|---|---|
| B1a | One-Click Compliance Checklist (v1, pre-filled) | 5 | 3 | Major Project | 70 Core | Now | Targets the 14.6-min compliance step, the largest single time sink in the backlog; v1 pre-fills from route data so drivers confirm instead of typing. |
| B3a | Shift Handoff Summary, one-tap confirm (v1) | 4 | 2 | Quick Win | 70 Core | Now | Cuts the ~6.8 min/day handoff to one screen and one tap; a direct contribution to the 31 → 15 min workaround metric. |
| B1 | One-Click Compliance Checklist (full rollout) | 5 | 4 | Major Project | 70 Core | Next | Extends B1a beyond the pilot once pre-fill accuracy is proven; Effort 4 reflects wider integrations. |
| B3 | Shift Handoff Wizard (full guided flow) | 5 | 3 | Major Project | 70 Core | Next | Full guided handoff with an exceptions step; biggest backlog time saving after B1a. |
| B2 | Smart Daily Report Auto-Fill | 4 | 4 | Major Project | 10 Explore | Later | Unproven AI bet; high value only if auto-fill is accurate, and it depends on B1a's data quality. |
| B5 | Step Progress Indicator | 2 | 1 | Fill-In | 70 Core | Later | Cheap, but moves none of the four moments of misery; a distraction this quarter. |
| B6 | Driver Alert Notifications | 3 | 2 | Fill-In | 20 Adjacent | Later | Route-change pushes might reduce dispatcher texts, but they don't fix the routing accuracy problem (BUG-2068). |
| B9 | Compliance Audit Trail Export | 3 | 2 | Fill-In | 70 Core | Later | Serves auditors, not drivers; little effect on time lost per day. |
| B4 | Mobile-First Coordinator Dashboard | 2 | 4 | Time Sinker | 20 Adjacent | Cut | Coordinator surface, not the frontline driver; high effort for no anchor. |
| B7 | Contextual AI ETA Display | 2 | 3 | Time Sinker | 70 Core | Cut | Current adoption is 11%; touches none of the four moments of misery. |
| B8 | Fleet Analytics Manager View | 2 | 4 | Time Sinker | 20 Adjacent | Cut | Executive persona, not the frontline driver; high effort. |
| B10 | In-App Coordinator Training | 2 | 3 | Time Sinker | 20 Adjacent | Cut | Coordinator onboarding; no link to driver time lost. |

**Coverage gap:** the four moments of misery in the anchors (three-tap delivery marking UXR-01/BUG-2055, route overrides UXR-05/BUG-2068, crash on long routes UXR-03/BUG-2031, blank route offline UXR-06/BUG-2050) are not covered by any backlog row. Only the handoff and compliance rows move the metric. Those four need new backlog items before they can be scored.

### Now

Two slots: one major project (first shippable version) and one quick win. Estimates are unvalidated and need the engineers' review.

- **B1a · One-Click Compliance Checklist, v1 (Major Project).** Ships: a pre-filled compliance checklist that drivers confirm and submit, on the three pilot accounts. Done: pilot is in week 4, compliance step time is measured against the 14.6-min baseline, and the NPS guardrail holds.
- **B3a · Shift Handoff Summary, one-tap confirm (Quick Win).** Ships: one screen summarizing done stops, open stops and exceptions, with a single confirm tap, in the pilot by week 2. Done: pilot handoffs are logged in-app and the handoff step is measured against the ~6.8 min/day baseline.

### Next

- **B1 · Full compliance checklist rollout.** Scope: extend B1a from the three pilot accounts to all accounts once pre-fill accuracy is proven.
- **B3 · Shift Handoff Wizard (full).** Scope: the guided handoff flow with an exceptions step, replacing the v1 summary.

### Later

- **B2 · Smart Daily Report Auto-Fill (Explore).** Outcome: drivers review a drafted daily report instead of writing one. Source: backlog only; no named requester. Depends on B1a data.
- **B5 · Step Progress Indicator (Fill-In).** Outcome: drivers see where they are in the dispatch workflow. Source: backlog only; no named requester.
- **B6 · Driver Alert Notifications (Fill-In).** Outcome: fewer dispatcher texts about route changes. Source: backlog; loosely related to the texting workaround in UXR-01.
- **B9 · Compliance Audit Trail Export (Fill-In).** Outcome: one-click PDF of compliance records for regulatory audits. Source: backlog; serves the team's compliance-friction goal, not a named customer request.

### Cut List

| ID | Feature | Reason |
|---|---|---|
| B4 | Mobile-First Coordinator Dashboard | Serves coordinators, not the frontline driver; Effort 4 for no anchor link. |
| B7 | Contextual AI ETA Display | 11% adoption and no link to any moment of misery. |
| B8 | Fleet Analytics Manager View | Executive persona; Effort 4 with no driver-time benefit this quarter. |
| B10 | In-App Coordinator Training | Coordinator onboarding; no effect on driver time lost. |

### Now lane mix (70 / 20 / 10)

Actual Now mix: **70 Core: 2 of 2 (100%) · 20 Adjacent: 0 · 10 Explore: 0.** Target is 70 / 20 / 10. The Now lane does not match it because no Adjacent item scored well enough, and the one Explore bet with Value 4 (B2) has Effort 4, which is too large for this pilot. I'm not padding the lane to hit the mix.

## PRD snippets

_The key elements of your simplified PRD._

_____

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

_[screenshot or link to your prototype]_
