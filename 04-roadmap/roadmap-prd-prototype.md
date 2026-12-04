# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

## Roadmap

_Initiative: Velocity · Persona: Frontline Driver · Primary metric (M3): avg. daily time lost to workarounds, 31 → 15 min (−50%) · Guardrail: Driver CSAT for compliance (2.8 of 5.0) must not drop · Pilot: 4 weeks, 3 accounts, 2 eng + 1 designer + 1 CS lead._

### Scoring

Value and Effort are 1–5. Quadrant: Value 4–5 = high value; Effort 1–2 = low effort. Splits: B1 → B1a (v1, Now) + B1 (full, Next); B3 → B3a (v1, Next) + B3 (full, Later); B4 → B4a (v1 research spike, Later) + B4 (full build, Cut until the spike validates it). Now is capped at one major project plus one quick win, so B3a moved from Now to Next.

| ID | Feature | Value (1–5) | Effort (1–5) | Quadrant | Bucket | Lane | Rationale |
|---|---|---|---|---|---|---|---|
| B1a | One-Click Compliance Checklist (v1, pre-filled) | 5 | 3 | Major Project | 70 Core | Now | Targets the 14.6-min compliance step, the largest single time sink in the backlog; v1 pre-fills from route data so drivers confirm instead of typing. |
| B3a | Shift Handoff Summary, one-tap confirm (v1) | 4 | 2 | Quick Win | 70 Core | Next | Cuts the ~6.8 min/day handoff to one screen and one tap; moved from Now because the Now lane has one quick-win slot. |
| B1 | One-Click Compliance Checklist (full rollout) | 5 | 4 | Major Project | 70 Core | Next | Extends B1a beyond the pilot once pre-fill accuracy is proven; Effort 4 reflects wider integrations. |
| B3 | Shift Handoff Wizard (full guided flow) | 5 | 3 | Major Project | 70 Core | Later | Full guided handoff with an exceptions step; waits on B3a v1 feedback. Biggest backlog time saving after B1a. |
| B2 | Smart Daily Report Auto-Fill | 4 | 4 | Major Project | 10 Explore | Later | Unproven AI bet; high value only if auto-fill is accurate, and it depends on B1a's data quality. |
| B5 | Step Progress Indicator | 2 | 1 | Fill-In | 70 Core | Later | Cheap, but moves none of the four moments of misery; a distraction this quarter. |
| B6 | Driver Alert Notifications (route-change and compliance-flag pushes) | 4 | 2 | Quick Win | 20 Adjacent | Now | Drivers learn about route changes and compliance flags from a push instead of texting the dispatcher to check; low effort on existing push infrastructure. Does not fix the routing accuracy problem (BUG-2068). |
| B9 | Compliance Audit Trail Export | 3 | 2 | Fill-In | 70 Core | Cut | Serves auditors, not drivers; little effect on time lost per day, so it doesn't earn a slot this quarter. |
| B4a | Coordinator Dashboard, v1 research spike | 3 | 2 | Fill-In | 20 Adjacent | Later | Tests whether two-tap coordinator scheduling and coordination is worth building. Its value is indirect: it tells us whether coordinator work can lift driver routes and efficiency. No engineering build. |
| B4 | Mobile-First Coordinator Dashboard (full build) | 2 | 4 | Time Sinker | 20 Adjacent | Cut | Effort 4 and no direct anchor link. Revisit only if the B4a spike validates the two-tap flow and a driver-route effect. |
| B7 | Contextual AI ETA Display | 2 | 3 | Time Sinker | 70 Core | Cut | Current adoption is 11%; touches none of the four moments of misery. |
| B8 | Fleet Analytics Manager View | 2 | 4 | Time Sinker | 20 Adjacent | Cut | Executive persona, not the frontline driver; high effort. |
| B10 | In-App Coordinator Training | 2 | 3 | Time Sinker | 20 Adjacent | Cut | Coordinator onboarding; no link to driver time lost. |

