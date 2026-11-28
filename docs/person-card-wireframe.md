# Person Card Wireframe

## Purpose

The Person Card represents Identity.

The Person Card owns person data editing.

The Person Card allows researchers to maintain all information that belongs directly to a person.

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
│ Identity                                                   │
├────────────────────────────────────────────────────────────┤
│ Names                                                      │
├────────────────────────────────────────────────────────────┤
│ Parents                                                    │
├────────────────────────────────────────────────────────────┤
│ Facts                                                      │
├────────────────────────────────────────────────────────────┤
│ Events                                                     │
├────────────────────────────────────────────────────────────┤
│ Research Assets                                            │
└────────────────────────────────────────────────────────────┘
```

---

# Information Hierarchy

The Person Card follows an identity-centered structure.

```text
Identity

↓

Names

↓

Parents

↓

Facts

↓

Events

↓

Evidence
```

The Person Card focuses on person-owned information.

Relationship management remains the responsibility of Family Cards.

---

# Identity

Purpose:

- Identify the person

Contents:

```text
Preferred Name

Sex

Life Summary
```

Editing:

- Inline

Identity is the primary focus of the Person Card.

---

# Names

Purpose:

- Manage all names belonging to the person

Examples:

```text
Preferred Name

Birth Name

Married Name

Alternative Names
```

Layout:

```text
Name

Name

Name

[ ]
```

Always Ready For Input applies.

---

# Parents

Purpose:

- Display the person's immediate origins
- Enable parent assignment

Layout:

```text
Father

Mother
```

Editing:

- Assign father
- Assign mother
- Create father
- Create mother

Navigation:

- Open Person Card
- Open Parent Family

Parent information is displayed because it directly describes the person.

Complex relationship management remains part of the Family Card.

---

# Facts

Purpose:

- Manage person-owned facts

Examples:

```text
Birth

Death

Occupation

Residence

Religion
```

Editing:

- Inline

Facts always belong to the person.

---

# Events

Purpose:

- Manage person-owned events

Examples:

```text
Birth

Baptism

Military Service

Immigration

Occupation Events

Death
```

Layout:

```text
Event Timeline

Birth

Baptism

Military Service

Death
```

The timeline visualizes events.

The timeline is not the primary editing surface.

Events remain editable within the Person Card.

---

# Research Assets

Purpose:

- Manage evidence related to the person

Research Assets may include:

- Sources
- Media
- Notes

Examples:

```text
Birth Certificate

Portrait

Military Record

Research Notes
```

Layout:

```text
Sources

Media

Notes
```

Always Ready For Input applies.

Research Assets support person facts but never become primary workspace objects.

---

# Navigator Integration

The active person becomes the navigator root.

Example:

```text
Person

├─ Parents
├─ Partners
├─ Children
└─ Families
```

The navigator provides graph traversal.

The navigator does not edit genealogy data.

---

# Inspector Integration

The inspector reflects the active person.

Possible sections:

```text
Research Health

Research Asset Summary

Relationship Summary

Duplicate Candidates

Related Objects

Metadata
```

The inspector remains read-only.

The Person Card remains the primary editing surface.
