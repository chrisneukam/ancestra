# Inspector Wireframe

## Purpose

The Inspector provides contextual information about the active workspace object.

The Inspector reflects the current research context.

The Inspector never owns focus.

The Inspector never becomes a primary editing surface.

```text
Workspace = Edit

Navigator = Traverse

Inspector = Inspect
```

---

# Core Responsibilities

The Inspector answers:

```text
What am I looking at?

What research information exists?

What is connected to this object?

What should I inspect next?
```

The Inspector provides understanding and orientation.

The Inspector does not replace editing workflows.

---

# Layout Overview

```text
┌────────────────────────────────────┐
│ Context Summary                    │
├────────────────────────────────────┤
│ Research Summary                   │
├────────────────────────────────────┤
│ Duplicate Candidates               │
├────────────────────────────────────┤
│ Related Objects                    │
├────────────────────────────────────┤
│ Metadata                           │
└────────────────────────────────────┘
```

---

# Information Hierarchy

The Inspector prioritizes information in the following order:

```text
Current Context

↓

Research Summary

↓

Duplicate Candidates

↓

Related Objects

↓

Metadata
```

Researchers should first understand:

- what they are viewing
- what research information exists
- whether potential duplicates exist
- what related context can be explored

before seeing technical details.

---

# Context Summary

## Purpose

Provide immediate orientation.

### Person Example

```text
John Doe

1821 – 1889
```

### Family Example

```text
John Doe
+
Anna Smith

3 Children
```

The Context Summary identifies the current object.

It acts as the header of the Inspector.

---

# Research Summary

## Purpose

Provide a factual summary of the current research context.

The Research Summary presents observations.

The Research Summary does not evaluate research quality.

The Inspector does not determine whether research is good, bad, complete or incomplete.

Researchers perform that interpretation themselves.

---

## Person Example

```text
Research Summary

Sources       8
Media         3
Notes         2

Parents       2
Partners      1
Children      4

Events        7
```

---

## Family Example

```text
Research Summary

Sources       4
Media         5
Notes         1

Partners      2
Children      4

Events        3
```

---

## Visibility Rules

Only values greater than zero should be displayed.

Example:

Instead of:

```text
Sources      5
Media        0
Notes        0

Children     0
```

Display:

```text
Sources      5
```

Research Summary should naturally grow as research progresses.

---

# Duplicate Candidates

## Purpose

Provide visibility into potential duplicate records associated with the current object.

Duplicate detection is observational.

The Inspector does not make merge decisions.

The Inspector merely exposes possible candidates.

---

## Examples

```text
Duplicate Candidates

2 Potential Duplicates

• Johann Schmidt (1842)
• Johann Schmitt (1843)
```

```text
Duplicate Candidates

1 Potential Duplicate

• Anna Müller
```

---

## Visibility Rules

The section is hidden when no duplicate candidates exist.

Duplicate candidates are only shown when detection mechanisms have identified possible matches.

---

# Related Objects

## Purpose

Provide access to nearby genealogy context.

Examples:

```text
Parent Families

Partner Families

Related Persons

Related Families
```

This section supports exploration.

Selecting an object follows standard workspace navigation rules.

The selected object becomes workspace focus.

---

# Metadata

## Purpose

Display secondary information.

Examples:

```text
Created

Last Modified

Project Information

Identifiers
```

Metadata provides technical and historical context.

Metadata is lower priority than genealogy and research information.

---

# Person Inspector Example

```text
John Doe

1821 – 1889

Research Summary

Sources       8
Media         3
Notes         2

Parents       2
Partners      1
Children      4

Events        7

Duplicate Candidates

Anna Müller

Related Objects

Metadata
```

---

# Family Inspector Example

```text
John Doe
+
Anna Smith

Research Summary

Sources       4
Media         5
Notes         1

Partners      2
Children      4

Events        3

Related Objects

Metadata
```

---

# Interaction Boundary

The Inspector may provide:

- Context Information
- Research Summaries
- Duplicate Visibility
- Related Object Navigation
- Metadata

The Inspector must not become:

- A Person Editor
- A Family Editor
- A Relationship Editor

Primary editing always occurs in the Workspace.

```text
Workspace = Edit

Inspector = Inspect
```

---

# Focus Relationship

```text
Workspace Focus Changes

↓

Inspector Updates

↓

Research Context Changes

↓

Inspector Refreshes
```

The Inspector always reflects workspace state.

The Inspector never owns independent state.

The Inspector never owns focus.
