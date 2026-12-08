# Experimentation Plan (Module 5)

## Get your documents ready
- **From M3, your hypothesis sentence:** Based on the compliance workflow taking 14.6 minutes against a 3-minute benchmark, a 23-percentage-point funnel drop-off between route assignment and compliance, and a Coordinator Compliance CSAT of 2.2/5, I believe that simplifying compliance through a single pre-filled, reviewable checklist for fleet coordinators will reduce operational friction and increase workflow completion, as measured by a 26% relative increase in Compliance Workflow Completion Rate, from 67.6% to at least 85%.

I will protect Manager Compliance CSAT at or above 3.9/5 and will make a go/no-go decision after a four-week validation period across three enterprise accounts.
- **From M3, your primary success metric & guardrail metric:** Compliance Workflow Completion Rate, guardrail: Manager Compliance CSAT
- **From M4, the feature you scoped in your PRD this is what you're testing:** B1 - one-click compliance checklist

## Define your experiment parameters
- **Feature under test pull from your M4 PRD:** B1 — One-Click Compliance Checklist. A single pre-filled, editable compliance form that enables coordinators to review, correct and submit mandatory compliance checks in one click.
- **Persona pull your M2 persona:** A fleet coordinator responsible for coordinating drivers, managing route changes and monitoring delivery progress, whose goal is to maintain efficient daily operations without unnecessary administrative friction.
- **Expected outcome the behaviour change you expect, from your M3 hypothesis:** More fleet coordinators successfully complete mandatory compliance checks within RouteLogic after assigning routes, rather than abandoning the workflow or relying on manual workarounds.
- **Primary success metric the one number that defines success, from M3:** Compliance Workflow Completion Rate ≥85%. Measured as the percentage of eligible route-assignment workflows followed by a successfully submitted compliance checklist.
- **Baseline rate today's rate of your primary metric, from your M3 data:** 67.6% (estimated). Derived from the M3 funnel: 48% reaching compliance ÷ 71% reaching route assignment. The target represents a 17.4-percentage-point increase, or approximately 26% relative improvement.
- **Guardrail metric & boundary what must not break, and how far it can move before you investigate:** Manager Compliance CSAT ≥3.9/5. No decline from the existing baseline is acceptable. Any observed score below 3.9 triggers investigation before scaling.
- **Minimum Detectable Effect (MDE) the smallest improvement worth shipping, your floor:** +10 percentage points, from 67.6% to 77.6% Compliance Workflow Completion Rate. This represents a 14.8% relative improvement and is the proposed minimum improvement worth shipping.
- **Sample size per arm use the calculator in the builder, baseline + MDE:** 312 independent observations per arm, approximately 624 in total, assuming a 67.6% baseline, 10-percentage-point MDE, 80% statistical power and a two-sided significance test.
- **Traffic split & test duration 50/50 standard · cover ≥ 2 weekly cycles:** 50/50 split over four weeks across three enterprise accounts. Randomize at coordinator level within each account, keeping group assignments consistent throughout the experiment.
- **Significance threshold p < 0.05 is standard, explain any deviation:** p < 0.05, with 95% confidence and 80% statistical power. No deviation from the standard threshold is proposed.

## Define your control and variant
- **Control (A) the current experience, reference your M2 moment of misery and M3 funnel/workflow data:** Fleet coordinators continue using the existing compliance checklist after assigning routes, without any changes to the current interface or workflow.

Moment of Misery (M2): After assigning routes, the coordinator faces a cumbersome compliance workflow involving unnecessary manual effort, interrupting daily operations and contributing to workflow abandonment.
- **Variant (B) your single change, copy the relevant screens & functional requirements from your M4 PRD:** Introduce B1 as the single feature-level change: replace the existing compliance workflow with a consolidated, pre-filled, editable checklist that enables one-click submission while preserving mandatory compliance controls.
Screen 1 — Today's Fleet
Entry pointAssigned route summary, driver details, pending compliance status and checklist CTA.




Screen 2 — Compliance Checklist
Core interventionPre-filled operational data, editable fields, mandatory checks, inline validation and one-click submission.




Screen 3 — Compliance Complete
Completion stateCompleted status, route summary and return-to-fleet CTA.
- **Isolation check, what has NOT changed? list everything identical between arms (app version, recommendation engine, notifications, onboarding). If something changed inadvertently, your test is compromised.:** The only experimental difference must be the compliance checklist experience. All other product functionality and operating conditions should remain consistent between both groups.

## Formalize your hypothesis & shipping criteria
- **Your hypothesis (filled in):** I believe that the One-Click Compliance Checklist (B1) for fleet coordinators will result in increased compliance workflow completion and reduced operational friction, as measured by a 26% relative increase in Compliance Workflow Completion Rate, from an estimated 67.6% to at least 85%, within four weeks across three enterprise accounts.

We will protect Manager Compliance CSAT at or above 3.9/5 throughout the test.
- **Your shipping criteria (filled in):** SHIP: We will ship if Compliance Workflow Completion Rate improves by at least 10 percentage points (MDE) compared with the control group, with statistical significance (p < 0.05), and Manager Compliance CSAT remains at or above 3.9/5 after four weeks.

ITERATE: We will iterate if the direction is positive but the improvement is below the MDE, provided the guardrail remains intact.

KILL: We will kill the current solution if sufficiently powered results demonstrate no meaningful improvement or a negative impact on Compliance Workflow Completion Rate.

INCONCLUSIVE: We will withhold the shipping decision if the required sample size or statistical significance is not achieved.

GUARDRAIL BREACH: We will pause and investigate if Manager Compliance CSAT falls below 3.9/5 or mandatory compliance integrity is compromised.

READ DATE: The read date is fixed at the end of the four-week test period. No efficacy results will be reviewed before this date, except for ongoing safety, guardrail and experiment-integrity monitoring.
- **Hardest parameter to define, and did it change your hypothesis? quick debrief:** Minimum Detectable Effect (MDE) because it required balancing business value, statistical feasibility and the limited capacity of our four-week experiment across three enterprise accounts.
