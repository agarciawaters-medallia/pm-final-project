# Roadmap, PRD & Prototype (Module 4)

## Your strategic anchors
- **Persona (M2), who are you solving for?:** Frontline Driver — a delivery driver on a daily route, often handling packages in bad weather with one hand free.
- **Primary success metric (M3), your leading indicator:** Avg. daily time lost to workarounds - 50% reduction, from 31 min to 15 min per day
- **Moment of misery (M2), the specific friction blocking the goal:** Taps: Marking a stop delivered takes three taps across three screens. Drivers have started texting their dispatcher instead (UXR-01; BUG-2055).
Routing accuracy: Optimized routes send drivers down closed roads and ignore loading docks and one-way streets. One driver overrides the route every day (UXR-05; BUG-2068).
Availability: The app crashes on longer routes and loses every remaining stop, costing up to twenty minutes while the office reads the list aloud (UXR-03; BUG-2031). In low-signal areas the stop list does not load and the route is blank (UXR-06; BUG-2050).
- **Guardrail metric (M3), what must not drop or break:** NPS - Must not drop from current baseline

## Scan the backlog & set a human baseline
- **My instinctive highest-impact picks before Claude (2 to 3 feature IDs + why they move my M3 metric):** B1 - reduces administrative overhead and proven highest total time savings. B6 - improves driver confidence in following latest route updates. B3 - shift handoff ensures accurate next shift and saves time for drivers & coordinators

## Override with your evidence
- **Where did you override Claude? (feature + old vs. new score or lane + why):** Increase the value and move up the Driver Alert Notifications that were pushed to 'later' - these can have a key impact early on in improving driver trust in following their assigned route and receiving timely route updates. I also increased an moved around a few items to deprioritize the compliance audit which has value but less impact on my persona
- **Did Claude over-value a Sales/Eng request your M2 interviews don’t support?:** Most of the Sales / CS requests weren't over valued but actually placed in the cut list except for the Compliance Audit Trail export which is still in the Later column
- **Did it underweight something your M3 cohort/funnel data strongly supports?:** Increase the value and move up the Driver Alert Notifications that were pushed to 'later' - these can have a key impact early on in improving driver trust in following their assigned route and receiving timely route updates

## Check the roadmap before you ship
- **My Now lane: one major project + one quick win, and what each ships:** My now lane now has the One-click Compliance Checklist v1 as the major project + Driver Alert Notifications as a quick win
- **My 70 / 20 / 10 check: mix reported in the file matches what I intend to ship:** Now is a 50/50 mix given a later Core initiative as a major project leaving room for one smaller Adjacent quick win
- **What I cut, and the “no” I’m protecting the scope from:** I cut the Compliance Audit trail from the Later to the Cut list - it serves a specific use case that would have the least impact on the total number of users and has no impact on our frontline driver
- **My Later backlog: explore bets and requests I’m parking, and where each came from:** Later will include a full flow after the v1 of the Shift Handoff wizard and the daily report auto fill. The Step Progress Indicator is a fill in but could be a quick win if there is extra capacity in an upcoming sprint. We'll need to further explore the mobile first coordinator dashboard to validate assumptions of downstream benefits for drivers based on improvements to coordinator upstream workflows
