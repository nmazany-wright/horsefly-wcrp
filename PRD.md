# WCRP Interactive Web Maps & Reporting - Product Requirements Document

**Project:** Horsefly River WCRP - API-Driven Reporting Components  
**Status:** In Progress (Part A & B Complete, Part C Pending)  
**Last Updated:** 2026-08-08

---

## Table of Contents
1. [Overview](#overview)
2. [Part A: API & Data Availability](#part-a-api--data-availability)
3. [Part B: Reporting Components](#part-b-reporting-components)
4. [Part C: MVP Scope & Prioritization](#part-c-mvp-scope--prioritization-pending)

---

## Overview

This project aims to transform the Horsefly River WCRP from a static Quarto book into an interactive, API-driven web application. Currently, all reporting components (maps, graphs, tables) are static and manually generated. The goal is to auto-generate these components by pulling live data from the CABD/BCFishPass API.

### Key Goals
- Create interactive WCRP maps replacing static map images
- Auto-generate Habitat Accumulation Curves (HACs) and summary tables from API data
- Auto-generate connectivity status sentences and structure count sentences
- Implement configuration-driven reporting (via `plan_config.yaml`)
- Enable future interconnection between map, HAC, and table components

---

## Part A: API & Data Availability

### A.1: Connectivity API Endpoint

**Endpoint:** `https://cabd-pro.cwf-fcf.org/bcfishpass/functions/postgisftw.wcrp_habitat_connectivity_status_v2/items.json`

**Filter Syntax:** `?filter=wcrp='hors'`

### A.2: API Response Structure

The API returns 44 metrics per watershed, each as a separate JSON object with the following structure:

```json
{
  "habitat_connectivity_type": "string",
  "habitat_connectivity_value": "number (km or %)",
  "watershed_group_code": "string",
  "wcrp": "string"
}
```

### A.3: Available Metrics

Metrics are organized by:

#### **Habitat Type (3 options):**
- `_ch` = Chinook salmon
- `_co` = Coho salmon
- `_sk` = Sockeye salmon
- `_all` = All species combined

#### **Habitat Life Stage (3 options):**
- `*_spawning_*` = Spawning habitat only
- `*_rearing_*` = Rearing habitat only
- `*_spawningrearing_*` = Both spawning and rearing combined

#### **Metric Category (4 types):**
- `total_*` = Total habitat available (km)
- `accessible_*` = Connected/accessible habitat (km)
- `disconnected_*` = Disconnected habitat (km)
- `pct_accessible_*` = Percentage of habitat that is connected (0-1 scale, e.g., 0.09 = 9%)

#### **Full Metric List Example (for spawningrearing combined across all species):**
- `total_spawningrearing_all` = 282.96 km
- `accessible_spawningrearing_all` = 259.43 km
- `disconnected_spawningrearing_all` = 23.53 km
- `pct_accessible_spawningrearing_all` = 0.09 (91.7%)

**Note:** The same structure exists for all 11 metric combinations (3 life stages × 3 species categories + 2 species-specific life stage combos).

### A.4: Barrier Data API

The API also provides barrier-level data including:
- Barrier ID, name, location, type
- Structure status (priority barrier, rehabilitated barrier, non-actionable, data-deficient, unassessed, excluded)
- Ranking/priority order
- Upstream habitat (accessible and total)
- Assessment stage and next steps

---

## Part B: Reporting Components

### Component 1: WCRP Interactive Maps

**Format:** Interactive web map (Leaflet or Mapbox)  
**Data Source:** Barrier locations and habitat connectivity from API  
**Features:**
- **Watershed Boundary:** Shows plan extent
- **Streams:** Symbolized by connectivity status:
  - 🔵 **Blue** = Connected habitat (accessible to ocean)
  - 🔴 **Red** = Disconnected habitat
- **Accessibility Model:** Background layer showing:
  - **Dark lines:** Naturally accessible waterbodies
  - **Light lines:** Naturally inaccessible waterbodies
- **Ranked Structures (All Barriers as Symbols):**
  - Show **all barriers** as colored symbols
  - Color by status:
    - 🟢 **Green** = Rehabilitated barrier
    - 🔴 **Red** = Non-actionable barrier
    - 🟡 **Yellow** = Priority barrier
    - 🟣 **Purple** = Data-deficient barrier
    - ⚪ **Gray/White** = Unassessed structure
  - **Label only top 20-30 barriers** (based on ranking from HAC)

**Interactivity (MVP):**
- Zoom, pan
- Click on barriers for basic details
- Future: filter by status, upstream habitat thresholds, etc.

---

### Component 2: Habitat Accumulation Curves (HACs)

**Format:** Auto-generated static graph (PNG or SVG)  
**Data Source:** Barrier ranking data and cumulative habitat calculations  
**Description:**
- X-axis: Structure count (ordered by model rank, 1 to N)
- Y-axis: Cumulative habitat upstream (km)
- Lines/curves show habitat gain potential
- **Label top 20-30 barriers** (same as WCRP map)
- Each barrier shows:
  - Barrier name
  - Rank order
  - Upstream habitat (total and gain)

**Generation:**
- Auto-generated from API data
- Static image (no interactivity needed)
- Regenerates on data refresh

---

### Component 3: Habitat Accumulation Summary Tables

**Format:** Auto-generated tabular data  
**Data Source:** Labelled barriers (top 20-30) with attributes  
**Table Columns:**
- Barrier ID
- Site Name
- Structure Status (Priority barrier, Rehabilitated barrier, Non-actionable, etc.)
- Structure Rank (1, 2, 3, ...)
- Average Habitat Upstream of Structure (km) — potential habitat gain
- Actual Habitat Upstream of Structure (km) — total habitat

**Description:** Shows only the labelled barriers from Component 1 & 2 with their key attributes and habitat metrics.

---

### Component 4: Current Connectivity Status (Sentence)

**Format:** Auto-generated text sentence  
**Data Source:** Connectivity metrics from API (via `connectivity_status_types` config)  
**Example Output:**

> "In the Horsefly River watershed, 259.43 km of Pacific salmon spawning and rearing habitat are currently connected to the ocean and 23.53 km are disconnected from it. This means that 91.7% of the 282.96 km of total habitat is connected."

**Metrics Used:**
- `accessible_spawningrearing_all` (259.43 km)
- `disconnected_spawningrearing_all` (23.53 km)
- `total_spawningrearing_all` (282.96 km)
- `pct_accessible_spawningrearing_all` (0.09 = 91.7%)

**Configuration Control:**
- The specific metrics to report are controlled by `connectivity_status_types` in `plan_config.yaml`
- Example: `connectivity_status_types: [spawning_all, rearing_all, spawningrearing_all]`
- If multiple types are specified, generate multiple sentences (one per type)

---

### Component 5: Structure Counts (Sentence)

**Format:** Auto-generated text sentence  
**Data Source:** Barrier count data from API (by status category, excluding excluded structures)  
**Example Output:**

> "In the Horsefly River watershed, 33 structures potentially disconnect Pacific salmon spawning or rearing habitat. Of these, 16 are identified as barriers in need of rehabilitation (priority barriers), 7 are identified as barriers that do not warrant rehabilitation (non-actionable), and 11 require further field assessment."

**Structure Status Categories:**
- Priority barriers (rehabilitation recommended)
- Non-actionable barriers (barriers that don't warrant action)
- Data-deficient barriers (require further assessment)
- Rehabilitated barriers (already restored)
- Excluded structures (not counted in sentence)

**Note:** Excluded structures are returned by the API but should NOT be included in the structure count sentence.

---

### Component 6: Structure List Status Tables

**Format:** Auto-generated tables (one per status category)  
**Data Source:** All barriers grouped by status  
**Table Columns:**
- Barrier ID
- Site Name
- Watershed Name (e.g., HORS)
- Structure Type (Stream crossing - CBS, Other, Dam, Weir, etc.)
- Assessment Step Completed (Habitat confirmation, Barrier assessment, etc.)
- Next Steps (Non-actionable, Further assessment, etc.)
- Notes (Narrative explanation)
- Supporting Links (URLs to external resources)

**Table Organization:**
- Separate tables for each status category:
  - Priority barriers
  - Non-actionable barriers
  - Data-deficient barriers
  - Rehabilitated barriers
  - (Excluded structures not included or shown separately)

---

## Part B.1: Configuration-Driven Reporting

### Plan Config File (`plan_config.yaml`)

All WCRPs use a shared configuration file to control reporting parameters. Example structure:

```yaml
wcrps:
  - plan_name: Horsefly
    plan_code: hors
    plan_schema: hors
    target_species: [CH, CO, SK]
    connectivity_status_types: [spawningrearing_all]
    filter_clause: >-
      watershed_group_code = 'HORS'
```

**Configuration Fields:**
- `plan_name`: Display name for the WCRP
- `plan_code`: Short code (used in API filters, URLs, etc.)
- `plan_schema`: Database schema name for barrier data
- `target_species`: Species to include in backend processing (CH = Chinook, CO = Coho, SK = Sockeye)
- `connectivity_status_types`: Array of connectivity metrics to report in Component 4 (e.g., `spawning_all`, `rearing_all`, `spawningrearing_all`)
- `filter_clause`: SQL WHERE clause to filter API data for this WCRP

**Usage:**
- This config enables the same codebase to support multiple WCRPs
- Different WCRPs can have different reporting requirements by modifying config entries
- For reporting, the key field is `connectivity_status_types` which controls which metrics appear in Component 4

---

## Part B.2: Component Relationships

**Components 1, 2, and 3 display the same underlying data in different formats:**
- **Component 1 (Map):** Spatial visualization of barriers and habitat
- **Component 2 (HAC):** Ranked visualization of habitat gain potential
- **Component 3 (Summary Table):** Tabular details of labelled barriers

**Future Enhancement:** These components can be interactively interconnected (e.g., clicking on a barrier in the map highlights it on the HAC and in the table). For MVP, they remain standalone.

---

## Part C: MVP Scope & Prioritization

**Status:** PENDING — To be completed in next session

**Questions to Address:**
1. Which of the 6 reporting components are essential for MVP launch?
2. What is the priority order for implementation?
3. Are there dependencies between components?
4. What is the phased rollout timeline?

---

## Appendix: API Response Example

**Endpoint:** `https://cabd-pro.cwf-fcf.org/bcfishpass/functions/postgisftw.wcrp_habitat_connectivity_status_v2/items.json?filter=wcrp='hors'`

**Sample Response (4 metrics shown):**

```json
[
  {
    "habitat_connectivity_type": "total_spawningrearing_all",
    "habitat_connectivity_value": 282.96,
    "watershed_group_code": "HORS",
    "wcrp": "hors"
  },
  {
    "habitat_connectivity_type": "accessible_spawningrearing_all",
    "habitat_connectivity_value": 259.43,
    "watershed_group_code": "HORS",
    "wcrp": "hors"
  },
  {
    "habitat_connectivity_type": "disconnected_spawningrearing_all",
    "habitat_connectivity_value": 23.53,
    "watershed_group_code": "HORS",
    "wcrp": "hors"
  },
  {
    "habitat_connectivity_type": "pct_accessible_spawningrearing_all",
    "habitat_connectivity_value": 0.09,
    "watershed_group_code": "HORS",
    "wcrp": "hors"
  }
]
```
