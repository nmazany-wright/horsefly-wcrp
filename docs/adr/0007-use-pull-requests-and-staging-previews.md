# ADR-0007: Use Pull Requests and Staging Previews for Editorial Review

- Status: Proposed
- Date: 2026-08-09
- Decision owners: WCRP project team

## Context

WCRP releases require review of narrative accuracy, model data, maps, visualizations, accessibility, and stakeholder-facing presentation before publication. The platform also needs an auditable approval process for content and configuration changes.

## Decision

Use GitHub pull requests as the primary review mechanism for editorial content, configuration, and application changes. Pull requests should produce staging or preview deployments for review before changes are merged or promoted to production.

The final hosting platform and the detailed automation rules for previews and production promotion remain open dependencies.

## Alternatives considered

- Publish content directly from a CMS without pull-request review
- Require local review only before manual deployment
- Use a separate editorial approval system outside GitHub
- Automatically publish every merge without a staging review step

## Consequences

### Benefits

- Review comments, approvals, and changes are recorded with the release inputs.
- Reviewers can assess the rendered website rather than only source files.
- The workflow supports both developer and nondeveloper editorial contributions.

### Tradeoffs

- Contributors and reviewers need access to GitHub and preview environments.
- The review process can add time to urgent updates.
- Branch-protection and approval rules need to be defined.

## Open dependencies

- Define required approvers and final production-release authority.
- Select hosting and preview-deployment implementation.
- Define whether production deployment is automatic after merge or separately approved.
