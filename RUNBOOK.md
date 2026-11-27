# SignalPath experiment runbook

## Hypothesis

New builders assigned to `guided` will create a first project more often than those assigned to `direct`, without harming time to first action.

## Configure Flagsmith

Connect a warehouse in Flagsmith, then create a multivariate `onboarding_path` flag with keyed `guided` and `direct` variations at 50/50. Create the primary metric with the case-sensitive event `first_project_created`, aggregation `occurrence`, and direction `up`. Create the experiment but start it only after the application reports **FLAGSMITH LIVE** and you have verified events.

## Connect the app

1. Fill `dist/config.js` with a **client-side environment key**. Never put a server or master API key in this app.
2. Verify that the page identifies an anonymous UUID before it evaluates `getExperimentFlag('onboarding_path')`.
3. Click the project action and verify `trackEvent('first_project_created')` and exposure events in the warehouse.
4. For self-hosted Flagsmith, set `eventsApiUrl` to the API address ending in `/api/`.

## Honest, reproducible traffic

The hackathon allows simulated visits. State that fact in the README and demo. Give every simulation a distinct identity, retain the raw visit count, and do not change allocations while the experiment is live.

## Two-minute demo

1. Problem and hypothesis.
2. Both flag-controlled variants.
3. Identity, exposure, and conversion instrumentation.
4. Experiment result and probability of winning.
5. Explicit human approval of a 100% rollout plus instant rollback.
