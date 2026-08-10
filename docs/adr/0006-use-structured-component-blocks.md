# ADR-0006: Use Structured Component Blocks for Editorial Content

- Status: Proposed
- Date: 2026-08-09
- Decision owners: WCRP project team

## Context

WCRP pages combine editorial narrative with data-backed dashboards, interactive barrier maps, and charts. Nontechnical editors need to control component placement and approved display options without writing React code or arbitrary executable content.

## Decision

Use structured component blocks in content front matter or companion YAML/JSON configuration to identify approved components and their supported options. Next.js will map component types, such as `connectivity-dashboard`, `barrier-map`, and `habitat-accessibility-curve`, to developer-maintained React implementations.

MDX with approved components may be reserved for developer-authored pages. Arbitrary JSX, JavaScript, or component execution is not part of the editor-facing workflow.

## Alternatives considered

- Allow unrestricted MDX/JSX in editorial content
- Hard-code component placement in page templates
- Build all pages in a visual page-builder CMS
- Allow free-form HTML and JavaScript embeds

## Consequences

### Benefits

- Editors control what a page says and which approved components it uses.
- Developers retain control over component behavior, validation, accessibility, and security.
- Content configuration can be validated in CI before deployment.

### Tradeoffs

- The team must define and maintain component schemas and documentation.
- Editors have less freedom than with unrestricted MDX or page builders.

## Example

```yaml
components:
  - type: connectivity-dashboard
    status_types:
      - spawning_all
      - rearing_all
  - type: barrier-map
    data_source: barrier_extent
    default_filters:
      priority:
        - high
      structure_status:
        - priority
    show_top_labels: 25
```
