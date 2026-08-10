# ADR-0008: Publish Immutable WCRP Releases at Stable Public URLs

- Status: Proposed
- Date: 2026-08-09
- Decision owners: WCRP project team

## Context

Stakeholders need to access previous WCRP versions to understand changes in model outputs, narrative reporting, and restoration progress over time. Historical releases must remain permanently publicly accessible and distinguishable from the current version.

## Decision

Publish each approved WCRP production release as an immutable historical version that remains permanently publicly accessible at a stable URL. Associate releases with Git tags and version metadata so the platform can identify the current release and prior versions.

The detailed archive-hosting and URL implementation remains open, but it must preserve stable public access to every published version.

## Alternatives considered

- Replace the current site in place without retaining public archives
- Retain only source-code tags without public deployed versions
- Provide temporary redeployed previews for old versions
- Archive releases only as PDFs or downloadable artifacts

## Consequences

### Benefits

- Stakeholders can cite and revisit the exact public version used at a point in time.
- Releases have a clear audit trail for content, configuration, and model-data presentation.
- The current site can provide a version selector linking to historical releases.

### Tradeoffs

- The platform must retain deployment artifacts, routing, and hosting capacity for historical versions.
- Version naming, metadata generation, and release validation must be standardized.
- The long-term archive implementation requires operational ownership.

## Open dependencies

- Define the stable URL pattern and hosting strategy.
- Define release-version naming conventions.
- Define the mechanism for reproducing or retaining the approved build-time data snapshot.
