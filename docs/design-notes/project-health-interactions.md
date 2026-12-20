# Project Health Interactions

## Purpose

This document defines the interaction behavior of Project Health within the Ancestra research workspace.

It describes how researchers access project-wide information, navigate to relevant objects, investigate potential duplicate candidates, and return to their existing research context.

The document focuses on interaction responsibilities and behavioral rules.

It does not define visual design, component layouts, or implementation details.

---

## Core Interaction Principle

Project Health provides awareness without interrupting research.

It is an entry point into existing research and editing experiences, not an independent research environment.

Project Health may direct attention toward relevant objects, but it does not require researchers to investigate or resolve any reported condition.

The researcher always controls when and whether to act.

Project Health must preserve the established responsibilities:

- Workspace = Edit
- Navigator = Traverse
- Inspector = Inspect
- Project Health = Project-wide Awareness

Project Health must not introduce competing interaction models for existing workspace operations.

---

## Interaction Responsibilities

### Project Health

Project Health is responsible for:

- Providing access to project-wide information.
- Presenting aggregated project signals.
- Allowing researchers to explore identified conditions.
- Providing navigation to affected objects.
- Reflecting changes in the underlying project data.

Project Health does not:

- Modify project data.
- Perform research.
- Resolve consistency issues.
- Resolve duplicate candidates.
- Manage duplicate review states.
- Interpret evidence.
- Evaluate research quality.

### Workspace

The Workspace remains responsible for:

- Opening and displaying research objects.
- Managing object tabs.
- Supporting object inspection and comparison.
- Editing project data through established editing surfaces.
- Maintaining the active research context.

Project Health must respect existing Workspace interaction and navigation rules.

### Navigator

The Navigator remains responsible for traversing project objects and reflecting the current workspace context.

Navigation initiated from Project Health must integrate with the existing navigation model.

Project Health must not introduce a competing object navigation system.

### Inspector

The Inspector remains read-only and context-sensitive.

It reflects the currently focused workspace object.

Project Health does not use the Inspector to manage project-wide conditions or duplicate review activities.

---

## Accessing Project Health

Researchers must be able to access Project Health without losing their existing research context.

Opening Project Health must not:

- Close existing object tabs.
- Discard unsaved changes.
- Modify the current research objects.
- Trigger mandatory review activities.
- Replace the researcher's existing workspace state.

Project Health is a singleton, read-only, non-entity Workspace tab for the active project workspace.

Opening Project Health activates the existing Project Health tab if one is already open; otherwise, it creates exactly one persistent Project Health tab. It must never create a Preview Tab or a second Project Health tab.

When Project Health is active, the Workspace owns focus without an inspectable domain object context. The Navigator has no focused graph object and the Inspector has no object-specific content; neither retains an independent previous object context.

The specific application command or control used to access Project Health is not defined by this document. It must integrate with the established Workspace navigation model.

---

## Leaving Project Health

Researchers may leave Project Health at any time by navigating to or activating another Workspace tab. The Project Health tab remains available for reuse until explicitly closed.

Leaving Project Health does not require:

- Acknowledging signals.
- Resolving inconsistencies.
- Investigating duplicate candidates.
- Completing research opportunities.

Project Health does not maintain an interaction completion state.

Returning to an existing research context must follow the established Workspace navigation and focus rules.

---

## Project Overview Interactions

Project Overview provides access to aggregated project information.

Researchers may inspect available project-wide information without initiating an editing operation.

Aggregated information may provide entry points into the corresponding information domains:

- Duplicate Candidates
- Data Consistency
- Research Opportunities

Exploring an information domain does not modify project data.

No domain requires explicit acknowledgment or completion.

---

## Duplicate Candidate Interactions

### General Behavior

Duplicate candidates represent potential matches identified by Duplicate Detection.

They are informational signals.

Project Health presents these candidates without requiring researcher action.

Researchers may investigate a candidate at any time.

A candidate remains available while its underlying detection conditions are satisfied.

Opening or inspecting a candidate does not change its state.

Project Health does not maintain review history or resolution status.

### Candidate Types

Duplicate Detection supports:

- Person-to-person candidates.
- Family-to-family candidates.

Person duplicate candidates have presentation precedence over family duplicate candidates.

Both types follow the same general interaction principles.

### Candidate Navigation

Each duplicate candidate references two existing project objects.

Researchers must be able to navigate to both objects using their established workspace representations.

