# Family Card Wireframe

## Purpose

The Family Card is the primary research hub of Ancestra.

Family represents Context.

The Family Card owns relationship editing.

The Family Card allows researchers to investigate, create and maintain genealogy relationships without leaving the current research context.

```text
Person = Identity

Family = Context

Research Asset = Evidence

Data belongs to Persons.

Relations belong to Families.
```

---

# Layout Overview

```text
┌────────────────────────────────────────────────────────────┐
│ Partners                                                   │
│                                                            │
│ Person A ─────────────────────────────── Person B          │
│                                                            │
│ Father     Mother             Father      Mother           │
│ [     ]    [     ]            [     ]     [     ]          │
├────────────────────────────────────────────────────────────┤
│ Children                                                   │
│                                                            │
│ Child A                                                    │
│ Child B                                                    │
│ [ ]                                                        │
├────────────────────────────────────────────────────────────┤
│ Family Timeline                                            │
├────────────────────────────────────────────────────────────┤
│ Research Assets                                            │
└────────────────────────────────────────────────────────────┘
```

---

# Information Hierarchy

The Family Card follows the genealogy research flow.

```text
Partners

↓

Partner Origins

↓

Children

↓

Family Events

↓

Evidence
```

The family is primarily defined through its partners.

Parents provide context for the partners.

Children represent the next generation.

Timeline provides historical context.

Research Assets provide evidence.

---

# Partners

Purpose:

- Define the family
- Identify the active family context
- Edit family membership

Layout:

```text
Partner A ───────────────────── Partner B
```

Editing:

- Edit partner assignment
- Add partner
- Replace partner
- Remove partner

Navigation:

- Open Person Card

Partners are the primary focus of the Family Card.

---

# Parents

Purpose:

- Display and edit the origins of each partner
- Support genealogy graph expansion

Layout:

```text
Partner A                     Partner B

Father                        Father
Mother                        Mother

[ ]                           [ ]
```

Editing:

- Assign father
- Assign mother
- Create father
- Create mother

Navigation:

- Open Person Card
- Open Parent Family

The parent sections belong to the associated partner.

The layout should preserve this visual relationship.

---

# Children

Purpose:

- Display and edit the next generation

Layout:

```text
Child A

Child B

Child C

[ ]
```

Editing:

- Add child
- Remove child
- Reassign child

Navigation:

- Open Person Card

Always Ready For Input applies.

---

# Family Timeline

Purpose:

- Visualize family-related events

Examples:

- Partnership
- Marriage
- Separation
- Divorce
- Child Births
- Household Events

The timeline provides historical context.

The timeline is not the primary editing surface.

Event editing remains integrated into the Family Card workflow.

---

# Research Assets

Purpose:

- Manage evidence related to the family context

Research Assets may include:

- Sources
- Media
- Notes

Layout:

```text
Sources

Media

Notes
```

Example:

```text
Sources

Marriage Record
Census Record

[ ]

Media

Family Photograph

[ ]

Notes

Research Notes

[ ]
```

Always Ready For Input applies.

Research Assets support the family context but never become primary workspace objects.

---

# Navigator Integration

The active family becomes the navigator root.

Example:

```text
Family

├─ Partners
├─ Parent Families
└─ Children
```

The navigator supports graph traversal.

The navigator does not edit data.

---

# Inspector Integration

The inspector reflects the active family.

Possible sections:

```text
Research Health

Research Asset Summary

Relationship Summary

Related Families

Duplicate Warnings

Metadata
```

The inspector remains read-only.

The Family Card remains the primary editing surface.
