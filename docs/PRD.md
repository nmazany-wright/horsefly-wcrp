# Product Requirements Document (PRD)
## Horsefly Watershed Connectivity Restoration Plan (WCRP) - Platform Modernization

**Document Version:** 1.3 (Revised with CMS and build-time data architecture clarifications)
**Last Updated:** August 8, 2026  
**Status:** In Development  
**Prepared By:** GitHub Copilot with CWF Team  

---

## Executive Summary

The Horsefly WCRP platform is transitioning from a static Quarto-based document to a modern, interactive web application. This migration enables **staged deployment workflows**, **version-controlled content**, **interactive visualizations** (maps, dashboards), **flexible content management**, and **scalability to other watersheds**.

### Key Objectives
1. Enable controlled content updates via staged deployment (staging → production)
2. Provide interactive watershed connectivity maps and data exploration
3. Maintain version history for stakeholder access to previous WCRP iterations
4. Establish a reusable template framework for other watersheds
5. Improve performance, accessibility, and maintainability
6. Create a seamless content management workflow for biologists and developers

### Success Metrics
- Page load time < 2 seconds (90th percentile)
- Staging-to-production deployment time < 10 minutes
- Zero manual rendering steps needed for content updates
- Support for 5+ watersheds from single codebase
- Mobile-responsive design (90+ Lighthouse score)
- WCAG 2.1 AA accessibility compliance
- Version history accessible and functional for 100% of users

---

## 1. Problem Statement

### Current Pain Points

#### 1.1 Rigidity in Content Formatting
- **Issue**: Quarto's opinionated theme system limits customization
- **Impact**: Team cannot implement desired visual designs without fighting framework constraints
- **Example**: Adding custom layouts, branded components, or specific color schemes requires extensive CSS overrides
- **Consequence**: High friction for stakeholder review and approval cycles

#### 1.2 Manual Rendering Process for Content Updates
- **Issue**: Narrative content updates require full book re-render and redeployment
- **Current Flow**: Content changes → Manual rebuild locally → Commit → Netlify deploy → Site live (5-15 min delay)
- **Impact**: Difficult to coordinate narrative updates with model data releases
- **Scalability Problem**: Render time grows with document size; no incremental updates

#### 1.3 No Interactive Web Components
- **Issue**: Static images for maps and visualizations
- **Impact**: Users cannot explore data, filter results, or interact with connectivity information
- **Missing Features**:
  - Interactive maps (barrier locations, habitat, connectivity status)
  - Real-time dashboards
  - User-driven filtering (by priority, habitat type, status)
  - Data export/reporting

#### 1.4 Fragmented Environment Management
- **Issue**: Dual dependency systems (Python + R) with manual synchronization
- **Risk**: Cross-language breakage; difficult onboarding for new developers
- **Maintenance Burden**: Small team creates bottleneck for debugging

#### 1.5 Limited Multi-Watershed Scalability
- **Issue**: "Fork and customize" approach; no parameterization or reusable components
- **Current Workflow**: Clone repo → manually edit ~10 files → test → deploy
- **Risk**: Each fork diverges; template updates require re-merging across all instances
- **Goal**: Deploy Kettle River WCRP with 80% code reuse

#### 1.6 No Automated Testing or CI/CD
- **Issue**: Manual testing before deploy; no automated validation
- **Risk**: Broken links, API failures, rendering errors reach production
- **Impact**: Reputation damage with public stakeholders

#### 1.7 Accessibility Concerns
- **Issue**: No WCAG compliance audit; limited alt-text and semantic HTML
- **Impact**: Excludes users with disabilities; potential legal/reputational risk

#### 1.8 No Version History/Archive
- **Issue**: Partners cannot access previous versions of WCRP as model outputs evolve
- **Impact**: Loss of historical context for connectivity restoration progress

---

## 2. Solution Overview

### 2.1 High-Level Architecture

```
┌──────────────────────────────────────────────────────────────────────┐
│                    PUBLIC-FACING WEBSITE                             │
│                  (Next.js + React Frontend)                          │
│                                                                      │
│  ┌─────────────────┐  ┌──────────────────┐  ┌────────────────────┐  │
│  │ Static Pages    │  │ Interactive Maps │  │ Dashboards & Charts│  │
│  │ Editorial Copy  │  │ Barrier popups   │  │ Model summaries    │  │
│  │ Component layout│  │ Client filtering │  │ Client-side sorting │  │
│  └─────────────────┘  └──────────────────┘  └────────────────────┘  │
└──────────────────────────────────────────────────────────────────────┘
                              ↑ hydrated from build output
┌──────────────────────────────────────────────────────────────────────┐
│                    NEXT.JS BUILD PIPELINE                            │
│  - Loads Markdown/MDX editorial content from Git                     │
│  - Loads YAML/JSON watershed + component configuration               │
│  - Fetches and validates pg_featureserv model data                   │
│  - Materializes static data for approved components                  │
│  - Uses a component registry to map approved types to React          │
└──────────────────────────────────────────────────────────────────────┘
                              ↑ writes/reads via Git
┌──────────────────────────────────────────────────────────────────────┐
│                     REPOSITORY + REVIEW WORKFLOW                     │
│  - Decap CMS manages editorial copy and component configuration      │
│  - GitHub pull requests provide review and staging previews          │
│  - Git tags preserve immutable production versions                   │
└──────────────────────────────────────────────────────────────────────┘
                              ↑ authoritative data source
┌──────────────────────────────────────────────────────────────────────┐
│                       EXTERNAL MODEL DATA                            │
│  - pg_featureserv/PostGIS remains authoritative for model outputs    │
│  - No runtime API polling in the MVP unless separately approved      │
└──────────────────────────────────────────────────────────────────────┘
```

