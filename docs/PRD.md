# Product Requirements Document (PRD)
## Horsefly Watershed Connectivity Restoration Plan (WCRP) - Platform Modernization

**Document Version:** 1.0  
**Last Updated:** August 8, 2026  
**Status:** In Development  
**Prepared By:** GitHub Copilot with CWF Team  

---

## Executive Summary

The Horsefly WCRP platform is transitioning from a static Quarto-based document to a modern, interactive web application. This migration enables **live data updates**, **interactive visualizations** (maps, dashboards), **flexible content management**, and **scalability to other watersheds**.

### Key Objectives
1. Enable real-time reporting with live API data feeds
2. Provide interactive watershed connectivity maps and data exploration
3. Establish a reusable template framework for other watersheds
4. Improve performance, accessibility, and maintainability
5. Create a seamless content management workflow for biologists and developers

### Success Metrics
- Page load time < 2 seconds (90th percentile)
- Data updates reflected within 5 minutes of API change
- Zero manual rendering steps needed for content updates
- Support for 5+ watersheds from single codebase
- Mobile-responsive design (90+ Lighthouse score)
- WCAG 2.1 AA accessibility compliance

---

## 1. Problem Statement

### Current Pain Points

#### 1.1 Rigidity in Content Formatting
- **Issue**: Quarto's opinionated theme system limits customization
- **Impact**: Team cannot implement desired visual designs without fighting framework constraints
- **Example**: Adding custom layouts, branded components, or specific color schemes requires extensive CSS overrides
- **Consequence**: High friction for stakeholder review and approval cycles

#### 1.2 Manual Live Update Process
- **Issue**: Data updates require full book re-render and redeployment
- **Current Flow**: Data changes → Manual rebuild → Commit → Netlify deploy → Site live (5-15 min delay)
- **Impact**: Cannot advertise "live updates" to stakeholders; users see stale data for extended periods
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

---

## 2. Solution Overview

### 2.1 High-Level Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                    PUBLIC-FACING WEBSITE                      │
│                  (Next.js + React Frontend)                   │
│                                                               │
│  ┌─────────────────┐  ┌──────────────────┐  ┌────────────┐  │
│  │   Static Pages  │  │ Interactive Maps │  │  Dashboard │  │
│  │  (Content CMS)  │  │   & Visualizations  │  │ (Live Data)│  │
│  └─────────────────┘  └──────────────────┘  └────────────┘  │
│                                                               │
└──────────────────────────────────────────────────────────────┘
                            ↓ fetches
┌──────────────────────────────────────────────────────────────┐
│                      API LAYER                                │
│                                                               │
│  ┌─────────────────────────────────────┐                     │
│  │  API Client / Cache Layer           │                     │
│  │  - pg_featureserv barrier data      │                     │
│  │  - pg_featureserv connectivity      │                     │
│  │  - Polling / incremental updates    │                     │
│  └─────────────────────────────────────┘                     │
└──────────────────────────────────────────────────────────────┘
                            ↓
