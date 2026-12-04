# Experimentation Plan

> **Module 5 · ★ Deliverable 5.** Repo file `05-experimentation/experimentation-plan.md` — part of your submission.
> Do the lab in the **Module 5 · Exercise Guide** (linked from the Module 5 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Experimentation Plan** slide of your Module 6 final deck.

## Overview

A 30-day randomized A/B test of the full One-Click Compliance Checklist v1 bundle against the current manual compliance checklist, with Frontline Drivers on the three RouteLogic pilot accounts. The test asks whether the v1 bundle cuts compliance checklist completion time enough to matter for daily time lost, without lowering Driver CSAT.

_Assumption: the pilot population supports 2,000 drivers (1,000 per arm). The repo does not record the driver count, so this has not been verified._

## What you're testing

| Element | Detail |
|---|---|
| **Feature under test** | One-Click Compliance Checklist v1, full bundle (B1a in `04-roadmap/roadmap-prd-prototype.md`) |
| **Hypothesis under test** | For Frontline Drivers, the full v1 pre-filled checklist will cut compliance checklist completion time by at least 20%, which reduces the daily time lost to workarounds, without lowering Driver CSAT. |
| **Experiment design** | A/B, randomized by driver, 50/50 split, 30 days |
| **Control** | Current manual compliance checklist: multi-screen, every field entered by the driver |
| **Variant** | Full v1 bundle: pre-filled answers, one-screen checklist, "Needs input" tags, manual fallback banner, end-of-route entry point, single submit |
| **Held constant** | App build, route and stop data, pilot accounts, release schedule, and all features outside the compliance checklist |
| **Sample** | 1,000 drivers per arm (2,000 total) |
| **Primary metric** | Average compliance checklist completion time, in minutes per driver per day. Compliance is the largest single source of attributed time lost, so it is the lead indicator for the wider daily time-lost goal. |
| **Baseline** | 14.6 min per driver per day |
| **MDE** | 20% reduction, or 2.9 min (target: 11.7 min or less per driver per day) |
| **Significance** | p < 0.05, two-sided |
| **Analysis** | Driver-day observations, clustered by driver |
| **Guardrail metric** | Driver CSAT (Compliance cluster), 5.0 scale. Baseline 2.8; must not drop below 2.8. |
| **Limits of this test** | Checklist time is a proxy. The test does not measure the other friction points in the persona's journey: taps to mark deliveries, route overrides, crashes on long routes, and offline use. |

**Decision rule (applied once, at day 30):**

1. **SHIP** if both of the following hold:
   - Variant compliance checklist time is at least 20% lower than control (11.7 min or less), at p < 0.05 two-sided.
   - Driver CSAT (Compliance) is at or above 2.8 at day 30.
2. **PIVOT** if the variant is significantly faster but by less than 20%, or the result is not significant at day 30 with 1,000 drivers per arm. Redesign the bundle and re-test. Do not ship.
3. **STOP** if Driver CSAT (Compliance) falls below 2.8 at any check during the test. This overrides any time savings.

Rules that apply throughout:
- No early stopping for significance.
- No changes to these criteria after launch.
- The 50% goal (14.6 → 7 min) is a stretch target, not part of the ship rule.

## Findings & decision _(after running it)_

_____