**Architecture Principle:** Decap manages what the page says and which components it uses; Next.js determines how those components render and behave.

**Content/Behavior Boundary:**
- Decap CMS manages repository-based editorial content and component configuration.
- Next.js owns page rendering, component behavior, data fetching, validation, and interactive visualization.
- Editorial content identifies which approved components should appear and provides their configuration, but does not contain application logic or arbitrary executable code.
- Model data remains sourced from pg_featureserv and is fetched or materialized during the build.
- Interactive maps, dashboards, and charts consume the build-time data and provide client-side interaction without runtime API polling.

### 2.2 Deployment & Update Workflow

```
┌─────────────────────────────────────────────────────────────────┐
│  Editorial Update Cycle                                         │
│                                                                 │
│  1. Editor updates Markdown/MDX or YAML/JSON component config   │
│  2. Decap CMS writes changes to Git                             │
│  3. GitHub pull request opens for review + staging preview      │
└─────────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│  Model Update Cycle (Outside Repo)                              │
│                                                                 │
│  1. Model runs                                                  │
│  2. QA/QC validation                                            │
│  3. Project Lead approves model results ✓                       │
└─────────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│  Build + Validation                                             │
│                                                                 │
│  1. Next.js loads editorial content and watershed config        │
│  2. Next.js fetches and validates pg_featureserv model data     │
│  3. Build materializes static JSON/GeoJSON for the deployment   │
└─────────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│  STAGING Environment                                            │
│                                                                 │
│  1. Full build completes (content, metrics, maps, charts)       │
│  2. Internal team + trusted partners review preview             │
│  3. If issues: update PR and rebuild, OR approve for production │
└─────────────────────────────────────────────────────────────────┘
                            ↓ (manual promotion)
┌─────────────────────────────────────────────────────────────────┐
│  PRODUCTION Environment                                         │
│                                                                 │
│  1. Live public website serves immutable build artifacts        │
│  2. Previous version archived with version tag                  │
│  3. Version dropdown enables access to v1.0, v1.1, v1.2, etc.  │
│  4. Interactive components hydrate in browser with build data   │
└─────────────────────────────────────────────────────────────────┘
```

**Recommended MVP Workflow:**
- Decap writes Markdown/MDX plus YAML/JSON component configuration to Git.
- GitHub pull requests provide review and staging previews.
- Next.js loads editorial content and watershed configuration during the build.
- Next.js fetches and validates pg_featureserv model data at build time.
- Interactive maps, dashboards, and charts hydrate in the browser using deployed build-time data.
- Avoid runtime API polling in the MVP unless separately approved.

### 2.3 Key Technology Decisions

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| **Frontend Framework** | Next.js 14+ (React) | SSR/SSG, API routes, Vercel deployment, version management via git tags |
| **Styling** | TailwindCSS + CSS Modules | Utility-first, consistent design system, responsive by default |
| **State Management** | React Context + component-local state | Lightweight, supports page state, filters, and synchronized UI interactions |
| **Content Management** | Decap CMS (MVP), with Payload or Strapi as self-hosted FOSS alternatives | Git-based, subscription-free editorial workflow with PR review and structured component configuration |
| **Maps & Visualization** | Mapbox GL JS + Deck.gl/Recharts | Interactive client-side filtering, zooming, popups, and chart interactions using build-time data |
| **Data Fetching** | Next.js build-time loaders + schema validation | Fetches authoritative pg_featureserv data during the build, validates it, and avoids MVP runtime polling |
| **Hosting** | Vercel (preferred) or Netlify | Optimal Next.js performance, staging/production environments, preview deployments |
| **CI/CD** | GitHub Actions | Native integration, version tagging, manual deployment triggers |
| **Testing** | Jest + React Testing Library | Standard for React, fast unit & integration tests |
| **Documentation / Content Format** | Markdown/MDX + YAML/JSON component configuration | Structured content blocks for editors, with MDX reserved for approved developer-authored pages when needed |

---

## 3. Scope Definition

### 3.1 MVP Features (Phase 1 - 3 months)

#### Frontend
- [ ] **Watershed Selection**
  - Dropdown/selector for different watersheds (Horsefly, Kettle, etc.)
  - Config-driven parameter switching
  - URL-based state (e.g., `?watershed=horsefly`)

- [ ] **Version History Selector**
  - Dropdown showing all deployed versions (v1.0, v1.1, v1.2, etc.)
  - Click to view that version's data/content
  - Clear indication of which version is "current"
  - Immutable archive (cannot edit old versions)

- [ ] **Connectivity Status Dashboard**
  - Metrics from pg_featureserv API:
    - Connected habitat (km)
    - Disconnected habitat (km)
    - % connectivity
    - Priority barriers count
    - Structures requiring assessment count
    - Non-actionable barriers count
  - Displays current deployed data (not live-polling)
  - Shows deployment timestamp ("Last updated: June 15, 2026")
  - Mobile-responsive cards/widgets

- [ ] **Interactive Barrier Map**
  - Mapbox GL base map (satellite + vector tiles)
  - All barrier locations shown as interactive symbols
  - Top 20-30 ranked structures labeled based on HAC/ranking outputs
  - Filter by:
    - Barrier type
    - Priority classification
    - Passability status
  - Click-to-details popup with barrier info
  - Zoom to watershed boundary
  - Responsive for desktop and mobile