**Coverage gap:** the four moments of misery in the anchors (three-tap delivery marking UXR-01/BUG-2055, route overrides UXR-05/BUG-2068, crash on long routes UXR-03/BUG-2031, blank route offline UXR-06/BUG-2050) are not covered by any backlog row. Only the handoff and compliance rows move the metric. Those four need new backlog items before they can be scored.

### Now

Two slots: one major project (first shippable version) and one quick win. Estimates are unvalidated and need the engineers' review.

- **B1a · One-Click Compliance Checklist, v1 (Major Project).** Ships: a pre-filled compliance checklist that drivers confirm and submit, on the three pilot accounts. Done: pilot is in week 4, compliance step time is measured against the 14.6-min baseline, and the Driver CSAT guardrail holds.
- **B6 · Driver Alert Notifications, route-change and compliance-flag pushes (Quick Win).** Ships: push alerts to pilot drivers when a route changes or a compliance flag is raised, using existing push infrastructure. Not in this cut: alert preferences, quiet hours, or a dispatcher-side composer. Done: pilot drivers on all three accounts receive both alert types, and dispatcher texts about route changes are compared with the pre-pilot count.

### Next

- **B1a → B1 · Full compliance checklist rollout (Major Project).** Scope: extend B1a from the three pilot accounts to all accounts once pre-fill accuracy is proven.
- **B3a · Shift Handoff Summary, v1 (Quick Win).** Scope, proposed for the designer and CS lead to confirm:
  - **Included in v1:** one screen built from the driver's route data showing stops completed, stops still open (address and sequence), and stops skipped or failed, each with a reason the driver picks from a fixed list. One "Confirm handoff" tap sends the summary to the dispatcher. The dispatcher sees a read-only summary, with nothing to fill in.
  - **Not in v1:** the multi-step guided flow, free-text notes, photos, dispatcher actions on exceptions, a receiver acknowledgment step, and offline use. The summary needs a signal, so the blank-route problem (UXR-06/BUG-2050) still applies.
  - **Done when:** pilot handoffs are submitted in-app for the whole pilot, handoff time is measured against the ~6.8 min/day baseline, and the Driver CSAT guardrail holds.

### Later

- **B3 · Shift Handoff Wizard, full guided flow (Major Project).** Outcome: a guided handoff with an exceptions step, replacing the v1 summary. Source: backlog only; waits on B3a v1 feedback before it is scoped.
- **B2 · Smart Daily Report Auto-Fill (Explore).** Outcome: drivers review a drafted daily report instead of writing one. Source: backlog only; no named requester. Depends on B1a data.
- **B5 · Step Progress Indicator (Fill-In).** Outcome: drivers see where they are in the dispatch workflow. Source: backlog only; no named requester.
- **B4a · Coordinator Dashboard v1 research spike (Fill-In).** Outcome: a go/no-go on the full dashboard, based on whether coordinators finish scheduling and coordination in two taps and whether that plausibly lifts driver routes. Scope, proposed for the designer and CS lead to confirm:
  - **Included:** a clickable prototype covering dispatch, compliance and handoff in two taps. Test it with coordinators on the three pilot accounts, timing their current and prototype flows. Write up the findings for the go/no-go.
  - **Not included:** any engineering build, production data, or routing changes.
  - **Done when:** the go/no-go memo has measured tap and time results and a stated view on the driver-route link.
  - **Lane note:** this is a Fill-In, so it sits in Later under the lane rules. It needs designer and CS lead time, not engineering. Move it up if that capacity is free.
  - **Source:** PM team decision, not a customer request; the driver-route effect is unproven.

### Cut List

| ID | Feature | Reason |
|---|---|---|
| B9 | Compliance Audit Trail Export | Serves auditors, not drivers; little effect on time lost per day, so no slot this quarter. |
| B4 | Mobile-First Coordinator Dashboard (full build) | Effort 4 and no direct anchor link. Revisit only if the B4a spike validates the flow and a driver-route effect. |
| B7 | Contextual AI ETA Display | 11% adoption and no link to any moment of misery. |
| B8 | Fleet Analytics Manager View | Executive persona; Effort 4 with no driver-time benefit this quarter. |
| B10 | In-App Coordinator Training | Coordinator onboarding; no effect on driver time lost. |

