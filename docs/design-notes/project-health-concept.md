# Project Health Concept

## Purpose

Project Health provides a project-wide overview of signals, potential duplicate candidates, and aggregated conditions within a genealogy project.

Its purpose is to help researchers identify areas that may deserve attention while preserving the uninterrupted flow of research and editing activities.

Project Health operates at the project level and complements object-level experiences such as the Inspector, Family Card, and Person Card.

---

## Core Principle

Project Health answers the question:

> What might deserve attention across the project?

It does not answer:

> Is my research good?

Nor does it answer:

> Is this person, family, or evidence correct?

Project Health exposes observable situations and project-wide signals.

Interpretation and decisions remain the responsibility of the researcher.

---

## Responsibilities

Project Health is responsible for:

- Aggregating project-wide information.
- Surfacing potential duplicate candidates.
- Highlighting potential research opportunities.
- Reporting consistency issues.
- Integrating duplicate detection signals.
- Providing awareness of project-wide conditions.

Project Health is not responsible for:

- Evaluating research quality.
- Judging completeness of research.
- Interpreting evidence.
- Resolving conflicts.
- Merging duplicates.
- Editing person or family data.
- Inspecting individual objects in detail.

---

## Scope

Project Health operates across the entire project.

It may aggregate information from:

- Persons
- Families
- Research Assets
- Relationships
- Duplicate Detection
- Consistency Validation

Project Health provides awareness and orientation rather than analysis of individual objects.

---

## Conceptual Model

Project Health is an awareness system.

It does not create work.

It exposes existing situations that may warrant researcher attention.

The goal is to help researchers understand the current state of a project without introducing mandatory workflows, interruptions, or completion metrics.

---

## Signal Categories

Project Health organizes project-wide signals into three categories.

### Needs Review

Situations that may benefit from researcher judgment.

Examples include:

- Potential duplicate persons.
- Potential duplicate families.
- Ambiguous duplicate candidates.

Potential duplicates are informational signals rather than
tasks requiring explicit resolution.

Project Health does not maintain review states such as
Pending, Reviewed, Deferred, or Resolved.

Duplicate candidates remain visible as long as they are
reported by Duplicate Detection.

They disappear automatically when the underlying candidate
condition no longer exists.

The researcher is never required to acknowledge,
dismiss, or resolve a candidate.

### Contains Inconsistency

Situations that violate domain rules or represent conflicting project data.

Examples include:

- Impossible dates.
- Invalid chronology.
- Relationship contradictions.
- Domain rule violations.

These situations are observable independently of research interpretation.

### Research Opportunity

Situations where additional investigation may be useful.

Examples include:

- Families without supporting evidence.
- Sparse evidence coverage.
- Isolated project regions.
- Weakly connected family branches.

Research opportunities are not errors.

---

## Relationship to Research

Project Health does not perform research.

Research activities remain centered around families.

Project Health may identify situations that deserve attention, but actual investigation, evidence review, relationship analysis, and conflict resolution occur within Family Cards.

Project Health acts as an entry point rather than a research workspace.

---

## Relationship to Evidence

Project Health does not evaluate evidence quality.

Evidence remains attached to research workflows and is interpreted by the researcher.

Project Health may aggregate evidence-related signals, but it never determines the strength, credibility, or relevance of evidence.

---

## Relationship to the Workspace

The Workspace is the primary environment for editing and research.

Project Health does not perform editing.

Instead, it provides project-wide awareness that may lead users into workspace-based workflows.

---

## Relationship to the Family Card

The Family Card is the primary research hub.

Research happens in families.

Project Health may identify opportunities or issues related to families, but investigation and research occur within Family Cards.

---

## Relationship to the Person Card

The Person Card manages person-owned data.

Project Health never replaces person editing workflows.

When person-level action is required, users transition into the Person Card.

---

## Relationship to the Inspector

The Inspector and Project Health operate at different levels.

### Inspector

The Inspector focuses on a single object.

The Inspector:

- Is read-only.
- Provides factual summaries.
- Displays object-specific information.
- Presents Research Summaries.

### Project Health

Project Health focuses on the entire project.

Project Health:

- Aggregates information.
- Surfaces patterns.
- Highlights project-wide signals.
- Identifies potential duplicate candidates.

Project Health does not replace object inspection.

The Inspector does not provide project-wide analysis.

---

## Relationship to Duplicate Detection

Duplicate Detection is a supporting system responsible
for identifying potential duplicate objects.

Detection supports:

- Person-to-person comparisons.
- Family-to-family comparisons.

Person duplicates take precedence in the presentation
of duplicate candidates.

Duplicate Detection produces candidate information.
Project Health consumes and aggregates this information.

Project Health does not own duplicate candidates
or maintain their review status.

Duplicate candidates:

- Represent potential matches, not confirmed duplicates.
- Remain visible while the candidate condition exists.
- Are automatically removed from the aggregated results
  when the candidate condition no longer exists.
- Do not require explicit acknowledgment or resolution.

Researchers investigate potential duplicates using
the existing workspace.

Person duplicates are examined through Person Cards.
Family duplicates are examined through Family Cards.

The relevant cards can be opened in separate tabs
for comparison.

The researcher decides whether the objects represent
duplicates and whether any data changes are appropriate.

Possible actions include retaining the existing objects
or modifying the underlying project data through
regular workspace editing operations.

Project Health never performs these actions.

A candidate may remain visible even after the researcher
has determined that the objects are not duplicates.

This is intentional.

Duplicate Detection reflects the current project data,
not the researcher's previous decisions.

No persistent dismissal or review history is maintained.

There is no dedicated duplicate resolution workflow
or separate duplicate review workspace.

## UX Principles

### Research Must Not Be Interrupted

Project Health supports research without interrupting it.

Signals surfaced by Project Health are informational.

Researchers decide when and whether to act on them.

### No Health Scores

Project Health must not produce a project quality score, completeness score, or research quality percentage.

Genealogical research does not have a meaningful universal completion metric.

### Facts Over Judgments

Project Health communicates observable conditions rather than opinions.

Preferred:

- 12 potential duplicate candidates detected.
- 3 chronology conflicts detected.
- 8 families currently have no supporting evidence.

Avoid:

- Project quality is poor.
- Research health is low.
- Family data is insufficient.

### Human Decisions Remain Human Decisions

Whenever interpretation is required, Project Health stops at surfacing relevant information.

Assessment, conclusions, and final decisions remain the responsibility of the researcher.
