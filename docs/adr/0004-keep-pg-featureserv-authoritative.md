# ADR-0004: Keep pg_featureserv Authoritative for Model-Backed Data

- Status: Proposed
- Date: 2026-08-09
- Decision owners: WCRP project team

## Context

The WCRP displays model-backed information including barrier locations, habitat connectivity metrics, rankings, and related reporting outputs. Editorial content must not become a second source of truth for scientific or model-derived data.

## Decision

Treat pg_featureserv as the authoritative source for model-backed data consumed by the WCRP platform. Repository-managed editorial content may reference, configure presentation of, and contextualize model data, but it must not be the source of truth for model outputs.

## Alternatives considered

- Maintain a manually curated copy of model outputs in CMS content
- Use repository data files as the primary source of truth
- Allow editors to modify displayed model values directly

## Consequences

### Benefits

- Scientific and model-derived values have a clear authoritative source.
- Editors can update narrative content without modifying model outputs.
- The application can validate data consistently before rendering maps, charts, dashboards, and tables.

### Tradeoffs

- The platform depends on documented pg_featureserv contracts and availability during approved builds.
- API changes require monitoring, validation, and coordinated updates.

## Open dependencies

- Define API contracts, validation rules, and fallback behavior.
- Define the approach for retaining or reproducing approved release snapshots.