┌──────────────────────────────────────────────────────────────┐
│                   EXTERNAL DATA SOURCES                       │
│                                                               │
│  ┌──────────────────┐  ┌──────────────────────────────────┐  │
│  │ pg_featureserv   │  │  Headless CMS (Content)          │  │
│  │  PostGIS API     │  │  - Methods, sections, metadata   │  │
│  │                  │  │  - Rich text, images, references │  │
│  └──────────────────┘  └──────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────┘
```

### 2.2 Key Technology Decisions

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| **Frontend Framework** | Next.js 14+ (React) | SSR/SSG, API routes, Vercel deployment, large ecosystem |
| **Styling** | TailwindCSS + CSS Modules | Utility-first, consistent design system, responsive by default |
| **State Management** | React Context + React Query | Lightweight, excellent for API data fetching & caching |
| **Content Management** | Headless CMS (Sanity or Contentful recommended) | Decoupled content, multi-format output, easy for non-devs |
| **Maps & Visualization** | Mapbox GL JS + Deck.gl | Interactive, real-time capable, beautiful cartography |
| **Data Fetching** | React Query + Axios | Built-in caching, auto-refetching, error handling |
| **Hosting** | Vercel (preferred) or Netlify | Optimal Next.js performance, auto-deployment, edge functions |
| **CI/CD** | GitHub Actions | Native integration, free for public repos |
| **Testing** | Jest + React Testing Library | Standard for React, fast unit & integration tests |
| **Documentation** | MDX (Markdown + React components) | Combines content authoring with interactive examples |

---

## 3. Scope Definition

### 3.1 MVP Features (Phase 1 - 3 months)

#### Frontend
- [ ] **Dynamic Watershed Selection**
  - Dropdown/selector for different watersheds (Horsefly, Kettle, etc.)
  - Config-driven parameter switching
  - URL-based state (e.g., `?watershed=horsefly`)

- [ ] **Interactive Connectivity Status Dashboard**
  - Live metrics from pg_featureserv API:
    - Connected habitat (km)
    - Disconnected habitat (km)
    - % connectivity
  - Auto-refresh every 5 minutes
  - Mobile-responsive cards/widgets

- [ ] **Interactive Barrier Map**
  - Mapbox GL base map (satellite + vector tiles)
  - Barrier locations as interactive markers (barriers/structures)
  - Filter by:
    - Barrier type
    - Priority classification
    - Passability status
  - Click-to-details popup with barrier info
  - Zoom to watershed boundary

- [ ] **Habitat Accessibility Curve (HAC)**
  - Recreate Quarto HAC visualization as interactive chart (Chart.js or Recharts)
  - Sortable/filterable structure rankings
  - Export to CSV

- [ ] **Static Content Pages (from CMS)**
  - Project Overview (markdown from CMS)
  - Glossary (multi-language ready, auto-generated index)
  - Methods & Restoration Status (with embedded images/tables)
  - Progress Reporting (narrative + data-backed metrics)
  - References (bibliography integration)

- [ ] **Responsive Design**
  - Desktop, tablet, mobile breakpoints
  - Touch-friendly map controls
  - Accessible navigation

#### Backend / Infrastructure
- [ ] **Watershed Configuration System**
  - `watershed-config.json` with parameters:
    ```json
    {
      "id": "horsefly",
      "name": "Horsefly River",
      "code": "HORS",
      "apiBaseUrl": "https://cabd-pro.cwf-fcf.org/bcfishpass/functions/postgisftw",
      "mapBounds": [[-120.5, 51.8], [-119.5, 52.8]],
      "theme": { "primary": "#008270", "secondary": "..." }
    }
    ```
  - Dynamic API endpoint construction
  - Theme customization (colors, logo, fonts)

- [ ] **API Client Library**
  - Fetch from pg_featureserv with error handling
  - Cache layer (in-memory, consider Redis for production)
  - Polling mechanism for live updates (5-min intervals)
  - Request deduplication

- [ ] **Headless CMS Integration**
  - Connect to chosen CMS (Sanity.io recommended for MVP)
  - Fetch content at build time (ISR for near-live updates)
  - Support for rich text, images, markdown blocks
  - Multi-language ready (English/French)

- [ ] **GitHub Actions CI/CD**
  - Lint & format checks (ESLint, Prettier)
  - Unit & integration tests
  - Build validation
  - Auto-deploy to Vercel on main branch push
  - Scheduled data freshness checks

### 3.2 Out of Scope (Phase 2+)

- [ ] User authentication / login system
- [ ] Advanced reporting (PDF export, custom dashboards)
- [ ] Real-time WebSocket updates (polling sufficient for MVP)
- [ ] Multi-language UI (English only; French in CMS ready)
- [ ] Advanced analytics
- [ ] Admin panel for managing watersheds (manual config initially)
- [ ] Offline-first capabilities

### 3.3 Constraints

- **Browser Support**: Modern browsers (Chrome, Firefox, Safari, Edge) + mobile
- **Data Freshness**: 5-min polling acceptable (not sub-minute)
- **Performance Budget**: 
  - Largest bundle: < 250KB (gzipped)
  - LCP (Largest Contentful Paint): < 2.5s
  - CLS (Cumulative Layout Shift): < 0.1
- **Accessibility**: WCAG 2.1 AA minimum
- **SEO**: Proper meta tags, structured data, sitemaps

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
  ```json
  {
    "watersheds": [
      {
        "id": "horsefly",
        "name": "Horsefly River",
        "code": "HORS",
        "apiConfig": {
          "barrierExtent": "/functions/postgisftw.wcrp_barrier_extent/items.json",
          "habitatConnectivity": "/functions/postgisftw.wcrp_habitat_connectivity_status/items.json"
        },
        "mapBounds": [[-120.5, 51.8], [-119.5, 52.8]],
        "centerCoordinates": [-120.0, 52.3],
        "zoom": 9,
        "theme": { "primary": "#008270" }
      }
    ]
  }
  ```
- React Context for global watershed state
- Next.js `useRouter` for URL parameter handling

---

### 4.2 Live Connectivity Dashboard

**User Story:**  
*As a stakeholder, I want to see at-a-glance metrics showing current habitat connectivity status, updated automatically without me refreshing.*

**Visual Design:**
```
┌─────────────────────────────────────────────────┐
│  🔄 Last updated: 2 minutes ago                 │
├─────────────────────────────────────────────────┤
│                                                   │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐      │
│  │ Connected│  │Disconn.  │  │Connected │      │
│  │ 245.3 km │  │ 67.8 km  │  │ 78.3%    │      │
│  └──────────┘  └──────────┘  └──────────┘      │
│                                                   │
│  ┌────────────────────────────────────────────┐ │
│  │ Potential Barriers to Address              │ │
│  │ ─────────────────────────────────────────  │ │
│  │ • Priority barriers: 42                    │ │
│  │ • Require further assessment: 15           │ │
│  │ • Non-actionable: 8                        │ │
│  └────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────┘
```

**Metrics Displayed:**
1. Connected spawning/rearing habitat (km)
2. Disconnected spawning/rearing habitat (km)
3. % connectivity
4. Count: Priority barriers
5. Count: Structures requiring assessment
6. Count: Non-actionable barriers

**Data Source:**
- `GET https://cabd-pro.cwf-fcf.org/bcfishpass/functions/postgisftw.wcrp_habitat_connectivity_status/items.json?watershed_group_code=HORS&habitat_type=`

