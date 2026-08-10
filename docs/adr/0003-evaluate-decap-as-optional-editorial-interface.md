# ADR-0003: Evaluate Decap CMS as an Optional Editorial Interface

- Status: Proposed
- Date: 2026-08-09
- Decision owners: WCRP project team

## Context

The proposed MVP content architecture stores content in Git. Some editors may prefer a browser-based authoring interface over direct Markdown editing or the GitHub web editor.

Decap CMS is a Git-based editor that can create commits or pull requests while keeping content in the repository. It is not required to provide the core content storage, review, or publishing workflow.

## Decision

Treat Decap CMS as an open dependency and candidate optional editorial interface for the Git-based MVP. Do not make Decap a required MVP deliverable until the project team confirms editor needs, authentication requirements, and operational fit.

Direct GitHub editing remains a supported baseline workflow.

## Alternatives considered

- Require Decap CMS for all editors
- Use only GitHub's web editor and pull requests
- Select another Git-based editor
- Adopt a self-hosted or hosted database-backed CMS

## Consequences

### Benefits

- The project can validate editor needs before committing to another operational component.
- Content remains portable and Git-based regardless of the eventual editor choice.
- A visual editor can be added without changing the public content-rendering interface.

### Tradeoffs

- The MVP editorial experience is not fully specified until this decision is accepted or rejected.
- Decap authentication, media handling, and editorial-workflow configuration require further evaluation.

## Open dependencies

- Identify the primary content editors and their GitHub comfort level.
- Confirm authentication and authorization requirements.
- Confirm whether visual editing is essential for the MVP.
