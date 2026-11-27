# SignalPath Experiment Lab

## Track
Track 01 — Test Something Real.

## One-sentence pitch
SignalPath helps developer tools discover which onboarding path gets a new builder to their first meaningful success, then rolls out the winning experience through Flagsmith.

## Experiment design
- **Flag:** `onboarding_path` (multivariate: `guided` or `direct`)
- **Hypothesis:** guided goal-based setup yields a higher `first_project_created` conversion rate than a direct dashboard.
- **Primary metric:** `first_project_created` within the same visit.
- **Allocation:** 50/50; exclude returning users and internal testers.
- **Guardrail:** time to first action, so a conversion uplift cannot hide a frustrating experience.

## Live integration

SignalPath uses a client-side Flagsmith environment ID to identify a persistent anonymous visitor, evaluate `onboarding_path` at render time, record an exposure, and send `first_project_created` only after the first project action. Never add a server or master API key to this static app.

## Why it can win
This is intentionally small enough to complete, but the experiment is the product: a crisp decision, a core Flagsmith flag, a measurable event, explainable results, and an approval-gated rollout. It targets a real and expensive problem for every developer-tool team: activation.

## Build order
1. Create the flag and experiment in Flagsmith.
2. Replace the demo assignment with Flagsmith SDK evaluation.
3. Send the primary event from both variants.
4. Run reproducible scripted traffic with an intentionally plausible lift.
5. Capture the Bayesian probability, choose the winner, and toggle it to 100% only after human approval.
6. Record a 2–3 minute demo with the exact journey: hypothesis → variants → events → results → rollout.

## Demo narrative
“Developer tools lose new users before their first win. We did not guess which onboarding works. Flagsmith assigned each visitor one of two paths, captured a first-project event, and identified the more effective path. We then used the same flag to ship that winner safely.”