### Now lane mix (70 / 20 / 10)

Actual Now mix: **70 Core: 1 of 2 (50%) · 20 Adjacent: 1 of 2 (50%) · 10 Explore: 0.** Target is 70 / 20 / 10. The Now lane does not match it: B1a is Core (the major project) and B6 is Adjacent (the quick win), and the one Explore bet with Value 4 (B2) has Effort 4, which is too large for this pilot. I'm not padding the lane to hit the mix.

## PRD snippets

_The key elements of your simplified PRD._

**Compliance Checklist v1 (B1a)** · Author: Amanda Garcia-Waters · Status: Draft · Target: High-Fidelity Prototype

### 1. The Big Picture

**Vision:** A driver finishes the daily compliance checklist by confirming pre-filled answers in one pass, not by re-entering them.

**Press release (draft):**

Drivers on the RouteLogic Velocity pilot accounts no longer key in their compliance checklist from scratch. The checklist now fills itself from each driver's route and stop data, and the driver reviews one screen, changes only what is wrong or missing, and submits. Compliance used to take 14.6 minutes a day across several screens. Pilot drivers now confirm most answers with a single tap.

When the route data is missing or fails to load, nothing blocks the driver. Every field becomes an editable entry on the same screen, and the checklist still submits. A broken pre-fill means the driver types the answers, not that they text the dispatcher to get the checklist accepted.

**Success metrics:**
- **Primary:** average daily compliance step time, measured from checklist open to submit, goes from **14.6 min to 7 min or less** (about a 50% reduction). This is the largest share of the 31 → 15 min daily workaround target.
- **Guardrail:** Driver CSAT for the Compliance cluster (5.0 scale) must not drop below the 2.8 baseline across the 4-week, 3-account pilot.

### 2. The Details

**User stories**

1. **As a** frontline driver finishing a route, **I want** the compliance checklist pre-filled from my route and stop data, **so that** I confirm answers instead of re-entering them.
   - Given all required fields can be pre-filled, when I open the checklist, then I can submit with no edits and no more than one tap on Submit.
   - Given a field is pre-filled, when I see it, then it shows its value and a "Pre-filled" label.
2. **As a** frontline driver with one hand free in the rain, **I want** the whole checklist on one screen with one submit action, **so that** I never tap through several steps to finish it.
   - Given the checklist is open, when I look at it, then every item is visible on one screen (no multi-step wizard) and Submit is always visible.
3. **As a** frontline driver whose route data is missing or wrong, **I want** every affected field to become an editable entry on the same screen, **so that** a broken pre-fill never stops my checklist from being submitted.
   - Given a field has no source value, then it shows empty with a "Needs input" tag.
   - Given the pre-fill source fails to load, then the banner "Pre-fill unavailable, enter values" appears, all fields become editable, and Submit still works once required fields are filled.

**Screens to build (exactly 3)**

1. **Entry point: End-of-route summary.** A "Complete compliance" button on the route summary, shown once the route's last stop is complete. Shows "N items pre-filled, M need input". If pre-fill failed, shows "Manual entry needed" instead.
2. **Feature core: Checklist screen.** One screen with every compliance item. Each pre-filled item shows its value, a "Pre-filled" label, and a one-tap "Edit" control. Items with no source value show an empty field and a "Needs input" tag. A banner appears when the pre-fill is unavailable. A full-width "Submit checklist" button is always visible at the bottom.
3. **Success/confirmation.** "Checklist submitted" with the submit timestamp, the time taken, and a read-only list of each recorded value marked Pre-filled or Manual. A "Back to route" button returns to the route summary.

**Functional requirements (from Must have)**

