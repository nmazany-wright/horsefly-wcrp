# PRD Review Questions

This document captures the questions to review while refining the Product Requirements Document for the Horsefly WCRP platform modernization.

> **Note on scope:** Questions about specific frameworks, libraries, vendors, hosting platforms, CI/CD tooling, and build mechanisms are architecture-level decisions recorded in [`docs/adr/`](./adr/). This document focuses on product-level requirements. Where a question spans both levels, it is noted below.

---

## 1. Content ownership and editing

1. **Who will actually edit content?**
   Developers, biologists, project managers, communications staff, or external partners?

2. **How comfortable are editors with repository-based workflows?**
   Would a native Git web editor be acceptable, or is a visual browser-based editor essential for some editors?

3. **Is editorial approval already handled through pull requests, or must the PRD define a new approval process?**

4. **Should every content change require a review step, or should trusted editors be able to publish directly to a branch?**

5. **Does content need drafts that are invisible to everyone except selected reviewers?**

6. **Do you need scheduled publishing—for example, publish a progress report on a specific date?**

7. **Should content changes and model-data updates be released together, or independently?**

8. **Who has final authority to approve a production release?**
   Repository manager, project lead, biologist, communications lead, or someone else?

---

## 2. Review and deployment workflow

9. **Is the repository the accepted system of record for all narrative content, configuration, and release history?**

10. **Should a staging/preview build deploy automatically for every pull request, or only when manually triggered?**

11. **Should production deployment happen automatically after merge, or require a separate manual approval step?**

12. **What hosting platform is the intended target?**
   *(Architecture question — see `docs/adr/0007`.)*

13. **Do you need preview URLs for individual pull requests?**

14. **How should a production version be named?**
   Semantic versions such as `v1.3`, dates such as `2026-08-15`, or model-release identifiers?

15. **What exactly must be immutable?**
   The website snapshot, model data, narrative content, configuration, images, or all of them?

16. **How should old versions be accessed?**
   Permanent subpaths such as `/versions/v1.2/`, subdomains, or another URL scheme?
   *(Stable public URL requirement is in the PRD; URL scheme implementation is an architecture decision — see `docs/adr/0008`.)*

---

## 3. Content structure

17. **Should each watershed have its own content directory, or should shared content be reused across watersheds?**

   For example:
   ```text
   content/
     shared/
     horsefly/
     kettle/
   ```

18. **Which content is genuinely narrative, and which should be structured data?**
   For example, should structure-status tables be Markdown tables, YAML/JSON records, CSV files, or generated from model outputs?

19. **Will editors need to modify barrier records manually, or are all barrier and connectivity values generated from pg_featureserv?**

20. **Which tables must be human-editable?**

21. **Do content pages require reusable approved components such as callouts, metric cards, maps, charts, image galleries, or embedded reports?**

22. **Do you need rich-text editing, or is Markdown with documented conventions sufficient for most editors?**

23. **Are images and PDFs small enough to store in the repository, or do you need external object storage for media?**

24. **Do references need a formal citation model?**
   For example, BibTeX, CSL JSON, DOI metadata, or manually maintained citation entries?

25. **Should glossary terms be globally shared, watershed-specific, or both?**

26. **Should the same page support multiple watersheds through configuration, or should each watershed have independent page content?**

---

## 4. Internationalization and accessibility

27. **Is French required for the MVP, or is it a future requirement?**

28. **If French is added later, should English and French content be separate files, front-matter variants, or parallel content structures?**

29. **Who is responsible for writing and reviewing alt text for images?**

30. **Are there specific Indigenous, governmental, or partner accessibility and data-governance requirements beyond WCAG 2.1 AA?**

31. **Does the site need to meet Canadian accessibility requirements in addition to WCAG?**

---

## 5. Model data and reporting

32. **What is the authoritative source for each displayed metric?**
   pg_featureserv, precomputed files, manually reviewed tables, or a combination?

