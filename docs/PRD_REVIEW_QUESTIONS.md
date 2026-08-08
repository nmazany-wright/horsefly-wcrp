# PRD Review Questions

This document captures the questions to review while refining the Product Requirements Document for the Horsefly WCRP platform modernization.

## 1. Content ownership and editing

1. **Who will actually edit content?**  
   Developers, biologists, project managers, communications staff, or external partners?

2. **How comfortable are editors with GitHub pull requests?**  
   Would a GitHub web editor be acceptable, or is a visual CMS interface essential?

3. **Is editorial approval already handled through GitHub, or must the PRD define a new approval process?**

4. **Should every content change require a pull request, or should trusted editors be able to publish directly to a branch?**

5. **Does content need drafts that are invisible to everyone except selected reviewers?**

6. **Do you need scheduled publishing—for example, publish a progress report on a specific date?**

7. **Should content changes and model-data updates be released together, or independently?**

8. **Who has final authority to approve a production release?**  
   Repo manager, project lead, biologist, communications lead, or someone else?

## 2. GitHub and deployment workflow

9. **Is GitHub the accepted system of record for all narrative content, configuration, and release history?**

10. **Should staging deploy automatically for every pull request, or only when manually triggered?**

11. **Should production deployment happen automatically after merge, or require a separate manual approval?**

12. **Is the intended hosting platform actually Vercel, Netlify, GitHub Pages, or something else?**  
   The current PRD mentions both Vercel and Netlify.

13. **Do you need preview URLs for individual pull requests?**

14. **How should a production version be named?**  
   Semantic versions such as `v1.3`, dates such as `2026-08-15`, or model-release identifiers?

15. **What exactly must be immutable?**  
   The website snapshot, model data, narrative content, configuration, images, or all of them?

16. **How should old versions be accessed?**  
   Permanent URLs, subpaths such as `/versions/v1.2/`, subdomains, GitHub release artifacts, or redeployed previews?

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
   For example, should structure-status tables be Markdown tables, YAML/JSON records, CSV files, or generated directly from model outputs?

19. **Will editors need to modify barrier records manually, or are all barrier and connectivity values generated from pg_featureserv?**

20. **Which tables must be human-editable?**

21. **Do content pages require reusable components such as callouts, metric cards, maps, charts, image galleries, or embedded reports?**

22. **Do you need rich-text editing, or is Markdown with documented conventions sufficient?**

23. **Are images and PDFs small enough to store in Git, or do you need object storage for media?**

24. **Do references need a formal citation model?**  
   For example, BibTeX, CSL JSON, DOI metadata, or manually maintained citation entries?

25. **Should glossary terms be globally shared, watershed-specific, or both?**

26. **Should the same page support multiple watersheds through configuration, or should each watershed have independent page content?**

## 4. Internationalization and accessibility

27. **Is French required for MVP, or merely a future possibility?**

28. **If French is added later, should English and French content be separate files, front-matter variants, or parallel branches?**

29. **Who is responsible for writing and reviewing alt text for images?**

30. **Are there specific Indigenous, governmental, or partner accessibility and data-governance requirements beyond WCAG 2.1 AA?**

31. **Does the site need to meet Canadian accessibility requirements in addition to WCAG?**

## 5. Model data and reporting

32. **What is the authoritative source for each displayed metric?**  
   pg_featureserv, precomputed files, R outputs, manually reviewed tables, or a combination?

33. **Should the build fail if the API is unavailable, or should it use the last approved dataset?**

34. **Do you need to archive the exact API response used for each production release?**

35. **How are model results approved outside the repository today?**

36. **Should model-data validation be automated in CI?**  
   For example, schema checks, row-count checks, null checks, geographic bounds, and metric consistency.

37. **Are the API endpoints stable enough to be hard-coded in the PRD, or should endpoint configuration be treated as replaceable?**

38. **Will pg_featureserv data be fetched during the build, committed into the repository, or both?**

39. **Can users compare two model versions, or only view one version at a time?**

40. **Are the Component 3 and Component 6 tables generated from APIs, maintained as editorial content, or a hybrid?**

## 6. CMS decision boundaries

41. **What would trigger moving from the Git-based MVP to a database-backed CMS?**

   Possible criteria:
   - More than five watersheds
   - More than ten editors
   - Need for relational records
   - Need for scheduled publishing
   - Need for non-Git editorial workflows

42. **Should Decap CMS be a required MVP deliverable, or only an optional convenience layer?**

43. **Would hosting a self-managed CMS be acceptable if it has infrastructure costs but no subscription fee?**

44. **Are paid services prohibited entirely, or only paid CMS subscriptions?**  
   This matters because Vercel, Netlify, Mapbox, Sentry, analytics, and object storage may also introduce costs.

45. **Should the PRD compare specific FOSS licenses and operational requirements?**

46. **Is vendor portability a formal requirement?**  
   For example, should all content remain exportable as Markdown/MDX regardless of future CMS selection?

## 7. Scope and priorities

47. **What is the true MVP if the 12-week schedule becomes constrained?**  
   Choose the minimum set:
   - Static content pages
   - Dashboard
   - Interactive map
   - HAC chart
   - Version archive
   - Multi-watershed configuration
   - CMS/editor interface

48. **Which requirements are mandatory for the first public release versus demonstrations or future phases?**

49. **Is the goal a production-ready public site, a technical prototype, or an internal stakeholder preview?**

50. **What does “success” mean to the project team beyond Lighthouse scores?**

51. **Which existing Quarto features must be preserved exactly?**

52. **Are there current users, partners, or URLs that cannot break during migration?**

53. **Does the new Next.js site need to preserve existing SEO metadata, indexed URLs, downloadable files, and citations?**

## 8. Questions to resolve first

The answers to these eight will have the greatest impact on the PRD:

1. Who are the editors?
2. Is GitHub-based review acceptable to them?
3. Is Decap CMS required or optional?
4. What hosting platform is the actual target?
5. How are model data and narrative content versioned together?
6. What must be immutable and permanently accessible?
7. Which tables are generated data versus editorial content?
8. What is the minimum public-release scope?

## Review Notes

Use this section to record answers, decisions, open questions, and resulting PRD changes during future review sessions.