1. At least 90% of compliance fields on pilot accounts are pre-filled from route and stop data.
2. All compliance items render on one screen. Submit is visible without scrolling on a standard phone.
3. A driver who accepts all pre-filled values can submit in one tap, with no other interaction.
4. Any field with a missing, null, or invalid pre-fill value renders as an editable field tagged "Needs input". No field is hidden.
5. If the pre-fill source fails to load, the screen switches to full manual entry within 2 seconds, and Submit remains enabled once required fields are filled.
6. Submit is never blocked by a pre-fill error. Zero submissions are rejected for a pre-fill cause.
7. Each submitted record stores start time, submit time, and the source (Pre-filled or Manual) of every field, so the pilot can measure the 14.6-minute baseline.

**Smart behaviors (If/Then)**

| Situation | Outcome |
|---|---|
| Every field has a source value from today's route and stop data | Every field shows as Pre-filled. The driver submits in one tap. |
| A field has no source value (null or empty) | The field shows empty with "Needs input". Submit stays enabled and the record marks that field as Manual. |
| A pre-filled value fails validation (for example, not in the allowed list) | The field is treated as "Needs input". The rejected value appears as a hint and is never auto-submitted. |
| The pre-fill source fails to load | All fields switch to manual entry, the banner appears, and Submit works once required fields are filled. |
| The driver edits a pre-filled value | The field is marked Manual in the record, and the original pre-filled value stays visible in the log. |
| The route has zero stops | The checklist opens in full manual mode with no values inferred. |

**Technical constraints (what not to build)**
- No external APIs. Pre-fill reads data already loaded in the app's state.
- No login or new sign-in screen. Use the driver's existing session.
- State with `useState` only. No Redux, context providers, or persistence libraries.
- No offline submit queue, no retry queue, and no new backend endpoints.
- No AI generation of values. Pre-fill copies stored values only.

### 3. The Logistics

**Features out (from Won't have)**
- Audit trail PDF export (B9, cut)
- Smart daily report auto-fill (B2, Later)
- Coordinator review queue for submitted checklists
- Offline submit and retry queue (BUG-2050, BUG-2061)
- Free-text notes
- External compliance system or API integrations

**Edge cases**
- **Submit with no signal:** the submit fails, all entered values stay on screen, and the message reads "Not sent. Tap to retry." Values are never cleared.
- **Stops still open at checklist time:** show a warning ("2 stops still open") but do not block submit, per Must have 6.
- **Long route (40+ stops, BUG-2031 threshold):** the checklist reads pre-computed counts and never loops the full stop list, so the screen does not crash.
- **Hallucination guard:** every pre-filled value must trace to a named source field. A value with no traceable source is treated as "Needs input" and is never shown as Pre-filled.

**Decision log (scope-protecting choices)**
1. **Deterministic copy, not AI generation, for pre-fill.** Compliance answers must be traceable to source data, so v1 copies stored values and never generates them. Cost: fewer fields can be pre-filled than an AI approach could cover.
2. **Never block submit on a pre-fill error.** Pre-fill failures fall back to manual entry instead of gating the driver. Cost: some manually typed values may be wrong. Mitigation: every record stores the source of each field, so the pilot can audit Manual against Pre-filled.

**Evals (targets proposed for the designer and CS lead to confirm)**
1. **Pre-fill accuracy:** at least 90% of pre-filled values are submitted without edit on pilot accounts.
2. **Time on task:** median compliance step time from checklist open to submit is 7 min or less per driver per day, down from 14.6 min.
3. **Safety triggers:** 0 submissions contain a value that cannot be traced to a source field, and 0 submissions are blocked by a pre-fill error. In forced-failure test runs, the manual fallback works in 100% of cases.

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

Prototype: `04-roadmap/prototype.html` (open locally in a browser). It walks the three Compliance Checklist v1 screens: route summary entry, the one-screen checklist with pre-filled and "Needs input" items, and the submit confirmation. A "Simulate pre-fill failure" toggle shows the manual fallback, where every field becomes an entry and submit still works.
