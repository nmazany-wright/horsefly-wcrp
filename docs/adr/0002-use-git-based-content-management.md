# ADR-0002: Use Git-Based Content Management for the MVP

- Status: Proposed
- Date: 2026-08-09
- Decision owners: WCRP project team

## Context

The WCRP needs versioned narrative content, staged review, production approval, and permanently accessible historical releases. The project prefers to avoid a recurring CMS subscription fee for the MVP.

Editorial content includes narrative pages, glossary terms, references, images, tables, and configuration for approved interactive components.

## Decision

Use repository-managed Markdown/MDX, YAML, and JSON files as the primary content architecture for the MVP. GitHub will provide version history, pull-request review, permissions, and workflow integration.

The MVP will not require a separate CMS database or paid CMS subscription.

## Alternatives considered

- A hosted paid CMS, such as Sanity or Contentful
- A self-hosted FOSS CMS, such as Payload CMS or Strapi Community Edition
- Direct GitHub editing without a CMS/editor layer

## Consequences

### Benefits

- No CMS subscription cost for the MVP.
- Content changes are versioned, reviewable, and rollback-friendly.
- The content workflow aligns with staging previews and immutable releases.
- Content remains portable rather than being locked into a SaaS provider.

### Tradeoffs

- Editors may need GitHub or Git-based-editor training.
- Complex relational content and large media libraries may be less convenient than in a database-backed CMS.
- Updates are published through Git commits and deployments rather than a near-live CMS API.

## Reconsideration triggers

Reassess this decision if the platform requires scheduled publishing, complex relational content, fine-grained non-Git workflows, a large editor population, a substantial media library, or frequent updates without deployments.
