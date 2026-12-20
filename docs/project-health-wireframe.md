# Project Health Wireframe

## Purpose

This document defines the conceptual information hierarchy and navigation affordances of Project Health. It complements `project-health-concept.md`, `project-health-information-model.md`, and `project-health-interactions.md`.

This is a structural wireframe, not a visual specification. It does not define colors, typography, spacing, icons, or technological implementation.

## Design Constraints

- Project Health provides project-wide awareness, not research editing.
- The Workspace owns focus and tab behavior; the Navigator and Inspector reflect workspace context.
- Project Health must not interrupt current research, create mandatory tasks, or evaluate research quality.
- The four information domains are **Project Overview**, **Duplicate Candidates**, **Data Consistency**, and **Research Opportunities**.
- Persons have presentation precedence over families within duplicate candidates, without suppressing family candidates.
- All substantive investigation happens in existing Person Cards or Family Cards.

## Primary View: Overview

The initial Project Health view gives an at-a-glance summary and optional routes to more detailed lists. **The following are information groups, not necessarily separate panels or tabs.**

```text
PROJECT HEALTH

Project Overview
  Persons: [count]       Families: [count]       Research Assets: [count]

Potential Duplicate Candidates            [View candidates]
  Persons: [count]       Families: [count]

Data Consistency                         [View issues]
  Currently detected issues: [count]

Research Opportunities                   [View opportunities]
  Currently identified opportunities: [count]
```

Numbers represent factual aggregates, never percentages or quality scores. Labels should describe the underlying condition without implying that the researcher must act. A zero count is a normal observed state, not a success rating.

## Detail View: Duplicate Candidates

```text
DUPLICATE CANDIDATES                                  [Back to overview]

Person candidates
  [Person A summary]  <>  [Person B summary]  [Open A] [Open B]
  [Person C summary]  <>  [Person D summary]  [Open C] [Open D]

Family candidates
  [Family A summary]  <>  [Family B summary]  [Open A] [Open B]
```

Each row describes one _potential_ match between two objects, not a confirmed duplicate. Summaries must use factual, available identifying information; missing facts remain missing rather than being inferred. Candidate confidence may be provided if produced by Duplicate Detection, but must not be presented as a determination.

- Both objects are independently accessible through ordinary workspace navigation.
- Person candidates navigate to Person Cards; family candidates navigate to Family Cards.
- Existing tabs are reused according to Workspace rules. Do not automatically open both objects or force a split view.
- No controls for **Reviewed**, **Keep Separate**, **Dismiss**, **Defer**, **Resolve**, or **Merge** are present.
- Inspecting a candidate does not change its state. Candidates disappear only when detection conditions no longer hold.

## Detail View: Data Consistency

```text
DATA CONSISTENCY                                      [Back to overview]

[Issue type]  [Factual description]  [Affected object(s)]  [Open object]
[Issue type]  [Factual description]  [Affected object(s)]  [Open object]
```

- Present the observed conflict and the affected data without asserting a correction.
- Person-owned data navigates to the Person Card; relationship data navigates to the Family Card.
- Project Health itself contains no editing or resolution actions.
- The list reflects detected conditions as project data changes.

## Detail View: Research Opportunities

```text
RESEARCH OPPORTUNITIES                                [Back to overview]

[Observable condition]  [Relevant family / person]  [Open context]
[Observable condition]  [Relevant family / person]  [Open context]
```

- Opportunities are observations, not deficiencies, tasks, or research quality judgments.
- Family-centered research navigates to Family Cards. Person Cards remain the destination for person-owned data.
- No completion, dismissal, or priority controls are provided.
- Avoid phrases such as “incomplete”, “poorly researched”, or “needs fixing”.

## Navigation and Focus

Project Health occupies one reusable, persistent, read-only Workspace tab. A request to open it reactivates that tab if it exists rather than creating another. While active, it supplies no domain object for Navigator or Inspector context.

1. The researcher explicitly opens Project Health using application navigation that remains to be specified.
2. The overview offers voluntary access to its detailed information domains.
3. From an item, the researcher may choose the relevant object; the Workspace handles activation and tab reuse.
4. The researcher's existing tabs and unsaved edits are preserved according to established Workspace rules.
5. The Navigator and read-only Inspector reflect the newly focused workspace object; Project Health does not directly set their state.
6. Returning to Project Health never marks any signal as reviewed or resolved.

No signal may automatically open Project Health, switch active tabs, or steal focus.

## Loading, Empty, and Changed Results

- **No items:** State factually that no conditions are currently detected in the relevant category. Do not describe the project as complete or healthy.
- **Results updating:** Do not imply that old counts are current. The specific loading/update presentation remains an implementation and interaction detail.
- **Candidate no longer present:** Remove it from active results when updated detection results no longer include it. Do not introduce a resolved state.
- **Unavailable navigation target:** Do not offer a broken action; the specific fallback behavior remains to be defined in the interaction and state models.

## Explicit Non-Goals

This wireframe does not define a dashboard health score, research grading, task queue, duplicate comparison window, merge assistant, mandatory review sequence, side-by-side pane arrangement, or placement of application-level navigation controls.

## Open Design Questions

- Where should the global Project Health access command be placed? It must integrate with the existing application navigation without creating a competing navigation model.
- Which concise identity fields are appropriate for a person or family candidate summary? Define these in view models, respecting available fields and data ownership.
- How should large candidate sets be filtered or grouped without implying priority or review status? Define this when designing interactions for larger data sets.

## Guiding Principle

**Project Health makes project-wide observations accessible and directs researchers back to the existing workspace. It does not become a separate place to research, edit, or resolve findings.**
