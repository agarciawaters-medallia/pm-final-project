# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

## Roadmap

_Initiative: Velocity · Persona: Frontline Driver · Primary metric (M3): avg. daily time lost to workarounds, 31 → 15 min (−50%) · Guardrail: NPS must not drop · Pilot: 4 weeks, 3 accounts, 2 eng + 1 designer + 1 CS lead._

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

- **B1a · One-Click Compliance Checklist, v1 (Major Project).** Ships: a pre-filled compliance checklist that drivers confirm and submit, on the three pilot accounts. Done: pilot is in week 4, compliance step time is measured against the 14.6-min baseline, and the NPS guardrail holds.
- **B6 · Driver Alert Notifications, route-change and compliance-flag pushes (Quick Win).** Ships: push alerts to pilot drivers when a route changes or a compliance flag is raised, using existing push infrastructure. Not in this cut: alert preferences, quiet hours, or a dispatcher-side composer. Done: pilot drivers on all three accounts receive both alert types, and dispatcher texts about route changes are compared with the pre-pilot count.

### Next

- **B1a → B1 · Full compliance checklist rollout (Major Project).** Scope: extend B1a from the three pilot accounts to all accounts once pre-fill accuracy is proven.
- **B3a · Shift Handoff Summary, v1 (Quick Win).** Scope, proposed for the designer and CS lead to confirm:
  - **Included in v1:** one screen built from the driver's route data showing stops completed, stops still open (address and sequence), and stops skipped or failed, each with a reason the driver picks from a fixed list. One "Confirm handoff" tap sends the summary to the dispatcher. The dispatcher sees a read-only summary, with nothing to fill in.
  - **Not in v1:** the multi-step guided flow, free-text notes, photos, dispatcher actions on exceptions, a receiver acknowledgment step, and offline use. The summary needs a signal, so the blank-route problem (UXR-06/BUG-2050) still applies.
  - **Done when:** pilot handoffs are submitted in-app for the whole pilot, handoff time is measured against the ~6.8 min/day baseline, and the NPS guardrail holds.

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

_____

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

_[screenshot or link to your prototype]_