- [ ] **Habitat Accessibility Curve (HAC)**
  - Interactive chart showing barrier rankings by upstream habitat
  - Habitat Accumulation Summary Table companion view (Horsefly Table 8 structure)
  - Sortable/filterable structure rankings
  - Export to CSV

- [ ] **Static Content Pages (from CMS)**
  - Project Overview (Markdown/MDX from Git-managed CMS)
  - Glossary (multi-language ready, auto-generated index)
  - Methods & Restoration Status (editorial content plus approved component blocks)
  - Progress Reporting (narrative + build-time data-backed metrics)
  - Structure List Status Tables grouped by structure status (Horsefly Table 11 structure)
  - References (bibliography integration)
  - Structured component blocks preferred for nontechnical editors; MDX with approved components reserved for developer-authored pages

- [ ] **Responsive Design**
  - Desktop, tablet, mobile breakpoints
  - Touch-friendly map controls
  - Accessible navigation

#### Backend / Infrastructure
- [ ] **Watershed Configuration System**
  - Configuration-driven plan entries (YAML) with shared reporting parameters:
    ```yaml
    - plan_name: Horsefly
      plan_code: hors
      plan_schema: hors
      target_species: [CH, CO, SK]
      connectivity_status_types: [spawningrearing_all]
      filter_clause: >-
        watershed_group_code = 'HORS'
    ```
  - `plan_schema` identifies the database schema name for the plan
  - `target_species` supports backend processing, but reporting output is primarily controlled by `connectivity_status_types`
  - `connectivity_status_types` accepts one or more values, such as `[spawning_all, rearing_all, spawningrearing_all]`
  - Each configured connectivity status type generates a corresponding Component 4 reporting sentence/metric output
  - Each configuration entry applies to all WCRPs created from that plan configuration
  - Dynamic API endpoint construction
  - Theme customization (colors, logo, fonts)

- [ ] **Build-time Model Data Pipeline**
  - Fetch from pg_featureserv with error handling
  - Validate model payloads during the build
  - Cache/materialize data as part of the static build
  - No runtime API polling (data is static between deployments)

- [ ] **Git-based CMS Integration**
  - Decap CMS manages repository-based editorial content and component configuration
  - GitHub pull requests provide review and staging previews
  - Component registry maps approved component types such as `connectivity-dashboard`, `barrier-map`, and `habitat-accessibility-curve` to React implementations
  - Editors configure component placement and options, but do not write React/JSX or arbitrary executable code
  - Multi-language ready (English/French)

- [ ] **Staging & Production Environments**
  - Two Vercel/Netlify projects: `staging` and `production`
  - GitHub Actions workflow to build and deploy to staging
  - Manual promotion step from staging to production
  - Version tagging in Git for archive/history

- [ ] **Version History System**
  - Each production deployment tagged in Git (v1.0, v1.1, v1.2, etc.)
  - Build process generates version metadata
  - Frontend reads version metadata to populate dropdown
  - Old versions deployable via redeploying tagged commit

- [ ] **GitHub Actions CI/CD**
  - Lint & format checks (ESLint, Prettier)
  - Build validation
  - Deploy to staging on workflow trigger
  - Manual promotion to production (via GitHub Actions)
  - Automatic version tagging on production promotion

### 3.2 Out of Scope (Phase 2+)

- [ ] User authentication / login system
- [ ] Advanced reporting (PDF export, custom dashboards)
- [ ] Real-time WebSocket updates (polling not needed; data updates on deployment)
- [ ] Multi-language UI (English only; French in CMS ready)
- [ ] Advanced analytics
- [ ] Admin panel for managing watersheds (manual config initially)
- [ ] Offline-first capabilities
- [ ] Automated model triggers (approval happens outside repo)

### 3.3 Constraints

- **Browser Support**: Modern browsers (Chrome, Firefox, Safari, Edge) + mobile
- **Data Update Frequency**: 2-3 times per year (manual trigger)
- **Approval Workflow**: Staged deployment (staging → manual approval → production)
- **Performance Budget**: 
  - Largest bundle: < 250KB (gzipped)
  - LCP (Largest Contentful Paint): < 2.5s
  - CLS (Cumulative Layout Shift): < 0.1
- **Accessibility**: WCAG 2.1 AA minimum
- **SEO**: Proper meta tags, structured data, sitemaps
- **Version History**: All previous versions must remain accessible and immutable

---

## 4. Detailed Feature Specifications

### 4.1 Watershed Selection & Configuration

**User Story:**  
*As a project partner viewing a WCRP, I want to see metrics, maps, and content specific to my watershed without any manual URL changes or configuration.*

**Functional Requirements:**
1. Watersheds selectable from dropdown menu on homepage
2. Clicking a watershed loads all relevant:
   - Content (from CMS)
   - Map layers & boundaries
   - API endpoints
   - Theme colors
3. URL reflects selection: `/watershed/horsefly` or `?watershed=horsefly`
4. Bookmark-friendly: returning to URL loads correct watershed

**Technical Details:**
- Config file structure:
  ```yaml
  - plan_name: Horsefly
    plan_code: hors
    plan_schema: hors
    target_species: [CH, CO, SK]
    connectivity_status_types: [spawningrearing_all]
    filter_clause: >-
      watershed_group_code = 'HORS'
    api_config:
      barrier_extent: /functions/postgisftw.wcrp_barrier_extent/items.json
      habitat_connectivity: /functions/postgisftw.wcrp_habitat_connectivity_status/items.json
    map_bounds: [[-120.5, 51.8], [-119.5, 52.8]]
    center_coordinates: [-120.0, 52.3]
    zoom: 9
    theme:
      primary: "#008270"
  ```
