# ADR-0005: Fetch Model Data at Build Time

- Status: Proposed
- Date: 2026-08-09
- Decision owners: WCRP project team

## Context

WCRP model-data updates occur a small number of times per year and require QA/QC plus project-lead approval before public release. The platform needs each release to show a reviewed, internally consistent data snapshot rather than live-changing model outputs.

## Decision

Fetch and validate pg_featureserv model data during the build for staging and production deployments. Build outputs will use that approved data snapshot for dashboards, maps, charts, and generated reporting. The MVP will not use runtime API polling for model data.

The exact snapshot-retention mechanism remains open.

## Alternatives considered

- Fetch model data dynamically at runtime
- Poll the API from the browser
- Commit all model-data responses into the repository before each build
- Use a separate data warehouse or cache as the primary site data source

## Consequences

### Benefits

- A deployed release represents a stable, reviewable model-data snapshot.
- Public users are insulated from transient API outages and unreviewed source-data changes.
- Client-side interactions can operate on deployed data without repeated API calls.

### Tradeoffs

- New model data is not visible until a new build and release are approved.
- Builds need robust failure handling and data validation.
- The archival method for the exact approved input remains to be designed.

## Open dependencies

- Define build failure versus last-approved-data fallback behavior.
- Define snapshot retention, audit, and reproduction requirements.
