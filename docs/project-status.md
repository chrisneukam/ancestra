# Project Status

## Current Phase

UX Foundation and Project Health Concepts Completed

The next focus is application-level navigation and project lifecycle design. Conceptual completion does not imply implementation completion.

## Completed Conceptual Areas

### Domain and Architecture Foundations

- `domain-model.md`
- `architecture.md`
- `architecture-decisions.md`
- `research-model.md`

### UX Principles and Shared Terminology

- `ux-principles.md`
- `glossary.md`

### Workspace, Navigator, and Inspector

- `workspace-layout.md`
- `design-notes/workspace-interactions.md`
- `design-notes/workspace-interaction-rules.md`
- `navigator-concept.md`
- `inspector-concept.md`
- `inspector-wireframe.md`
- `inspector-interactions.md`

### Workspace Objects

Family Card:

- `design-notes/family-card-concept.md`
- `design-notes/family-card-layout.md`
- `family-card-wireframe.md`
- `family-card-interactions.md`

Person Card:

- `design-notes/person-card-concept.md`
- `person-card-wireframe.md`
- `person-card-interactions.md`

### Research Assets

- `design-notes/research-assets-concept.md`

### Project Health and Duplicate Detection

- `design-notes/project-health-concept.md`
- `design-notes/project-health-information-model.md`
- `design-notes/project-health-interactions.md`
- `project-health-wireframe.md`
- `research-findings/duplicate-detection.md`
- `view-models/project-health-view-model.md`
- `view-models/duplicate-candidate-view-model.md`
- `view-models/consistency-issue-view-model.md`
- `view-models/research-opportunity-view-model.md`
- `state-models/project-health-state-model.md`
- `event-flows/project-health-event-flows.md`

Project Health and Duplicate Detection were cross-reviewed against Workspace and Inspector specifications. The identified focus, tab, navigation, and Inspector inconsistencies were addressed in the documentation.

### Supporting Specifications

Additional specifications exist under:

- `domain-examples/`
- `event-flows/`
- `state-models/`
- `ux-decisions/`
- `view-models/`
- `workflows/`

These directories should be reviewed when defining related application-level behavior. Their presence does not imply that every application-level interaction is fully specified.

## Established Domain and UX Principles

### Domain Ownership

- Person = Identity
- Family = Context
- Research Asset = Evidence
- Data belongs to Persons.
- Relations belong to Families.
- Research happens in families.
- The Family Card is the primary research hub.
- The Person Card edits person-owned data; relationship management belongs in the Family Card.

### Workspace Responsibilities

- Workspace = Edit
- Navigator = Traverse
- Inspector = Inspect
- Project Health = Project-wide Awareness
- Search = Global Navigation

The Workspace owns focus. The Navigator and Inspector reflect Workspace focus and never own independent selection states.

The active Workspace tab determines the active view context. A view may expose a domain object context, but it is not required to do so.

For non-entity Workspace views, the Navigator has no focused genealogy object and the Inspector has no object-specific content. Neither retains the previous object's context as an independent selection.

Navigation uses Preview Tabs. At most one Preview Tab exists at a time. Editing promotes a Preview Tab to a Persistent Tab; established tab persistence mechanisms also support preserving a tab for comparison.

### Inspector

- Read-only and object-specific.
- Displays factual Research Summaries rather than Research Health.
- Does not evaluate research quality.
- Does not provide dedicated duplicate comparison or resolution actions.

### Project Health

- A read-only, non-entity, singleton Workspace tab per project workspace.
- Aggregates project-wide observations without editing or interrupting research.
- Organizes Project Overview, Duplicate Candidates, Data Consistency, and Research Opportunities.
- May surface factual inconsistencies and research indicators, but never a research quality or completeness score.
- Duplicate Detection produces potential person and family candidate pairs; person candidates have presentation precedence.
- No duplicate review, dismissal, deferral, or resolution status is maintained.
- Candidates remain while detection conditions hold, even if a researcher has examined them, and disappear when those conditions no longer hold.
- Investigation uses existing Person and Family Cards and normal Workspace tab behavior; there is no dedicated duplicate review workspace or automatic merge.

## Next Planned Work Package

### Application Navigation

**Goal:** Define the application-level navigation framework that connects global commands, project-level views, and the existing genealogy Workspace without creating a competing navigation model.

Start with a critical review of the current repository specifications, then define `design-notes/application-navigation-concept.md` if that remains the appropriate artifact.

Topics to address:

- Global navigation versus Navigator graph traversal and Search.
- Access to the singleton Project Health Workspace tab.
- Navigation to project-level commands and future non-entity Workspace views.
- Responsibility boundaries among Toolbar, Workspace, Navigator, Inspector, and project-level navigation.
- Preservation of Workspace focus, tab state, and ongoing research.

Do not define visual styling or prematurely decide control placement. Identify and resolve conflicts with existing specifications before documenting new rules.

## Subsequent Work Packages

### Project Lifecycle

- Create, open, save, and close a project.
- Unsaved changes and project switching.
- Workspace restoration and project persistence behavior.
- Keep the underlying database an implementation detail of the project-file experience.

Existing project workflows should be reviewed before introducing or revising lifecycle behavior.

### Application State Models

- No project open.
- Project loading.
- Project ready.
- Project closing.
- Project error and recovery behavior.

These are proposed modeling areas, not yet finalized state definitions.

### Implementation Readiness Review

- Cross-document consistency and terminology.
- Domain/ViewModel/State/Event contract alignment.
- Remaining open design decisions and implementation dependencies.
- Vertical-slice planning.

### Further Research and Technical Work

- Source-first, event-first, and import workflows.
- Application, persistence, and search architecture.

## Open Design Questions

- Placement of the global Project Health access command.
- Factual identity fields used in duplicate candidate summaries.
- Filtering or grouping of large candidate sets without implying review priority.

These questions remain open intentionally and do not reopen the completed Project Health concept.

## Documentation Workflow

- Use the GitHub repository on branch `20261120_development` as the source of truth.
- Read existing documents before introducing new concepts or terminology.
- Prefer incremental, reviewable Markdown changes with exact file paths and insertion/replacement instructions.
- Keep UX concepts, information models, interactions, wireframes, state models, event flows, and ViewModels at their appropriate levels of abstraction.
- Record unresolved assumptions explicitly rather than silently deciding them.
- Validate changes against established Workspace, Navigator, Inspector, Person, Family, and Research Asset principles.