- `plan_schema` is the database schema name used when resolving plan-specific queries and assets
- `target_species` informs backend processing only and does not by itself decide which reporting sentences appear
- `connectivity_status_types` determines the reporting outputs rendered for Component 4 and may include multiple entries such as `spawning_all`, `rearing_all`, and `spawningrearing_all`
- Each plan entry is reusable across every WCRP instance generated from that configuration, rather than being tied to a single report
- React Context for global watershed state
- Next.js `useRouter` for URL parameter handling

---

### 4.2 Version History & Archive

**User Story:**  
*As a stakeholder, I want to access previous versions of the WCRP so I can see how connectivity progress has improved over time.*

**Visual Design:**
```
┌──────────────────────────────────────────────┐
│  📦 WCRP Version: [v1.2 (Current)      ↓]   │
│                                               │
│  Version History:                            │
│  • v1.2 - June 15, 2026 (Current)           │
│  • v1.1 - March 20, 2026                    │
│  • v1.0 - December 1, 2025                  │
│                                               │
│  [Click to view a different version]         │
└──────────────────────────────────────────────┘
```

**Features:**
1. Dropdown showing all deployed versions with deployment dates
2. Clicking a version loads that immutable snapshot
3. Clear badge/indicator showing "Current" version
4. URL reflects version (e.g., `/v1-1/` or `?version=v1.1`)
5. All data/content is exactly as it was when that version was deployed
6. Old versions cannot be edited (immutable archive)

**Technical Implementation:**
- Git tags for each production deployment (v1.0, v1.1, v1.2, etc.)
- Version metadata file (versions.json) generated at build time
- Vercel deployments pinned to specific commits (tagged versions)
- Frontend fetches version metadata to populate dropdown
- Clicking version redeploys tagged commit to temporary preview URL

---

### 4.3 Connectivity Status Dashboard

**User Story:**  
*As a stakeholder, I want to see at-a-glance metrics showing current habitat connectivity status, updated when new model results are released.*

**Visual Design:**
```
┌─────────────────────────────────────────────────────┐
│  🔄 Last updated: June 15, 2026 at 2:30 PM         │
├─────────────────────────────────────────────────────┤
│                                                       │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐          │
│  │ Connected│  │Disconn.  │  │Connected │          │
│  │ 245.3 km │  │ 67.8 km  │  │ 78.3%    │          │
│  └──────────┘  └──────────┘  └──────────┘          │
│                                                       │
│  ┌────────────────────────────────────────────────┐ │
│  │ Barriers to Address                            │ │
│  │ ─────────────────────────────────────────────  │ │
│  │ • Priority barriers: 42                        │ │
│  │ • Require further assessment: 15               │ │
│  │ • Non-actionable: 8                            │ │
│  └────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────┘
```

**Metrics Displayed:**
1. Connected habitat (km) for each configured `connectivity_status_type`
2. Disconnected habitat (km) for each configured `connectivity_status_type`
3. % connectivity for each configured `connectivity_status_type`
4. Count: Priority barriers
5. Count: Structures requiring assessment
6. Count: Non-actionable barriers

**Component 4 Reporting Rules:**
- The dashboard/reporting layer must generate one sentence/metric output per configured `connectivity_status_type`
- Supported configurations may include multiple values, such as `spawning_all`, `rearing_all`, and `spawningrearing_all`
- `target_species` alone must not determine which connectivity sentence metrics are shown; `connectivity_status_types` controls the reporting output

**Data Source:**
- `GET https://cabd-pro.cwf-fcf.org/bcfishpass/functions/postgisftw.wcrp_habitat_connectivity_status/items.json?watershed_group_code=HORS&habitat_type=`
- Fetched **at build time** via Next.js `getStaticProps`
- Data remains static until next deployment

**Update Strategy:**
- Data updates **only on deployment** (no client-side polling)
- Show "Last updated" timestamp with deployment date/time
- Timestamp is static (does not change until next deployment)
- Deployment timestamp comes from build metadata
- Error state with message if API unavailable during build

**Accessibility:**
- Semantic HTML (main, article, section tags)
- Color contrast > 4.5:1 for all text
- Keyboard navigation for all interactive elements
- Screen reader friendly metric labels

---

### 4.4 Interactive Barrier Map

**User Story:**  
*As a biologist planning restoration work, I want to see all barriers in the watershed on a map, filtered by priority, so I can prioritize fieldwork and track progress.*

**Map Features:**
1. **Base Layers:**
   - Satellite imagery (default)
   - Vector street map
   - Terrain view
   - Togglable via layer control

2. **Marker Layers:**
   - Barrier locations (from pg_featureserv, fetched at build)
   - Habitat zones (background polygons)
   - Watershed boundary highlight
   - All barriers shown as symbols
   - Only the top 20-30 structures labeled, based on HAC/ranking output

3. **Filtering:**
   - Barrier type (dropdown): All, dam, weir, ford, etc.
   - Priority (checkbox): High, Medium, Low, Unknown
   - Passability status (checkbox): Confirmed, Potential, Unknown
   - Real-time map refresh on filter change (client-side only)

4. **Interaction:**
   - Click barrier → popup with details:
     - Name / ID
     - Type, priority
     - Upstream habitat (km)
     - Current passability status
     - Link to detailed barrier record (if available)
   - Hover → highlight cluster
   - Zoom controls
   - Search by barrier name (optional Phase 2)