Navigation targets depend on the candidate type:

- Person candidates navigate to Person Cards.
- Family candidates navigate to Family Cards.

Project Health does not introduce a separate duplicate comparison interface.

### Person Duplicate Investigation

When investigating a potential person duplicate:

1. The researcher selects a person duplicate candidate.
2. The affected persons are available as navigation targets.
3. The researcher opens the relevant Person Cards in the Workspace.
4. Both persons can be inspected using separate Workspace tabs.
5. The researcher compares the available information.
6. The researcher independently decides whether any changes are appropriate.

The Person Card remains responsible for person-owned data.

Relationship investigation remains associated with the relevant family context.

Project Health does not provide duplicate-specific editing actions.

### Family Duplicate Investigation

When investigating a potential family duplicate:

1. The researcher selects a family duplicate candidate.
2. The affected families are available as navigation targets.
3. The researcher opens the relevant Family Cards in the Workspace.
4. Both families can be inspected using separate Workspace tabs.
5. The researcher compares the available family contexts.
6. The researcher independently decides whether any changes are appropriate.

The Family Card remains the primary research hub.

Relationships remain managed within Family Cards.

Project Health does not introduce a separate family comparison or editing experience.

### Comparison Behavior

Duplicate comparison uses existing Workspace capabilities.

Both candidate objects must be accessible without requiring a dedicated review interface.

The established Workspace model permits only one Preview Tab at a time. Opening the second candidate as a new preview may replace the first candidate's preview.

To compare both candidates across tabs, the researcher may preserve the first candidate's tab using the existing tab persistence mechanism (for example, pinning it) before navigating to the second candidate. This is a normal Workspace action, not a duplicate-specific review operation.

The researcher may then switch between the corresponding Workspace tabs. No special comparison mode or automatic promotion is introduced.

Project Health must not require a particular comparison sequence.

Opening both objects must respect the established Workspace tab management rules.

Existing object tabs should be reused according to those rules.

Duplicate investigation must not introduce unnecessary tabs or automatic tab proliferation.

This document does not require simultaneous side-by-side rendering of multiple tabs.

### Researcher Decisions

After investigating a candidate, the researcher may:

- Retain both objects unchanged.
- Modify relevant project data.
- Delete an object through existing editing operations.

These are regular Workspace operations.

They are not duplicate-specific resolution actions.

Project Health does not provide:

- Mark as Reviewed.
- Keep Separate.
- Dismiss Candidate.
- Resolve Later.
- Mark as Resolved.
- Merge Duplicate.

No explicit decision must be recorded.

### Candidate Visibility After Investigation

Investigating a candidate does not change its visibility.

A candidate may remain visible even when the researcher has determined that the objects are not duplicates.

This behavior is intentional.

Candidate visibility depends on Duplicate Detection results, not on previous researcher decisions.

No persistent dismissal or review history is maintained.

---

## Data Consistency Interactions

Data Consistency presents objective conditions detected within the project.

Researchers may inspect reported inconsistencies and navigate to the affected objects.

Project Health does not modify data or provide dedicated correction interfaces.

Corrections occur through established Workspace editing operations.

### Navigation

When a consistency issue references identifiable project objects, Project Health may provide navigation to those objects.

The destination must correspond to the ownership of the affected data.

Examples:

- Person-owned data leads to the relevant Person Card.
- Relationship data leads to the relevant Family Card.

Project Health must not bypass established data ownership rules.

### Investigation

Researchers inspect the affected objects within the Workspace.

The presence of a consistency issue does not automatically authorize data changes.

The researcher determines whether and how the underlying data should be modified.

No mandatory correction workflow is introduced.

### Issue Visibility

Consistency issues reflect currently detected conditions.

When the underlying condition no longer exists, the corresponding issue must no longer appear as an active condition.

Project Health does not require manual acknowledgment before an issue disappears.

---

## Research Opportunity Interactions

Research Opportunities identify situations where additional investigation may be useful.

They do not represent errors or incomplete tasks.

Researchers may explore an opportunity and navigate to the relevant research context.

### Navigation

Research opportunities should lead to the appropriate existing workspace context.

Family-related opportunities lead to Family Cards.

Person-related information may lead to Person Cards when person-owned data is relevant.

Research involving relationships and evidence remains centered around families.

### Investigation

The researcher determines whether additional investigation is worthwhile.

Project Health does not prescribe:

