# Project Health Event Flows

## Purpose

Defines conceptual flows for opening Project Health, navigating to domain objects, and refreshing derived information. Event labels below describe intentions, not mandated Rust/Tauri API names.

## Flow 1: Open or Reactivate Project Health

1. Researcher requests Project Health through application navigation.
2. Workspace checks for the existing singleton tab for the active project.
3. If found, Workspace activates it; otherwise Workspace creates and activates one Project Health tab.
4. Workspace updates focus to the non-entity Project Health view.
5. Navigator reflects established Workspace context rules; Inspector receives no inspectable object context.
6. Project Health displays the latest known-valid snapshot or a truthful updating/unavailable state.

No Person/Family tab is closed; no research task is started.

## Flow 2: Open One Duplicate Candidate Object

1. Researcher expands/views the Duplicate Candidates domain.
2. Researcher chooses the first or second object of a pair.
3. Project Health issues an ordinary open-object navigation request.
4. Workspace activates an existing suitable Person Card or Family Card tab or opens one using normal tab rules.
5. Workspace consumes focus; Navigator and Inspector follow the resulting focused object.
6. Candidate existence is unchanged by the navigation.

Before opening the second candidate, the researcher may preserve the first candidate's Preview Tab using normal Workspace tab persistence (for example, pinning it). Otherwise, opening a second preview may replace the first because only one Preview Tab is permitted.

A second object can be opened independently by the same navigation mechanism. Neither Project Health nor Duplicate Detection automatically pins, promotes, or opens both tabs. No forced split view, special comparison surface, or review transition occurs.

## Flow 3: Project Data Changes

1. Data changes through an established Person Card or Family Card editing operation.
2. The project data layer publishes the changed project state through its established change mechanism.
3. Relevant readers/detectors invalidate or recompute affected aggregates, duplicate pairs, consistency reports, and opportunities as appropriate.
4. Project Health receives updated _consistent_ results and reflects them whether active or when reopened.
5. A candidate disappears if the latest valid detection results no longer contain that candidate; otherwise it remains, even after researcher examination.

No signal update may replace the active tab or steal focus. The precise dependency graph, incremental computation, and scheduling remain implementation concerns.

## Flow 4: Invalidated Target

1. A Project Health result is visible, but its referenced object is deleted or otherwise no longer available before navigation.
2. Workspace resolves the target against current project data before activating it.
3. No broken or fabricated Card is opened; the affected results are refreshed or clearly reported as outdated.
4. No reviewed/resolved state is recorded.

## Flow 5: Return to Project Health

1. Researcher selects the existing Project Health tab.
2. Workspace activates that singleton tab without creating another.
3. Project Health presents current data or an explicit pending-freshness state.
4. Inspector has no entity context while Project Health is active.
5. No signal is acknowledged, dismissed, or marked complete.

## Cross-Cutting Constraints

- Extra events from detection must not interrupt research or activate Project Health automatically.
- Derived result freshness must be explicit when computation is ongoing or data is unavailable.
- Person candidates take presentation precedence over family candidates.
- All editing remains in established Cards; Project Health never changes domain data.
- Do not add independent review, dismissal, deferment, merge, approval, or task status flows.

## Follow-up Dependencies

Match the event transport and names to existing Event Flow and Workspace Interaction Rules documents before implementation. This document asserts conceptual behavior only.