**Update Strategy:**
- Fetch on page load
- Auto-refresh every 5 minutes (React Query `refetchInterval`)
- Show "Last updated" timestamp
- Loading state while fetching
- Error state with retry button

**Accessibility:**
- ARIA live region for metric updates
- Semantic HTML (main, article, section tags)
- Color contrast > 4.5:1 for all text
- Keyboard navigation for all interactive elements

---

### 4.3 Interactive Barrier Map

**User Story:**  
*As a biologist planning restoration work, I want to see all barriers in the watershed on a map, filtered by priority, so I can prioritize fieldwork and track progress.*

**Map Features:**
1. **Base Layers:**
   - Satellite imagery (default)
   - Vector street map
   - Terrain view
   - Togglable via layer control

2. **Marker Layers:**
   - Barrier locations (from API)
   - Habitat zones (background polygons)
   - Watershed boundary highlight

3. **Filtering:**
   - Barrier type (dropdown): All, dam, weir, ford, etc.
   - Priority (checkbox): High, Medium, Low, Unknown
   - Passability status (checkbox): Confirmed, Potential, Unknown
   - Real-time map refresh on filter change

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

**Technical Implementation:**
- Library: Mapbox GL JS (or Deck.gl for advanced analytics)
- Data source: `GET https://cabd-pro.cwf-fcf.org/bcfishpass/functions/postgisftw.wcrp_barrier_extent/items.json?watershed_group_code=HORS&barrier_type=`
- Styling: Mapbox GL style (JSON), customizable per watershed
- Performance: Cluster markers at zoom < 12, individual markers at zoom > 12

---

### 4.4 Habitat Accessibility Curve (HAC)

**User Story:**  
*As a project manager, I want to see which structures would unlock the most habitat if removed, so I can communicate ROI to funders.*

**Visualization:**
- Interactive line/bar chart showing:
  - X-axis: Structures (ranked by habitat upstream)
  - Y-axis: Cumulative km of habitat accessible
  - Color-coded by priority
  - Tooltip on hover: structure name, km gain, priority

**Data Processing:**
- Fetch barrier extent data from API
- Calculate cumulative habitat upstream of each barrier
- Sort by km (descending)
- Render as interactive chart (Recharts or Chart.js)

**Interactivity:**
- Click structure on chart → highlight on map
- Hover for details popup
- Export data as CSV

---

### 4.5 Static Content Pages (CMS Integration)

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
   - Case studies (embedded)

4. **Progress Reporting**
   - Summary narrative (updated annually)
   - Historical progress table (fetched from API if available)
   - Future goals

5. **References**
   - Bibliography (from CMS or BibTeX)
   - Report links
   - Downloadable PDFs

**CMS Strategy:**
- Use Sanity.io (recommended) or Contentful
- Content model:
  ```
  Page:
    - title (string)
    - slug (string, unique)
    - content (rich text + blocks)
    - metadata (SEO: title, description, image)
    - publishedAt (date)
    - watersheds (multi-select)
  ```