- Research priorities.
- Required evidence.
- Mandatory data completion.
- Research quality targets.
- Completion criteria.

Research opportunities do not require acknowledgment or resolution.

### Opportunity Visibility

Research opportunities reflect observable project conditions.

Their presence does not imply poor research quality.

An opportunity may disappear when its underlying conditions no longer apply.

A researcher may also intentionally leave an opportunity unchanged.

Neither situation represents success or failure.

---

## Workspace Navigation Rules

### Context Preservation

Navigation initiated from Project Health must preserve unrelated research context.

Project Health must not:

- Close unrelated Workspace tabs.
- Reset existing editing contexts.
- Discard unsaved changes.
- Replace unrelated objects unnecessarily.
- Modify project data as a side effect of navigation.

### Tab Management

Project Health navigation follows established Workspace tab management rules.

When an object is already available in a suitable existing tab, navigation should reuse that tab according to the established rules.

When an additional tab is necessary, it must be created through the normal Workspace interaction model.

Project Health does not own a separate tab system.

### Focus Management

The Workspace remains responsible for focus.

When navigation activates a Person Card or Family Card:

- The Workspace establishes the active object.
- The Navigator reflects the active workspace context.
- The Inspector reflects the currently focused object.

Project Health must not independently control Navigator or Inspector state.

### Returning to Project Health

Researchers must be able to return to Project Health without discarding their existing research context.

Returning to Project Health does not change duplicate candidate states or acknowledge project signals.

The specific return navigation mechanism follows the established application navigation model.

---

## Data Change Reactions

Project Health reflects the current state of the genealogy project.

Changes to project data may affect:

- Project Overview aggregations.
- Duplicate candidates.
- Consistency issues.
- Research opportunities.

Project Health must reflect updated information without requiring explicit review completion actions.

### Duplicate Candidate Updates

When relevant project data changes, Duplicate Detection may produce different candidate results.

Project Health must reflect the currently available results.

A candidate appears when the detection conditions are satisfied.

A candidate disappears when the detection conditions are no longer satisfied.

Editing data does not automatically indicate that a duplicate was intentionally resolved.

### Consistency Updates

Changes to project data may introduce or eliminate consistency issues.

Project Health reflects the updated set of detected conditions.

No manual resolution status is required.

### Research Opportunity Updates

Changes to persons, families, relationships, or Research Assets may affect research opportunity signals.

Project Health reflects the resulting project conditions.

Research opportunities remain informational.

### Update Behavior

Project Health must not require users to manually synchronize or acknowledge project changes.

The implementation must prevent outdated information from being presented as current.

The exact update mechanism, including event propagation, recomputation, and caching, is outside the scope of this document.

---

## Non-Interruptive Behavior

Project Health must not interrupt ongoing research.

In particular, detection or changes in project-wide signals must not automatically:

- Open Project Health.
- Change the active Workspace tab.
- Move focus away from the current research context.
- Display mandatory resolution dialogs.
- Require acknowledgment.
- Block editing operations.

Project Health information remains available for voluntary investigation.

The researcher decides when to access it.

---

## Interaction Boundaries

### No Independent Editing

Project Health is not an editing surface.

All project data modifications occur through established Workspace experiences.

### No Review State Management

Project Health does not maintain review states for duplicate candidates, consistency issues, or research opportunities.

Such signals represent observable project conditions rather than managed tasks.

### No Automatic Decisions

Project Health does not determine:

- Whether two objects represent the same real-world entity.
- Which object should be retained.
- Whether a research opportunity should be pursued.
- Whether evidence is sufficient.
- Whether research is complete.

### No Research Quality Evaluation

Project Health aggregates information without evaluating genealogical research quality.

It must not introduce completion scores, research health indicators, or quality judgments.

---

## Explicit Non-Goals

This interaction model does not define:

- Visual layouts.
- Dashboard components.
- Navigation control placement.
- Dedicated duplicate comparison views.
- Duplicate merging workflows.
- Duplicate review states.
- Research task management.
- Automated correction workflows.
- Evidence quality assessment.
- Project quality scoring.
- Implementation-specific update mechanisms.

These concerns are either outside the responsibility of Project Health or require separate design decisions.

---

## Guiding Principle

Project Health makes project-wide conditions visible.

It does not create obligations.

It provides navigation to existing research contexts.

It does not replace those contexts.

It reflects changes in project data.

It does not judge the researcher's decisions.

The researcher remains in control of investigation, interpretation, and editing.