5. **Responsive:**
   - Full screen on desktop
   - Bottom sheet modal on mobile
   - Touch-friendly controls

**Map Symbolization Requirements (Component 1):**
- Ranked structure status colors:
  - Rehabilitated barrier: green
  - Non-actionable barrier: red
  - Priority barrier: yellow
  - Data-deficient barrier: purple
  - Unassessed structure: gray/white
- Connectivity model colors:
  - Connected habitat: blue
  - Disconnected habitat: red
- Accessibility model linework:
  - Naturally accessible waterbodies: dark lines
  - Naturally inaccessible waterbodies: light lines

**Technical Implementation:**
- Library: Mapbox GL JS
- Data source: `GET https://cabd-pro.cwf-fcf.org/bcfishpass/functions/postgisftw.wcrp_barrier_extent/items.json?watershed_group_code=HORS&barrier_type=`
- Next.js fetches and validates the source data at build time, then deploys static map-ready data artifacts
- Editors may place a `barrier-map` block and configure approved options, but map behavior remains owned by Next.js
- Filtering, zooming, popups, label toggles, and related interactions run entirely client-side with deployed build-time data
- Avoid runtime API polling in the MVP unless separately approved
- Performance: Cluster markers at zoom < 12, individual markers at zoom > 12

### 4.5 Habitat Accessibility Curve (HAC)

**User Story:**  
*As a project manager, I want to see which structures would unlock the most habitat if removed, so I can communicate ROI to funders.*

**Visualization:**
- Interactive line/bar chart showing:
  - X-axis: Structures (ranked by habitat upstream)
  - Y-axis: Cumulative km of habitat accessible
  - Color-coded by priority
  - Tooltip on hover: structure name, km gain, priority

**Data Processing:**
- Fetch barrier extent data from pg_featureserv at build time
- Validate and materialize the deployment dataset during the build
- Calculate cumulative habitat upstream of each barrier
- Sort by km (descending)
- Render as interactive chart (Recharts or Chart.js)

**Component 3: Habitat Accumulation Summary Table**
- Based on the existing Horsefly WCRP Table 8
- Required columns:
  - Barrier ID
  - Site Name
  - Structure Status
  - Structure Rank
  - Average Habitat Upstream of Structure (km)
  - Actual Habitat Upstream of Structure (km)
- Average habitat upstream represents the habitat gain averaged across sets / potential gain if passage is restored
- Actual habitat upstream represents the actual amount of habitat currently upstream of the structure

**Interactivity:**
- Click structure on chart → highlight on map
- Hover for details popup
- Export data as CSV
- Sorting/filtering interactions operate client-side on build-time data

### 4.6 Static Content Pages (CMS Integration)

**Core Principle:** Decap manages what the page says and which components it uses; Next.js determines how those components render and behave.

**Pages to Create in CMS:**
1. **Project Overview**
   - History, goals, partners
   - Watershed ecology
   - Anadromous salmon species focus

2. **Glossary**
   - Auto-indexed terms
   - Definitions with images
   - Filterable A-Z

3. **Restoration Methods**
   - Removal strategies
   - Habitat assessments
   - Best practices
   - Case studies (embedded through approved components where needed)

4. **Progress Reporting**
   - Summary narrative (updated 2-3x per year)
   - Progress metrics table
   - Goals and achievements
   - Connectivity status sentences generated from configured `connectivity_status_types`

5. **Structure List Status Tables**
   - Based on the existing Horsefly WCRP Table 11
   - Grouped by structure status
   - Retains narrative notes and external assessment/supporting links
   - Required columns:
     - Barrier ID
     - Site Name
     - Watershed Name
     - Structure Type
     - Assessment Step Completed
     - Next Steps
     - Notes
     - Supporting Links

6. **References**
   - Bibliography (from CMS or BibTeX)
   - Report links
   - Downloadable PDFs

**Recommended CMS Strategy:**
- Decap CMS is the MVP CMS because it preserves the Git-based, subscription-free workflow.
- Decap writes Markdown/MDX plus YAML/JSON component configuration to Git.
- GitHub pull requests provide review, approval, and staging previews before merge.
- Next.js loads editorial content and watershed configuration during the build.
- Next.js fetches and validates pg_featureserv model data at build time.
- The CMS is not the source of truth for model outputs; pg_featureserv remains authoritative for model-backed data.

**Rendering Architecture:**
- Editorial content identifies which approved components should appear and provides their configuration, but does not contain application logic or arbitrary executable code.
- A component registry maps approved component types such as `connectivity-dashboard`, `barrier-map`, and `habitat-accessibility-curve` to React implementations.
- Editors configure component placement and options, but do not write React/JSX or arbitrary executable code.
- Interactive maps, dashboards, and charts hydrate in the browser and perform filtering, zooming, sorting, popups, and other client-side interactions using the deployed build-time data.
- Structured component blocks are preferred for nontechnical editors, while MDX with approved components may be reserved for developer-authored pages.
- Arbitrary JSX/component execution is not part of the editor-facing workflow.

**Representative Structured Configuration Example:**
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

**Supported Editorial Model:**
- Markdown/MDX front matter stores page metadata, slug, SEO fields, and watershed targeting.
- YAML/JSON component blocks store approved component types and options.
- Developer-authored MDX may be used sparingly for special pages with approved components, but nontechnical editors should primarily use structured blocks.
- Build-time validation should reject unknown component types or invalid option schemas before deployment.

