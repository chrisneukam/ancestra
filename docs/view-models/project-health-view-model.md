# Project Health ViewModel

## Purpose

Defines the read-only, project-scoped presentation data of the singleton Project Health Workspace view. It does not define persistence entities, editing commands, or visual layout.

## Identity and Scope

- `viewKind`: `ProjectHealth`, a Workspace view type rather than a genealogy entity.
- `singletonKey`: stable key identifying the one Project Health tab within a project workspace.
- `projectRef`: reference to the currently open project (use the established project reference type).
- `activeDomain`: `overview | duplicateCandidates | dataConsistency | researchOpportunities` (presentation navigation, not research progress).

The Workspace owns tab activation and focus. The Inspector receives no inspectable object context when Project Health is active. The Navigator must not treat Project Health as a person or family.

## Data

- `overview`: factual totals for Persons, Families, and Research Assets.
- `duplicateSummary`: total candidate pairs, counts for person pairs and family pairs.
- `consistencySummary`: count of currently detected consistency issues.
- `opportunitySummary`: count of currently identified research opportunities.
- `duplicateCandidates`: ordered, read-only `DuplicateCandidateViewModel` entries.
- `consistencyIssues`: read-only `ConsistencyIssueViewModel` entries.
- `researchOpportunities`: read-only `ResearchOpportunityViewModel` entries.
- `domainDataStatus`: a mapping keyed by `overview | duplicateCandidates | dataConsistency | researchOpportunities`, with each domain holding `notLoaded | updating | current | unavailable`. These states represent the freshness and availability of that domain's derived results, not research quality.

All counts must correspond to an identifiable snapshot of the current project. Count a duplicate _pair_ once, not twice for its two object references. The model must not display stale aggregates as current.

Each domain can refresh or become unavailable independently. An updating or unavailable domain must not cause other domains' current results to be labeled stale; likewise, a current status in one domain does not certify the freshness of another. Aggregated overview counts whose dependencies are outdated must not be presented as current.

## Mapping and Rules

- Snapshot data comes from project-level readers, Duplicate Detection, consistency validation, and opportunity detection, respectively.
- Person candidate pairs have presentation precedence over family candidate pairs.
- No health score, research-quality rating, completeness percentage, task count, or review state is modeled.
- `activeDomain` may be restored without marking a signal as visited, reviewed, or resolved.
- Project Health navigation requests are emitted as ordinary object-open requests to the Workspace.

## Empty and Error Conditions

Zero counts are neutral observations. An unavailable or updating data source must be distinguished from a real zero. Do not silently drop an unavailable domain and present its count as zero.

## Non-Goals

This ViewModel does not choose the visual arrangement, tab placement, loading UX, detection algorithm, or storage schema.