- Build-time fetch: `getStaticProps` with ISR (revalidate: 3600 seconds)
- Fallback for missing watershed: show default language version

---

### 4.6 Navigation & Layout

**Header:**
- Logo (customizable per watershed)
- Watershed selector (dropdown)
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

### US-001: View Horsefly WCRP Dashboard
**As a** public stakeholder  
**I want to** see current connectivity status and barrier information for the Horsefly River  
**So that** I understand progress toward restoration goals

**Acceptance Criteria:**
- [ ] Dashboard loads within 2 seconds
- [ ] Displays connected/disconnected habitat, barrier counts
- [ ] All metrics are current (within 5 minutes of latest API data)
- [ ] "Last updated" timestamp visible
- [ ] Page is mobile-responsive
- [ ] All text meets WCAG AA contrast requirements

---

### US-002: Explore Barriers on Interactive Map
**As a** biologist or restoration planner  
**I want to** filter barriers by type and priority and see them on a map  
**So that** I can identify restoration opportunities

**Acceptance Criteria:**
- [ ] Map displays all barriers by default
- [ ] Filter controls (type, priority, status) work without page reload
- [ ] Clicking a barrier shows name, type, upstream habitat, priority
- [ ] Markers cluster at low zoom, expand at high zoom
- [ ] Mobile: map is usable on small screens with bottom sheet popup
- [ ] Accessibility: all controls keyboard-navigable

---

### US-003: Add New Watershed (Admin)
**As a** CWF developer  
**I want to** add a new watershed (e.g., Kettle River) to the platform  
**So that** we can expand WCRP coverage

**Acceptance Criteria:**
- [ ] Add entry to `watershed-config.json`
- [ ] Update CMS with content for new watershed
- [ ] No code changes needed (config-driven)
- [ ] All pages render correctly for new watershed
- [ ] Map displays correct bounds and baseline data
- [ ] Deployment automatic via GitHub Actions

---

### US-004: Receive Notification of Data Updates
**As a** a stakeholder  
**I want to** see when the data has been refreshed  
**So that** I know how current the information is

**Acceptance Criteria:**
- [ ] "Last updated" timestamp visible
- [ ] Timestamp updates automatically every 5 minutes
- [ ] Loading indicator shown while fetching
- [ ] If API unavailable, error state shows with retry button
- [ ] Timestamp is readable and unambiguous (e.g., "2 minutes ago" or "Aug 8, 2:45 PM")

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

## 6. Success Metrics & KPIs

### Performance Metrics
| Metric | Target | Measurement |
|--------|--------|-------------|
| Page Load Time (LCP) | < 2.5s | Lighthouse, Real User Monitoring |
| First Contentful Paint | < 1.2s | Lighthouse |
| Cumulative Layout Shift | < 0.1 | Lighthouse |
| Bundle Size (JS) | < 250KB gzip | webpack-bundle-analyzer |
| API Response Time | < 500ms | Application monitoring |

### User Engagement
| Metric | Target | Measurement |
|--------|--------|-------------|
| Bounce Rate | < 30% | Google Analytics |
| Avg. Session Duration | > 3 min | Google Analytics |
| Map Interaction Rate | > 40% of users | Custom event tracking |
| Mobile Traffic | > 40% | Google Analytics |

### Reliability
| Metric | Target | Measurement |
|--------|--------|-------------|
| Uptime | 99.9% | Vercel monitoring |
| Data Freshness | 5 min max delay | Timestamp verification |
| API Error Rate | < 0.1% | Application monitoring |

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

---

## 7. Timeline & Milestones

### Phase 1: MVP Development (12 weeks)

| Week | Milestone | Deliverables |
|------|-----------|--------------|
| 1-2 | Project Setup & Architecture | Repo structure, CMS setup, dev environment |
| 3-4 | Watershed Config System | Config schema, dynamic API client, theme system |
| 5-6 | CMS Integration | Content models, ISR rendering, page templates |
| 7-8 | Dashboard & Metrics | Live metric cards, auto-refresh, styling |
| 9-10 | Interactive Map | Mapbox GL integration, filtering, responsive |
| 11-12 | Testing & Optimization | Unit tests, E2E tests, performance tuning, accessibility audit |
| 12 | Launch | Deploy to production, documentation, team training |

