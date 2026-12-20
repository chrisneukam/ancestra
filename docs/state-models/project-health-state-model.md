# Project Health State Model

## Purpose

Models the minimal UI and derived-result states of the singleton Project Health Workspace view. It deliberately does not introduce duplicate reviews, tasks, or completion states.

## Workspace View State

- `closed`: no Project Health tab open.
- `openInactive`: the single Project Health tab exists but another Workspace tab is active.
- `openActive`: the single Project Health tab is active.

`OpenProjectHealth` from `closed` creates one tab; from either open state it activates the _existing_ tab. A normal tab close returns to `closed`. Existing Person/Family tabs are not changed by opening or closing Project Health.

When `openActive`, there is **no inspectable domain object** for the Inspector. The Inspector must therefore have a neutral, object-free context rather than continuing to show potentially misleading previously focused entity details. The Workspace owns focus and the Navigator/Inspector reflect it.

## UI Navigation State

Within the open Project Health view, `activeDomain` selects `overview`, `duplicateCandidates`, `dataConsistency`, or `researchOpportunities`. This is local view navigation, not a workflow state. Selection does not modify project data or a candidate.

## Derived Result State

Each data domain can be `notLoaded`, `updating`, `current`, or `unavailable` independently. Associate current results with the project snapshot/version if the architecture provides one. Never present an outdated result as current or interpret unavailable results as zero.

## Candidate Existence

A candidate is merely **present or absent** in the latest valid detection output. Viewing, comparing, returning, or tab switching do not change that. No `pending/reviewed/dismissed/resolved` states exist.

## Data Consistency and Opportunities

These are similarly sets of currently reported conditions, not stateful tasks. Their membership changes with validated project data and their respective detectors.

## Invariants

- One Project Health tab per project workspace at most.
- Project Health is read-only, even though it occupies a Workspace tab.
- No automatic tab activation, focus stealing, or mandatory modal caused by new signals.
- The Inspector remains read-only and receives no object context from an active Project Health view.
- Existing Workspace tab reuse policy governs navigation to candidate objects.

## Open Implementation Details

Exact event names, snapshot identifiers, cancellation, concurrency, and recomputation policy must align with established project infrastructure. No persistent review data is required.
