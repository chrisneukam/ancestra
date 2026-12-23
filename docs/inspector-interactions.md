# Inspector Interactions

## Purpose

This document defines the interaction behavior of the Inspector.

It complements:

- inspector-concept.md
- inspector-wireframe.md
- workspace-interactions.md
- workspace-interaction-rules.md
- ux-principles.md

The Inspector provides context.

The Inspector reflects workspace focus.

The Inspector never owns focus.

The Inspector is not an editor.

```text
Workspace = Edit

Navigator = Traverse

Inspector = Inspect
```

---

# Core Principles

## Context Reflection

The Inspector reflects the currently active workspace object.

Examples:

```text
Active Workspace

↓

Person Card

↓

Inspector shows Person Context
```

```text
Active Workspace

↓

Family Card

↓

Inspector shows Family Context
```

The Inspector never determines context independently.

If the active Workspace view has no inspectable domain object (for example, Project Health), the Inspector shows no object-specific content. It must not retain the previously focused object's context or introduce a special project-wide Inspector.

---

## Read-Only First

The Inspector is primarily informational.

The Inspector may expose:

- Context Information
- Research Summaries
- Duplicate Candidates
- Related Objects
- Metadata
- Navigation Actions

The Inspector must not become a competing editing surface.

---

## Workspace Remains Authoritative

The active workspace tab owns focus.

The Inspector always reacts to workspace changes.

```text
Workspace Focus Changes

↓

Inspector Updates
```

The Inspector never owns selection state.

---

# Context Summary Interactions

## Purpose

Provide immediate orientation.

The Context Summary updates whenever workspace focus changes.

---

## Focus Change

Example:

```text
Person Card

↓

Family Card
```

Result:

```text
Person Context

↓

Family Context
```

The update occurs automatically.

No user interaction is required.

---

## Open Context Object

Users may select the displayed object.

Example:

```text
John Doe
```

Result:

```text
Person Card becomes active
```

If already active:

```text
No change
```

---

# Research Summary Interactions

## Purpose

Provide a factual overview of available research information.

The Research Summary contains observations.

The Research Summary does not perform research evaluation.

---

## Automatic Refresh

Research Summary updates automatically when:

```text
Sources added

Media attached

Notes created

Relationships added

Events created
```

Result:

```text
Research Summary refreshed
```

No manual refresh should be required.

---

## Visibility Rules

Only values greater than zero should appear.

Example:

Instead of:

```text
Sources      5
Media        0
Notes        0
```

Display:

```text
Sources      5
```

The Inspector shows only information that exists.

---

## Select Research Summary Entry

User selects:

```text
Sources
```

Result:

```text
Associated source information becomes visible
```

or

```text
Navigate to source-related context
```

The navigation behavior depends on the associated workspace workflow.

The Inspector itself does not perform source editing.

---

# Duplicate Candidate Interactions

## Purpose

Provide visibility into possible duplicate records.

Duplicate candidates are informational.

The Inspector does not perform merge operations.

---

## Duplicate Detection Appears

Example:

```text
Potential Duplicates

2
```

Result:

```text
Duplicate section becomes visible
```

The section remains hidden when no duplicate candidates exist.

---

## Open Duplicate Candidate

User selects:

```text
Anna Müller
```

Result:

```text
Open Person

↓

Preview Tab opens

↓

Candidate becomes active focus
```

Standard workspace navigation rules apply.

---

## Candidate Navigation Boundary

The Inspector may expose object-specific duplicate candidates as factual, read-only context.

Selecting a candidate may navigate to the corresponding Person Card or Family Card through standard Workspace navigation.

The Inspector does not provide a dedicated comparison action, review state, or resolution workflow. Researchers compare objects using existing Workspace tabs; Project Health remains the project-wide aggregation entry point.

---

# Related Objects Interactions

## Purpose

Support genealogy exploration.

Related Objects provide navigation opportunities.

They do not establish workspace focus themselves.

---

## Open Related Person

User selects:

```text
Related Person
```

Result:

```text
Open Person

↓

Preview Tab
```

Standard navigation rules apply.

---

## Open Related Family

User selects:

```text
Related Family
```

Result:

```text
Open Family

↓

Preview Tab
```

Standard navigation rules apply.

---

## Focus Synchronization

When a related object becomes active:

```text
Workspace Focus Changes

↓

Inspector Refreshes
```

The Inspector always reflects the newly active object.

---

# Metadata Interactions

## Purpose

Provide secondary object information.

Metadata is informational.

Metadata is not editable within the Inspector.

---

## Automatic Refresh

Metadata updates automatically when object state changes.

Examples:

```text
Last Modified

Created Date
```

The user never edits metadata directly inside the Inspector.

---

# Workspace Synchronization

## Person To Family

Example:

```text
Active Person

↓

Open Family

↓

Family becomes active workspace object

↓

Inspector updates
```

---

## Family To Person

Example:

```text
Active Family

↓

Open Person

↓

Person becomes active workspace object

↓

Inspector updates
```

---

# Interaction Boundary

The Inspector may provide:

- Observation
- Context
- Summary Information
- Duplicate Visibility
- Navigation Actions

The Inspector must not provide:

- Person Editing
- Family Editing
- Relationship Editing
- Research Asset Editing

All primary editing remains within the Workspace.

```text
Workspace = Edit

Inspector = Inspect
```

---

# Interaction Summary

```text
Inspector = Context Reflection

Observe
Summarize
Highlight
Navigate
```

The Inspector helps researchers understand the current research context.

The Inspector never competes with the Workspace.

The Inspector never owns focus.

The Inspector never becomes a primary editing surface.
