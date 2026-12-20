# Duplicate Detection

## Purpose

Duplicate prevention is an important data consistency objective of Ancestra.

The genealogy graph should avoid representing the same real person or family multiple times.

However, genealogy research is often incomplete and uncertain.

Ancestra must therefore assist researchers in identifying potential duplicate persons and families without interrupting research workflows.

Person duplicate detection has precedence over family duplicate detection.

---

## Core Principle

Duplicate detection is advisory, never blocking.

Ancestra may identify potential duplicates.

Ancestra must never force a resolution during data entry.

The final decision always belongs to the researcher.

A detected candidate represents a possible match, not a confirmed duplicate.

---

## Workflow Philosophy

Data entry and ongoing research have higher priority than duplicate investigation.

The following sequence is considered acceptable:

1. The researcher enters information.
2. A new person or family is created.
3. Ancestra detects a potential duplicate.
4. The candidate becomes available through Project Health.
5. Research continues uninterrupted.
6. The researcher may investigate the candidate at any time.

Duplicate detection must not introduce mandatory review steps or interrupt existing research workflows.

Investigating a candidate is always optional.

---

## Candidate Persistence

Duplicate candidates represent currently detected conditions within the genealogy project.

They are not transient UI notifications.

Duplicate candidates must remain available across:

- Tab changes.
- View changes.
- Application restarts.
- Project reloads.

Candidate visibility depends on the current results of Duplicate Detection.

A candidate remains visible while the underlying detection conditions are satisfied.

A candidate disappears automatically when those conditions are no longer satisfied.

Duplicate Detection does not maintain persistent review states.

Candidates cannot be:

- Marked as reviewed.
- Dismissed.
- Deferred.
- Marked as resolved.

A candidate may remain visible even after the researcher has determined that the objects are not duplicates.

This is intentional.

Duplicate Detection reflects the current project data, not previous researcher decisions.

No persistent dismissal or review history is maintained.

The implementation may persist detection results or recompute them as needed, provided the observable behavior remains consistent with these principles.

---

## Architecture Responsibilities

### Genealogy Engine

The Genealogy Engine is responsible for:

- Duplicate analysis.
- Similarity evaluation.
- Duplicate candidate generation.
- Identifying potential person duplicates.
- Identifying potential family duplicates.

Duplicate detection is business logic.

Duplicate detection does not belong to the user interface.

The engine identifies potential matches without determining whether two objects actually represent the same real-world entity.

### Project Health

Project Health is responsible for:

- Consuming duplicate detection results.
- Aggregating potential duplicate candidates.
- Presenting project-wide duplicate information.
- Providing entry points to affected objects.

Project Health does not:

- Perform duplicate detection.
- Determine whether candidates are actual duplicates.
- Maintain duplicate review states.
- Resolve duplicate candidates.
- Modify project data.

### User Interface

The user interface is responsible for:

- Presenting potential duplicate candidates.
- Providing navigation to the affected objects.
- Supporting comparison through existing Workspace tabs.

The user interface does not determine whether two objects represent the same real-world entity.

Duplicate Detection does not introduce dedicated resolution actions.

Any changes to the underlying project data occur through established Workspace editing operations.

---

## User Experience Requirements

Duplicate detection must never interrupt:

- Person creation.
- Family creation.
- Child entry.
- Parent entry.
- Source entry.
- Media entry.
- Other research or editing activities.

No modal dialog may be shown solely because a possible duplicate was detected.

Duplicate detection must not require immediate researcher attention.

The researcher remains in control of when and whether potential duplicates are investigated.

---

## Candidate Presentation

Potential duplicate candidates are aggregated and surfaced through Project Health.

Candidate information is advisory and non-intrusive.

Project Health provides project-wide awareness without interrupting ongoing research.

Duplicate candidates are informational signals, not mandatory tasks.

No acknowledgment or resolution is required before research can continue.

Person duplicate candidates have presentation precedence over family duplicate candidates.

Candidate confidence information may be presented when available from Duplicate Detection.

Confidence information represents detection uncertainty.

It must not be presented as confirmation that two objects are identical.

The presentation of duplicate candidates within individual Workspace contexts is not defined by this document.

