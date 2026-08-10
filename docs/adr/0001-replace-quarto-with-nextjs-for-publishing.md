# ADR-0001: Replace Quarto with Next.js for the Publishing Workflow

- Status: Proposed
- Date: 2026-08-09
- Decision owners: WCRP project team

## Context

The current WCRP publication workflow uses Quarto and R notebooks to render a static document. The modernized platform requires responsive web pages, interactive maps and dashboards, reusable watershed configuration, staged deployments, and durable version history.

The project team intends to fully move away from Quarto and R notebooks in this repository's publishing workflow. This decision does not prescribe changes to analytical systems or model-processing workflows outside this repository.

## Decision

Replace the repository's Quarto/R-notebook publishing workflow with a Next.js application using React and TypeScript. The Next.js application will render repository-managed editorial content, approved generated data, and interactive web components.

## Alternatives considered

- Retain Quarto and extend it with custom HTML, JavaScript, and embedded widgets
- Retain Quarto for narrative pages while adding a separate interactive application
- Use another static-site generator
- Build a fully client-rendered single-page application

## Consequences

### Benefits

- A unified application can support static pages, interactive maps, dashboards, and reusable components.
- The publishing workflow can use pull-request previews, staged deployment, and versioned releases.
- Content and component configuration can remain portable and version controlled.
- The platform can be reused for additional watersheds.

### Tradeoffs

- The team must migrate existing Quarto content, assets, routes, and publication conventions.
- Contributors need Next.js, React, and TypeScript development knowledge.
- Existing Quarto-specific rendering features must be replaced or intentionally retired.

## Open dependencies

- Hosting platform selection remains open.
- The detailed migration plan and redirect strategy remain to be defined.
