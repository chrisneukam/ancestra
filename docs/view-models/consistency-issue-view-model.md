# Consistency Issue ViewModel

## Purpose

Describes a currently detected, objectively reportable domain inconsistency and provides navigation to the data-owning Workspace context.

## Fields

- `issueKey`: identity within current validation results, based on validator rule and affected domain references; not a task or resolution identifier.
- `ruleRef`: identifier of the domain/validation rule that reported the condition.
- `issueType`: classification supplied by the validator.
- `factualDescription`: neutral description of the observed conflict, without proposed correction.
- `affectedObjectRefs`: one or more existing domain object references involved in the finding.
- `navigationTargets`: zero or more executable ordinary Workspace object-open targets determined by data ownership.

## Mapping Rules

- Person-owned data routes to a Person Card.
- Relationship-owned context routes to a Family Card.
- Do not invent a navigation target where the validator cannot identify a relevant existing object.
- The UI consumes validator output; it does not re-interpret evidence or claim a rule violation unsupported by validation.
- A finding disappears as an active issue when validation no longer reports its underlying condition.

## Invariants

A detected issue is not a human-assigned task. There are no reviewer, priority, completion, acknowledgment, dismissal, or resolution status fields. No editing command originates from this ViewModel.

## Boundaries

Actual validation rules, severity policy (if ever established), identifiers, and correction operations belong to domain/validation specifications rather than Project Health presentation.
