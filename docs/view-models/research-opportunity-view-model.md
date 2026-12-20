# Research Opportunity ViewModel

## Purpose

Represents a neutral, currently observed project condition that the researcher _may_ choose to investigate. It is not an assessment of research quality.

## Fields

- `opportunityKey`: presentation identity based on the detector's condition type and relevant object references; not a task ID.
- `conditionType`: declared type of observable condition produced by the opportunity source.
- `factualDescription`: neutral statement of the observed condition.
- `relatedObjectRefs`: relevant existing Persons/Families, when identifiable.
- `navigationTargets`: ordinary Workspace targets for available relevant contexts.

## Mapping Rules

- Family-centered research and relationships navigate to Family Cards.
- Person-owned information can navigate to Person Cards.
- Research Assets remain evidence; they are not graded by this ViewModel.
- A condition may remain visible indefinitely if the researcher chooses not to act.
- A condition is omitted from currently identified opportunities when its underlying detection criteria no longer match.

## Invariants

No research quality, completeness, missing-score, urgency, priority, task progress, reviewed state, or recommended mandatory action fields. A zero count is not a success rating.

## Open Contract

Specific opportunity detectors and their factual criteria must be defined separately; examples in the information model do not by themselves authorize inference of missing relationships or evidence quality.
