# Person Card Interactions

## Purpose

This document defines the interaction behavior of the Person Card.

It complements:

- person-card-concept.md
- person-card-wireframe.md
- ux-principles.md
- workspace-interaction-rules.md

The Person Card is responsible for identity editing.

The Person Card owns person data.

```text
Person = Identity

Family = Context

Research Asset = Evidence

Data belongs to Persons.

Relations belong to Families.
```

---

# Core Principles

## Edit Identity In Context

Person-owned information is edited directly within the Person Card.

Examples:

- Names
- Birth Facts
- Death Facts
- Occupations
- Personal Events
- Research Assets

The user should not be required to leave the Person Card to edit person data.

---

## Relationship Editing Belongs To Families

The Person Card may display contextual relationship information.

The Person Card does not own relationship editing.

Examples:

```text
Allowed

- Assign Father
- Assign Mother
```

```text
Not Allowed

- Add Partner
- Remove Partner
- Create Family
- Remove Family
```

Relationship management belongs to the Family Card.

---

## Inline Editing First

Frequently edited information should be editable directly within the Person Card.

Avoid:

- Modal dialogs
- Edit wizards
- Separate editing windows

Whenever possible.

---

## Always Ready For Input

Data-entry sections should remain ready for additional information.

Examples:

```text
Alternative Names

Anna Müller

[ ]
```

```text
Occupations

Farmer
Teacher

[ ]
```

The next empty input should appear automatically.

---

# Identity Interactions

## Edit Identity

Users may edit identity information directly.

Examples:

- Preferred Name
- Sex
- Life Summary

Result:

```text
Person updated

↓

Person Card refreshed

↓

Inspector updated
```

The Person Card remains active.

---

# Name Interactions

## Add Name

User enters a new name.

Example:

```text
Alternative Names

Anna Müller

[ ]
```

Result:

```text
Alternative Names

Anna Müller
Anna Schmidt

[ ]
```

A new empty input field appears automatically.

Always Ready For Input applies.

---

## Edit Name

User edits an existing name.

Result:

```text
Name updated
```

The Person Card remains active.

---

## Remove Name

User removes a name.

Result:

```text
Name removed
```

The remaining names stay unchanged.

---

# Parent Interactions

## Purpose

Parents describe the person's origin.

Parent editing is intentionally limited.

Complex relationship management remains the responsibility of Family Cards.

---

## Assign Father

User selects an existing person.

Result:

```text
Father assigned

↓

Parent relationship created
```

The Person Card remains active.

---

## Assign Mother

User selects an existing person.

Result:

```text
Mother assigned

↓

Parent relationship created
```

The Person Card remains active.

---

## Create Father

User enters a new person.

Result:

```text
Person created

↓

Parent relationship created

↓

Father visible in Person Card
```

The workflow remains inline.

---

## Create Mother

User enters a new person.

Result:

```text
Person created

↓

Parent relationship created

↓

Mother visible in Person Card
```

The workflow remains inline.

---

## Open Parent

User selects a parent.

Result:

```text
Open Person

↓

Person Card opens

↓

Parent becomes active focus
```

Normal workspace navigation rules apply.

---

# Fact Interactions

## Purpose

Facts describe person-owned information.

Facts belong directly to the person.

Examples:

- Birth
- Death
- Occupation
- Residence
- Religion

---

## Add Fact

User enters a new fact.

Result:

```text
Fact created

↓

Fact appears in Person Card

↓

Inspector updated
```

A new empty input may become available when appropriate.

---

## Edit Fact

User edits an existing fact.

Result:

```text
Fact updated
```

The Person Card remains active.

---

## Remove Fact

User removes a fact.

Result:

```text
Fact removed
```

The removal affects only the selected fact.

---

# Event Interactions

## Purpose

Events describe things that happened during a person's life.

Events belong to the person.

Examples:

- Birth
- Baptism
- Military Service
- Immigration
- Occupation Event
- Death

---

## Add Event

User creates an event.

Result:

```text
Event created

↓

Timeline updated
```

The Person Card remains active.

---

## Edit Event

User edits an event.

Result:

```text
Event updated

↓

Timeline updated
```

The Person Card remains active.

---

## Remove Event

User removes an event.

Result:

```text
Event removed

↓

Timeline updated
```

---

## Select Event

User selects an event in the timeline.

Result:

```text
Event highlighted

↓

Event details become editable
```

The timeline remains a visualization tool.

It is not the primary editor.

---

# Research Asset Interactions

## Purpose

Research Assets provide evidence for person-owned information.

Research Assets may include:

- Sources
- Media
- Notes

Research Assets support research.

They do not own research focus.

---

## Add Source

User enters a source.

Result:

```text
Source attached

↓

Source visible in Research Assets

↓

New empty input appears
```

Always Ready For Input applies.

---

## Add Media

User attaches media.

Result:

```text
Media attached

↓

Media visible in Research Assets
```

The Person Card remains active.

---

## Add Note

User creates a note.

Result:

```text
Note attached

↓

Note visible in Research Assets

↓

New empty note input appears
```

Always Ready For Input applies.

---

## Open Research Asset

User selects a Research Asset.

Examples:

```text
Image

↓

Image Viewer
```

```text
PDF

↓

PDF Viewer
```

The current research context remains centered on the person.

Research Assets support research but do not become navigation roots.

---

# Focus Behavior

The Person Card may contain many selectable elements.

Examples:

- Names
- Parents
- Facts
- Events
- Research Assets

Selecting information inside the Person Card does not change workspace focus.

The active workspace object remains the person.

---

# Navigator Synchronization

The navigator reflects the active person.

Examples:

```text
Parent Assigned

↓

Navigator Updates
```

```text
Person Data Updated

↓

Navigator Remains Aligned
```

The navigator never owns state.

The Person Card remains authoritative.

---

# Inspector Synchronization

The inspector reflects the active person.

Examples:

```text
Research Asset Added

↓

Research Summary Updates
```

```text
Fact Updated

↓

Context Summary Updates
```

The inspector remains read-only.

The Person Card remains the primary editing surface.

---

# Interaction Summary

```text
Person Card = Identity Editing

Name Editing
Parent Assignment
Fact Editing
Event Editing
Research Asset Editing
```

The Person Card allows researchers to manage everything that belongs directly to a person.

Relationship management remains the responsibility of Family Cards.
