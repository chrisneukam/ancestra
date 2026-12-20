# Duplicate Candidate ViewModel

## Purpose

Represents one currently detected _potential_ match between two existing project objects for read-only presentation and navigation.

## Fields

- `candidateKey`: stable presentation identity for the unordered pair while it is in the current detection results; derived from candidate type and two canonical object references. It does not imply a persistent review record.
- `candidateType`: `person | family`.
- `firstObjectRef`: reference to an existing Person or Family consistent with `candidateType`.
- `secondObjectRef`: reference to another existing object of the same type.
- `firstObjectSummary`: concise factual information exposed through the appropriate existing Person/Family summary contract.
- `secondObjectSummary`: equivalent summary for the other object.
- `confidence`: optional _detection-provided_ assessment, with its meaning defined by the detection system; omit when unavailable.
- `navigationTargets`: two ordinary Workspace object-open targets, one for each object.

## Invariants

- Exactly two distinct object references of the same supported type are required.
- Canonicalize the pair for de-duplication. `(A, B)` and `(B, A)` represent one candidate.
- Do not invent person names, dates, or family facts to fill missing fields.
- Confidence must not be presented as proof of identity.
- Person candidates precede family candidates in project-level presentation. No compulsory ordering within a type is defined here.
- Candidate availability follows current detection output, not user examination history.

## Interaction Contract

Selecting either target requests opening or activating the corresponding Person Card or Family Card through existing Workspace tab rules. If already open, reuse the existing tab. Opening one target must not automatically open the other. Neither selection nor comparison changes candidate presence.

## Explicitly Excluded

No `reviewed`, `dismissed`, `deferred`, `resolved`, `keptSeparate`, `merged`, `reviewedAt`, or researcher decision history fields. No duplicate-specific editing operations.

## Dependencies to Confirm

Use exact domain reference and summary field types from the domain and existing Card ViewModels when implemented. This document intentionally does not invent entity properties or a numerical confidence scale.
