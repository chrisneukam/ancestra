# Family Card Interactions

## Purpose

This document defines the interaction behavior of the Family Card.

It complements:

- family-card-concept.md
- family-card-layout.md
- family-card-wireframe.md
- ux-principles.md
- workspace-interaction-rules.md

The Family Card is the primary research hub of Ancestra.

The Family Card owns relationship editing.

```text
Person = Identity

Family = Context

Research Asset = Evidence

Data belongs to Persons.

Relations belong to Families.
```

---

# Core Principles

## Edit Relationships In Context

Relationship editing happens inside the Family Card.

Examples:

- Add Partner
- Add Parent
- Add Child
- Remove Child
- Replace Partner

The user should not be forced to leave the Family Card for common genealogy operations.

---

## Inline Editing First

Relationships should be edited directly inside the Family Card.

Avoid:

- Modal dialogs
- Relationship wizards
- Separate relationship editors

Whenever possible.

---

## Always Ready For Input

Relationship sections should always provide the next available input field.

Examples:

```text
Children

Anna Smith
John Smith

[ ]
```

```text
Partner A Parents

Father
Mother

[ ]
```

Researchers should never need to request another input field before continuing their work.

---

# Partner Interactions

## Add Partner

Initial State:

```text
Partner A
```

User enters a second partner.

Result:

```text
Partner A ───── Partner B
```

The family context is updated.

The Family Card remains active.

---

## Replace Partner

User selects an existing partner.

User assigns another person.

Result:

```text
Old Partner

↓

New Partner
```

The Family Card remains active.

Navigator and Inspector update automatically.

---

## Open Partner

User selects a partner.

Result:

```text
Open Person

↓

Person Card opens

↓

Person becomes active focus
```

Navigation follows standard workspace rules.

---

# Parent Interactions

## Add Father

User enters a father in the partner's parent section.

Example:

```text
Partner A

Father
[ ]
```

Result:

```text
Father assigned

↓

Parent relationship created
```

The Family Card remains active.

---

## Add Mother

User enters a mother in the partner's parent section.

Result:

```text
Mother assigned

↓

Parent relationship created
```

The Family Card remains active.

---

## Create Parent

User enters a new person name.

Result:

```text
Person created

↓

Parent relationship created

↓

Parent visible in Family Card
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
```

Navigation follows workspace rules.

---

# Child Interactions

## Add Child

User enters a child in the Children section.

Example:

```text
Children

Anna Smith

[ ]
```

Result:

```text
Anna Smith

John Smith

[ ]
```

The child is connected to the family.

A new empty input field appears automatically.

Always Ready For Input applies.

---

## Create Child

User enters a new child name.

Result:

```text
Person created

↓

Parent-child relationship created

↓

Child appears in family
```

The Family Card remains active.

---

## Remove Child

User removes a child from the family.

Result:

```text
Parent-child relationship removed
```

The child person remains in the genealogy graph.

The operation affects the relationship context.

Not the person itself.

---

## Open Child

User selects a child.

Result:

```text
Open Person

↓

Person Card opens
```

Navigation follows workspace rules.

---

# Timeline Interactions

## Purpose

The timeline visualizes family-related events.

The timeline provides context.

The timeline is not the primary editing surface.

---

## Select Event

User selects an event.

Result:

```text
Event becomes active
```

Associated editing controls become available within the Family Card.

The user remains in the same research context.

---

## Add Event

User creates a new event.

Examples:

- Marriage
- Separation
- Household Event
- Family Milestone

Result:

```text
Event created

↓

Timeline updated
```

The Family Card remains active.

---

## Open Related Objects

Timeline events may reference persons.

Selecting a referenced person opens the corresponding Person Card.

Standard navigation rules apply.

---

# Research Asset Interactions

## Purpose

Research Assets provide evidence for the active family context.

Research Assets may include:

- Sources
- Media
- Notes

Research Assets do not become primary workspace objects.

---

## Add Source

User enters a source.

Result:

```text
Source attached

↓

Research Asset section updated

↓

New empty input appears
```

Always Ready For Input applies.

---

## Add Media

User attaches a media asset.

Result:

```text
Media attached

↓

Media visible in Research Assets
```

The Family Card remains active.

---

## Add Note

User creates a note.

Result:

```text
Note attached

↓

Note visible in Research Assets
```

A new empty note input is immediately available.

---

## Open Research Asset

User selects a Research Asset.

Result depends on asset type.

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

Research Assets support research.

They do not become navigation roots.

---

# Focus Behavior

The Family Card may contain many selectable elements.

Examples:

- Partner
- Parent
- Child
- Event
- Research Asset

The active workspace object remains the Family Card until navigation opens another object.

Selecting elements inside the Family Card does not change workspace focus.

---

# Navigator Synchronization

The navigator reflects the active Family Card.

Examples:

```text
Partner Added

↓

Navigator Updates
```

```text
Child Added

↓

Navigator Updates
```

The navigator never owns state.

The Family Card remains authoritative.

---

# Inspector Synchronization

The inspector reflects the active Family Card.

Examples:

```text
Research Asset Added

↓

Research Summary Updates
```

```text
Relationship Added

↓

Relationship Summary Updates
```

The inspector remains read-only.

The Family Card remains the primary editing surface.

---

# Interaction Summary

```text
Family Card = Relationship Editing

Partner Editing
Parent Editing
Child Editing
Family Event Editing
Research Asset Editing
```

The Family Card is the central genealogy research workspace.

Researchers should be able to expand, verify and maintain a family context without unnecessary context switching.