---

## Workspace Integration

Potential duplicates are investigated through the existing Workspace.

### Person Duplicates

Person duplicate candidates are examined using Person Cards.

The affected persons can be opened in separate Workspace tabs for comparison.

Person Cards remain responsible for person-owned data.

Duplicate investigation does not introduce a separate person editing experience.

### Family Duplicates

Family duplicate candidates are examined using Family Cards.

The affected families can be opened in separate Workspace tabs for comparison.

The Family Card remains the primary research hub.

Relationships remain managed within the family context.

Duplicate investigation does not introduce a separate family editing experience.

### Researcher Decisions

Researchers examine the available information and independently determine whether the objects represent the same real-world entity.

The researcher may:

- Retain both objects unchanged.
- Modify existing project data.
- Delete an object through regular editing operations.

These actions are ordinary Workspace operations.

They are not duplicate-specific resolution actions.

Duplicate Detection does not provide dedicated merge or resolution workflows.

Changes to project data may affect the results of subsequent duplicate detection.

A candidate disappears from Project Health when its underlying detection conditions are no longer satisfied.

Retaining both objects without changing the relevant data may leave the candidate visible.

This behavior is intentional.

---

## Inspector Integration

The Inspector remains read-only.

It may display factual information about the currently focused object.

The Inspector does not:

- Manage duplicate review states.
- Provide duplicate resolution actions.
- Determine whether objects are duplicates.
- Replace the Workspace as the location for investigation.
- Evaluate research quality.

Duplicate investigation remains the responsibility of the researcher using the existing Workspace.

The Inspector does not become a dedicated duplicate comparison or review interface.

---

## Project Health Integration

Project Health is the primary project-wide presentation layer for duplicate candidates.

Duplicate Detection produces potential duplicate candidates.

Project Health consumes and aggregates these results.

Project Health may present:

- Total potential duplicate candidates.
- Potential person duplicates.
- Potential family duplicates.
- Candidate confidence information, where available.

Person duplicate candidates have presentation precedence over family duplicate candidates.

Project Health does not:

- Evaluate research quality.
- Assign project quality scores.
- Maintain duplicate review states.
- Resolve duplicate candidates.
- Modify project data.

Project Health provides navigation to the affected Person Cards or Family Cards.

Investigation and any subsequent data changes occur within the established Workspace experiences.

Duplicate candidates contribute to project-wide awareness.

They do not represent a measure of research quality or project completeness.

---

## Candidate Lifecycle

Duplicate candidates reflect the current results of Duplicate Detection.

Their conceptual lifecycle is deliberately minimal.

### Candidate Appears

A candidate becomes available when Duplicate Detection identifies a potential match between two existing objects.

### Candidate Remains

A candidate remains available as long as the underlying detection conditions are satisfied.

Researcher investigation does not change candidate visibility.

Opening, comparing, or inspecting objects does not create a review state.

### Candidate Disappears

A candidate disappears when the underlying detection conditions are no longer satisfied.

This may result from changes to the underlying project data.

No explicit resolution action is required.

### No Review Lifecycle

Duplicate candidates do not transition through states such as:

- Pending
- In Review
- Reviewed
- Deferred
- Dismissed
- Resolved

Duplicate Detection describes potential matches in the current project data.

It does not track the researcher's investigation history.

---

## Future Considerations

Future versions may introduce improvements to duplicate candidate detection, including:

- Fuzzy matching.
- Phonetic matching.
- Advanced similarity scoring.
- Additional candidate comparison information.

These capabilities must preserve the established responsibility boundaries.

Duplicate Detection identifies potential matches.

Project Health aggregates candidate information.

The Workspace provides the environment for investigation and data editing.

The Inspector remains read-only.

The researcher retains full control over decisions.

Future detection improvements must not introduce mandatory review workflows or automatic duplicate resolution.

---

## Guiding Principle

Duplicate Detection exists to help researchers recognize potentially duplicated persons and families.

It provides information, not instructions.

It identifies possibilities, not conclusions.

It supports research without interrupting it.

The researcher decides whether and how to act.

Duplicate Detection observes the genealogy project.

It does not control the research process.