33. **Should the build fail if pg_featureserv is unavailable, or should it fall back to the last approved dataset?**

34. **Do you need to archive the exact API response used for each approved production release?**
   *(A PRD constraint; the retention mechanism is an architecture decision — see `docs/adr/0005` and `docs/adr/0008`.)*

35. **How are model results approved outside the repository today?**

36. **Should model-data validation be automated during the build?**
   For example, schema checks, row-count checks, null checks, geographic bounds, and metric consistency.

37. **Are the pg_featureserv API endpoints stable enough to be treated as a long-term data contract?**

38. **Will pg_featureserv data be fetched during the build, retained as build artifacts, or both?**
   *(PRD requires build-time fetching; snapshot-retention mechanism is an architecture decision — see `docs/adr/0005`.)*

39. **Can users compare two model versions side by side, or only view one version at a time?**

40. **Are the Component 3 and Component 6 tables generated from APIs, maintained as editorial content, or a hybrid?**

---

## 6. Content workflow boundaries

41. **What would trigger moving from the repository-managed MVP to a database-backed CMS?**

   Possible criteria:
   - More than five watersheds
   - More than ten editors
   - Need for relational records
   - Need for scheduled publishing
   - Need for non-Git editorial workflows

42. **Should a visual browser-based editorial interface be a required MVP deliverable, or only an optional convenience layer?**
   *(Architecture question about editor tooling — see `docs/adr/0003`.)*

43. **Would hosting a self-managed editorial tool be acceptable if it has infrastructure costs but no subscription fee?**

44. **Are paid services prohibited entirely, or only recurring paid CMS subscriptions?**
   This matters because hosting, mapping tiles, analytics, and object storage may also introduce costs.

45. **Is vendor portability a formal requirement?**
   Should all content remain exportable in portable formats regardless of future editorial tooling selection?

46. **If a future browser-based editor is adopted, which authentication mechanism is acceptable?**
   For example, OAuth via GitHub, SSO, or another identity provider?

---

## 7. Scope and priorities

47. **What is the true MVP if the 12-week schedule becomes constrained?**
   Minimum set:
   - Static content pages
   - Connectivity dashboard
   - Interactive map
   - HAC chart
   - Version archive
   - Multi-watershed configuration
   - Browser-based editorial interface

48. **Which requirements are mandatory for the first public release versus demonstrations or future phases?**

49. **Is the goal a production-ready public site, a technical prototype, or an internal stakeholder preview?**

50. **What does "success" mean to the project team beyond Lighthouse scores?**

51. **What content, behavior, routes, assets, or reports from the current Quarto/R-notebook publishing workflow must be preserved during migration?**
   The Quarto/R-notebook publishing workflow in this repository is being retired. Identify: Which existing URLs or routes must not break? Which downloadable files, embedded figures, or referenced reports must remain accessible? Which interactive behaviors, narrative sections, or structured tables are essential to reproduce? What content currently generated by Quarto must now be authored as repository-managed editorial content?

52. **Are there current users, partners, or external links that reference existing page URLs or assets that cannot break during migration?**

53. **Does the new application need to preserve existing SEO metadata, indexed URLs, downloadable files, and citation-ready references?**

---

## 8. Questions to resolve first

The answers to these eight will have the greatest impact on the PRD and on architecture decisions:

1. Who are the editors, and what is their comfort level with repository-based workflows?
2. Is a visual browser-based editorial interface required for the MVP, or can it follow in a later phase?
3. What must be preserved from the current Quarto/R-notebook publishing workflow during migration?
4. What hosting platform and preview-deployment approach does the team intend to use? *(ADR question — see `docs/adr/0007`.)*
5. How are model data and narrative content versioned and released together?
6. What must be immutable and permanently accessible at stable public URLs?
7. Which tables are generated model data versus editorial content?
8. What is the minimum scope for the first public release?

---

## Review Notes

Use this section to record answers, decisions, open questions, and resulting PRD or ADR changes during future review sessions.