**FOSS / Hosted Alternatives:**
- Self-hosted FOSS alternatives for future structured-content needs: Payload CMS or Strapi Community Edition.
- Paid hosted fallbacks if Git-based editing proves insufficient: Sanity or Contentful.

### 4.7 Navigation & Layout

**Header:**
- Logo (customizable per watershed)
- Watershed selector (dropdown)
- Version selector (dropdown)
- Main nav: Overview | Glossary | Methods | Progress | References
- Mobile: hamburger menu
- Accessibility: Skip to content link, proper heading hierarchy

**Sidebar (optional, Phase 2):**
- Quick stats
- Latest updates
- Related links

**Footer:**
- Canadian Wildlife Federation branding
- Links: Terms, Privacy, Accessibility Statement
- Social media
- Contact info

---

## 5. User Stories & Acceptance Criteria

### US-001: View Horsefly WCRP Dashboard (Current Version)
**As a** public stakeholder  
**I want to** see current connectivity status and barrier information for the Horsefly River  
**So that** I understand progress toward restoration goals

**Acceptance Criteria:**
- [ ] Dashboard loads within 2 seconds
- [ ] Displays connected/disconnected habitat, barrier counts
- [ ] Generates one Component 4 sentence/metric output for each configured `connectivity_status_type`
- [ ] Connectivity sentence outputs are controlled by `connectivity_status_types`, not by `target_species` alone
- [ ] All metrics are from current deployed model data
- [ ] "Last updated" timestamp shows deployment date/time
- [ ] Page is mobile-responsive
- [ ] All text meets WCAG AA contrast requirements

---

### US-002: Access Previous WCRP Versions
**As a** a project partner  
**I want to** view previous versions of the WCRP to track connectivity progress over time  
**So that** I can demonstrate improvements to stakeholders and funders

**Acceptance Criteria:**
- [ ] Version dropdown shows all deployed versions (v1.0, v1.1, v1.2, etc.)
- [ ] Clicking a version loads that exact snapshot (immutable)
- [ ] Version-specific data/content is displayed correctly
- [ ] Current version is clearly marked/badged
- [ ] Deployment date is shown for each version
- [ ] Cannot edit old versions (immutable archive)
- [ ] Version selector works on mobile

---

### US-003: Explore Barriers on Interactive Map
**As a** biologist or restoration planner  
**I want to** filter barriers by type and priority and see them on a map  
**So that** I can identify restoration opportunities

**Acceptance Criteria:**
- [ ] Map displays all barriers by default
- [ ] Only the top 20-30 ranked structures are labeled on the map
- [ ] Structure status, connectivity, and accessibility symbolization follow the documented color/line conventions
- [ ] Filter controls (type, priority, status) work without page reload
- [ ] Clicking a barrier shows name, type, upstream habitat, priority
- [ ] Markers cluster at low zoom, expand at high zoom
- [ ] Mobile: map is usable on small screens with bottom sheet popup
- [ ] Accessibility: all controls keyboard-navigable

---

### US-004: Prepare New Model Release for Public
**As a** repo manager  
**I want to** trigger a build/deployment when the project lead approves new model results  
**So that** partners can access updated connectivity data

**Acceptance Criteria:**
- [ ] GitHub Actions workflow is triggered via manual button click
- [ ] Workflow fetches latest model data from pg_featureserv
- [ ] Workflow fetches latest content from CMS
- [ ] Build completes and deploys to staging environment
- [ ] Staging environment is accessible to internal team + trusted partners
- [ ] Can review data, narrative updates, visualizations in staging
- [ ] Manual promotion button available to move staging to production
- [ ] Production deployment creates Git tag for version archive (v1.3, etc.)
- [ ] Version dropdown on live site shows new version as "Current"

---

### US-005: Access WCRP Content on Mobile
**As a** a field biologist  
**I want to** view methods, glossary, and progress on my phone  
**So that** I have reference material in the field

**Acceptance Criteria:**
- [ ] All pages render correctly on phones (320px+)
- [ ] Touch targets are 44x44px minimum
- [ ] Text is readable without zooming
- [ ] Map controls are usable on mobile
- [ ] Images/tables scale appropriately
- [ ] Lighthouse Mobile score > 90

---

### US-006: Review WCRP Reporting Tables
**As a** restoration planner
**I want to** review the standard WCRP summary and status tables for the active plan
**So that** I can compare habitat opportunity, structure status, and assessment follow-up in a consistent format

**Acceptance Criteria:**
- [ ] Component 3 Habitat Accumulation Summary Table matches the Horsefly Table 8 column set
- [ ] Component 3 distinguishes average habitat upstream from actual habitat upstream
- [ ] Component 6 Structure List Status Tables are grouped by structure status
- [ ] Component 6 tables match the Horsefly Table 11 column set
- [ ] Notes and supporting/external assessment links are retained in Component 6 outputs

---

## 6. Success Metrics & KPIs

### Performance Metrics
| Metric | Target | Measurement |
|--------|--------|-------------|
| Page Load Time (LCP) | < 2.5s | Lighthouse, Real User Monitoring |
| First Contentful Paint | < 1.2s | Lighthouse |
| Cumulative Layout Shift | < 0.1 | Lighthouse |
| Bundle Size (JS) | < 250KB gzip | webpack-bundle-analyzer |
| Staging-to-Production Deployment | < 10 min | GitHub Actions log |

### User Engagement
| Metric | Target | Measurement |
|--------|--------|-------------|
| Bounce Rate | < 30% | Google Analytics |
| Avg. Session Duration | > 3 min | Google Analytics |
| Map Interaction Rate | > 40% of users | Custom event tracking |
| Mobile Traffic | > 40% | Google Analytics |
| Version History Access | > 20% of users | Custom event tracking |