### Phase 2: Enhancement (Quarters 2-3)
- Advanced analytics & reporting
- User authentication (optional)
- Multi-language UI (French)
- Real-time WebSocket updates
- Admin dashboard for content management
- Automated data sync triggers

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
  "react-query": "^3.39.0",
  "axios": "^1.6.0",
  "mapbox-gl": "^2.15.0",
  "deck.gl": "^9.0.0",
  "recharts": "^2.10.0",
  "tailwindcss": "^3.3.0",
  "@heroicons/react": "^2.0.0",
  "@sanity/client": "^6.7.0",
  "next-sanity": "^5.1.0",
  "groq": "^3.0.0"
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
- **Hosting**: Vercel or Netlify
- **Database**: Managed by existing pg_featureserv
- **CMS Backend**: Sanity Cloud or Contentful (SaaS)
- **CI/CD**: GitHub Actions
- **Monitoring**: Vercel Analytics + Sentry for error tracking
- **DNS**: Existing CWF domain (e.g., wcrp.cwf-fcf.org)

---

## 9. Risk Analysis

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|-----------|
| API outages delay map rendering | Medium | High | Fallback static map, cached data, error UI |
| CMS learning curve for content team | Medium | Medium | Documentation + training session |
| Performance degradation with large datasets | Low | High | Database indexing, pagination, caching |
| Browser compatibility issues | Low | Medium | BrowserStack testing, polyfills |
| Tight timeline with small team | High | High | Clear scope, MVP prioritization, no scope creep |

---

## 10. Glossary & Definitions

| Term | Definition |
|------|-----------|
| **WCRP** | Watershed Connectivity Restoration Plan |
| **Barrier** | Structure (dam, weir, ford, etc.) that impedes fish passage |
| **Habitat Connectivity** | Degree to which spawning/rearing habitat is accessible to anadromous fish |
| **pg_featureserv** | PostGIS spatial data API serving watershed barrier and habitat data |
| **Headless CMS** | Content management system decoupled from presentation (API-first) |
| **ISR** | Incremental Static Regeneration (Next.js feature for near-live content updates) |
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

```json
{
  "watersheds": [
    {
      "id": "horsefly",
      "name": "Horsefly River",
      "code": "HORS",
      "description": "The Horsefly River is a tributary of the Quesnel River in central British Columbia.",
      "region": "Central BC",
      "apiConfig": {
        "baseUrl": "https://cabd-pro.cwf-fcf.org/bcfishpass/functions/postgisftw",
        "endpoints": {
          "barrierExtent": "wcrp_barrier_extent/items.json",
          "habitatConnectivity": "wcrp_habitat_connectivity_status/items.json"
        },
        "params": {
          "watershedGroupCode": "HORS"
        }
      },
      "mapConfig": {
        "center": [-120.0, 52.3],
        "zoom": 9,
        "bounds": [[-120.5, 51.8], [-119.5, 52.8]],
        "style": "mapbox://styles/mapbox/satellite-v9"
      },
      "theme": {
        "primary": "#008270",
        "secondary": "#2d6a6a",
        "accent": "#e67e22",
        "neutral": "#f6f6f6"
      },
      "content": {
        "cmsId": "horsefly",
        "logo": "images/horsefly-logo.png",
        "partnerLogo": "images/partners.png"
      },
      "status": "active",
      "launchDate": "2026-08-15"
    }
  ]
}
```

### C. Recommended Headless CMS Comparison

| Feature | Sanity | Contentful | Strapi |
|---------|--------|-----------|--------|
| **Hosting** | Cloud (managed) | Cloud (managed) | Self-hosted or Heroku |
| **Setup Time** | Fast | Medium | Slow |
| **Content Model Flexibility** | High | Medium | High |
| **Pricing** | Free tier + pay-as-you-go | Generous free tier | Open-source (free) |
| **GraphQL** | Yes (native) | Yes | Yes |
| **Recommended for this project** | ⭐ Yes | Yes | Not for MVP |

**Recommendation: Sanity.io for MVP**
- Fast setup
- Excellent React integration (`next-sanity`)
- GROQ query language is powerful and intuitive
- Free tier includes enough for a new project

---

## 12. Sign-Off

| Role | Name | Date | Signature |
|------|------|------|-----------|
| Product Owner | CWF Team | Aug 8, 2026 | TBD |
| Lead Developer | TBD | TBD | TBD |
| Project Manager | TBD | TBD | TBD |

---

**Document Control**
- Version: 1.0
- Status: Draft / Ready for Review / Approved
- Last Modified: August 8, 2026
- Next Review: September 1, 2026