### Reliability
| Metric | Target | Measurement |
|--------|--------|-------------|
| Uptime | 99.9% | Vercel monitoring |
| Build Success Rate | 99% | GitHub Actions |
| API Data Accuracy | 100% | Manual QA on each deployment |

### Accessibility
| Metric | Target | Measurement |
|--------|--------|-------------|
| WCAG 2.1 AA Compliance | 100% | Automated + manual audit |
| Lighthouse Accessibility | > 95 | Lighthouse CI |
| Keyboard Navigation | 100% of UI | Manual testing |

### Business Metrics
| Metric | Target | Measurement |
|--------|--------|-------------|
| Stakeholder Satisfaction | > 4/5 | Survey post-launch |
| Code Reusability | 80% across watersheds | GitHub PR review |
| Time to Deploy New Watershed | < 4 hours | Process tracking |
| Update Deployment Time | 15-30 min (staging build + review) | GitHub Actions + manual steps |

---

## 7. Timeline & Milestones

### Phase 1: MVP Development (12 weeks)

| Week | Milestone | Deliverables |
|------|-----------|--------------|
| 1-2 | Project Setup & Architecture | Repo structure, CMS setup, dev environment |
| 3-4 | Watershed Config System | Config schema, dynamic API client, theme system |
| 5-6 | CMS Integration | Content models, build-time rendering, page templates |
| 7-8 | Dashboard, Metrics & Version History | Metric cards, version dropdown, archive system |
| 9-10 | Interactive Map | Mapbox GL integration, filtering, responsive |
| 11-12 | Staging/Production CI/CD, Testing & Optimization | GitHub Actions workflows, unit tests, accessibility audit |
| 12 | Launch | Deploy to production, documentation, team training |

### Phase 2: Enhancement (Quarters 2-3)
- User authentication (optional)
- Multi-language UI (French)
- Admin dashboard for version management
- Advanced analytics & reporting
- Automated data validation in CI/CD

### Phase 3: Scale (Quarter 4+)
- Deploy 2-3 additional watersheds
- Community feedback integration
- Advanced search & discovery
- Integration with other conservation tools
- Mobile app (native)

---

## 8. Tech Stack Details

### Frontend Dependencies
```json
{
  "next": "^14.0.0",
  "react": "^18.2.0",
  "axios": "^1.6.0",
  "mapbox-gl": "^2.15.0",
  "deck.gl": "^9.0.0",
  "recharts": "^2.10.0",
  "tailwindcss": "^3.3.0",
  "@heroicons/react": "^2.0.0",
  "@mdx-js/react": "^3.0.0",
  "gray-matter": "^4.0.3",
  "zod": "^3.23.0",
  "decap-cms-app": "^3.3.3"
}
```

### Development Dependencies
```json
{
  "typescript": "^5.2.0",
  "eslint": "^8.48.0",
  "prettier": "^3.0.0",
  "jest": "^29.7.0",
  "@testing-library/react": "^14.0.0",
  "cypress": "^13.3.0"
}
```

### Deployment & Infrastructure
- **Hosting**: Vercel (recommended) or Netlify
- **Environments**: Staging (auto-deploy on workflow trigger) + Production (manual promotion)
- **Database**: Managed by existing pg_featureserv
- **CMS Backend**: Decap CMS admin with GitHub as the Git/content backend (Payload/Strapi self-hosted or Sanity/Contentful hosted only if later approved)
- **CI/CD**: GitHub Actions (build trigger, version tagging, deployment)
- **Monitoring**: Vercel Analytics + Sentry for error tracking
- **DNS**: Existing CWF domain (e.g., wcrp.cwf-fcf.org)

---

## 9. Risk Analysis

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|-----------|
| API changes/downtime during build | Low | High | Fallback static data, error handling in build step, notifications |
| CMS learning curve for content team | Medium | Medium | Documentation + training session + templates |
| Version history management complexity | Medium | Medium | Automated Git tagging, clear documentation, staging preview |
| Tight timeline with small team | High | High | Clear scope, MVP prioritization, no scope creep |
| Performance issues with large datasets | Low | High | Database indexing, pagination, caching, build-time optimization |
| Browser compatibility issues | Low | Medium | BrowserStack testing, polyfills |

---

## 10. Glossary & Definitions

| Term | Definition |
|------|-----------|
| **WCRP** | Watershed Connectivity Restoration Plan |
| **Barrier** | Structure (dam, weir, ford, etc.) that impedes fish passage |
| **Habitat Connectivity** | Degree to which spawning/rearing habitat is accessible to anadromous fish |
| **pg_featureserv** | PostGIS spatial data API serving watershed barrier and habitat data |
| **Decap CMS** | Git-backed CMS used for repository-based editorial content and approved component configuration |
| **Component Registry** | Next.js mapping from approved component types (for example `barrier-map`) to React implementations |
| **Build-time Data** | Model data fetched and validated during the build, then deployed as static artifacts for client-side interaction |
| **Headless CMS** | Content management approach where editorial content is decoupled from presentation logic and rendering behavior |
| **Staging Environment** | Preview/testing deployment where team can review updates before production |
| **Production Environment** | Live public website accessed by stakeholders |
| **Version History** | Archive of all past WCRP deployments accessible via dropdown selector |
| **Stakeholder** | Public, conservation partner, Indigenous group, government agency viewing WCRP |

---

## 11. Appendices

### A. API Response Examples

#### Barrier Extent API
**Request:**
```
GET https://cabd-pro.cwf-fcf.org/bcfishpass/functions/postgisftw.wcrp_barrier_extent/items.json?watershed_group_code=HORS&barrier_type=
```

**Response (GeoJSON):**
```json
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "id": "12345",
      "geometry": {
        "type": "Point",
        "coordinates": [-120.123, 52.456]
      },
      "properties": {
        "barrier_name": "Example Dam",
        "barrier_type": "dam",
        "priority": "high",
        "passability_status": "confirmed",
        "upstream_habitat_km": 45.3
      }
    }
  ],
  "numberMatched": 287,
  "numberReturned": 10
}
```

#### Habitat Connectivity API
**Request:**
```
GET https://cabd-pro.cwf-fcf.org/bcfishpass/functions/postgisftw.wcrp_habitat_connectivity_status/items.json?watershed_group_code=HORS&habitat_type=
```

**Response (JSON):**
```json
{
  "features": [
    {
      "properties": {
        "metric_name": "accessible_spawningrearing_all",
        "value": 245.3,
        "unit": "km"
      }
    },
    {
      "properties": {
        "metric_name": "disconnected_spawningrearing_all",
        "value": 67.8,
        "unit": "km"
      }
    },
    {
      "properties": {
        "metric_name": "priority_barriers",
        "value": 42,
        "unit": "count"
      }
    }
  ]
}
```

### B. Watershed Configuration Example

```yaml
- plan_name: Horsefly
  plan_code: hors
  plan_schema: hors
  description: The Horsefly River is a tributary of the Quesnel River in central British Columbia.
  region: Central BC
  target_species: [CH, CO, SK]
  connectivity_status_types: [spawning_all, rearing_all, spawningrearing_all]
  filter_clause: >-
    watershed_group_code = 'HORS'
  api_config:
    base_url: https://cabd-pro.cwf-fcf.org/bcfishpass/functions/postgisftw
    endpoints:
      barrier_extent: wcrp_barrier_extent/items.json
      habitat_connectivity: wcrp_habitat_connectivity_status/items.json
  map_config:
    center: [-120.0, 52.3]
    zoom: 9
    bounds: [[-120.5, 51.8], [-119.5, 52.8]]
    style: mapbox://styles/mapbox/satellite-v9
  theme:
    primary: "#008270"
    secondary: "#2d6a6a"
    accent: "#e67e22"
    neutral: "#f6f6f6"
  content:
    cms_id: horsefly
    logo: images/horsefly-logo.png
    partner_logo: images/partners.png
  status: active
  launch_date: 2026-08-15
```

- `plan_schema` is the database schema name for the configured plan
- `target_species` supports backend processing and filtering logic, but does not alone determine reporting sentences
- `connectivity_status_types` supports one or more entries; each entry produces a corresponding Component 4 reporting sentence/metric output
- Each configuration entry is shared by all WCRPs created from that plan configuration

### C. Recommended Headless CMS Comparison

| Option | Hosting | Pricing / License | Best Fit | Recommendation |
|--------|---------|-------------------|----------|----------------|
| **Decap CMS** | Self-hosted admin + Git backend | Open-source, subscription-free | Git-managed Markdown/MDX and YAML/JSON component configuration | ⭐ **Recommended MVP** |
| **Payload CMS** | Self-hosted application + database | Open-source | Future structured-content workflows needing richer admin/data modeling | Viable FOSS alternative |
| **Strapi Community Edition** | Self-hosted application + database | Open-source | Conventional API-first CMS with more operational overhead | Viable FOSS alternative |
| **Sanity** | Cloud (managed) | Paid hosted fallback | Hosted editorial workflows if self-managed Git editing proves insufficient | Optional fallback |
| **Contentful** | Cloud (managed) | Paid hosted fallback | Hosted editorial workflows if enterprise CMS features are later required | Optional fallback |

**Recommendation: Decap CMS for MVP**
- Preserves the previously established Git-based, subscription-free CMS decision
- Aligns with Markdown/MDX content, YAML/JSON component configuration, and GitHub pull-request review
- Keeps application logic in Next.js rather than in editor-authored content
- Supports future migration to Payload, Strapi, Sanity, or Contentful if requirements outgrow the MVP workflow

### D. GitHub Actions Deployment Workflow (High-level)

```yaml
name: Deploy WCRP Update

on:
  workflow_dispatch:  # Manual trigger

jobs:
  build-and-deploy-staging:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Load editorial content and config
        run: |
          # Read Markdown/MDX plus YAML/JSON component blocks from Git
          npm run content:validate
      - name: Fetch latest model data
        run: |
          # Fetch authoritative pg_featureserv data for the build
          curl https://cabd-pro.cwf-fcf.org/bcfishpass/... > data.json
      - name: Build site
        run: npm run build
      - name: Deploy to staging
        run: vercel deploy --prod

  promote-to-production:
    # Manual GitHub action to promote staging to production
    # Creates Git tag (v1.2, v1.3, etc.)
    # Deploys to production environment
```

---

## 12. Sign-Off

| Role | Name | Date | Signature |
|------|------|------|-----------|
| Product Owner | CWF Team | Aug 8, 2026 | TBD |
| Lead Developer | TBD | TBD | TBD |
| Project Manager | TBD | TBD | TBD |

---

**Document Control**
- Version: 1.3 (Revised with CMS and build-time data architecture clarifications)
- Status: In Review
- Last Modified: August 8, 2026
- Next Review: Post-feedback incorporation
