---
deck_id: aesc_project
kind: deck
category: brand
summary: AESC battery storage and engineering project management review template for weekly PMO updates, master Gantt timelines, KPI dashboards, work package tracking, and production/logistics schedules.
keywords: [aesc, project-management, pmo, weekly-update, gantt, timeline, bess, work-package]
primary_color: "#3B3B44"
canvas_format: ppt169
canvas_width: 1280
canvas_height: 720
canvas_viewbox: "0 0 1280 720"
source_canvas_width: 1280
source_canvas_height: 720
source_viewbox: "0 0 1280 720"
replication_mode: fidelity
native_structure_mode: structured
page_count: 10
placeholders:
  01_cover: ["{{TITLE}}", "{{SUBTITLE}}", "{{DATE}}", "{{AUTHOR}}"]
  02_toc: ["{{PAGE_TITLE}}", "{{TOC_ITEM_1_TITLE}}", "{{TOC_ITEM_1_DESC}}", "{{TOC_ITEM_2_TITLE}}", "{{TOC_ITEM_2_DESC}}", "{{TOC_ITEM_3_TITLE}}", "{{TOC_ITEM_3_DESC}}", "{{TOC_ITEM_4_TITLE}}", "{{TOC_ITEM_4_DESC}}", "{{TOC_ITEM_5_TITLE}}", "{{TOC_ITEM_5_DESC}}", "{{PAGE_NUM}}"]
  03_chapter: ["{{CHAPTER_NUM}}", "{{CHAPTER_TITLE}}", "{{CHAPTER_DESC}}", "{{PAGE_NUM}}"]
  04_content: ["{{PAGE_TITLE}}", "{{CONTENT_AREA}}", "{{PAGE_NUM}}"]
  04a_content_overview_kpis: ["{{PAGE_TITLE}}", "{{KPI_1_VAL}}", "{{KPI_1_LABEL}}", "{{KPI_2_VAL}}", "{{KPI_2_LABEL}}", "{{KPI_3_VAL}}", "{{KPI_3_LABEL}}", "{{KPI_4_VAL}}", "{{KPI_4_LABEL}}", "{{KPI_5_VAL}}", "{{KPI_5_LABEL}}", "{{FACT_1_KEY}}", "{{FACT_1_VAL}}", "{{FACT_2_KEY}}", "{{FACT_2_VAL}}", "{{FACT_3_KEY}}", "{{FACT_3_VAL}}", "{{FACT_4_KEY}}", "{{FACT_4_VAL}}", "{{MILESTONE_SUMMARY}}", "{{PAGE_NUM}}"]
  04b_content_org_chart: ["{{PAGE_TITLE}}", "{{TIER_1_TITLE}}", "{{TIER_2_TITLE}}", "{{TIER_3_TITLE}}", "{{ROLE_1}}", "{{NAME_1}}", "{{ROLE_2}}", "{{NAME_2}}", "{{ROLE_3}}", "{{NAME_3}}", "{{ROLE_4}}", "{{NAME_4}}", "{{PAGE_NUM}}"]
  04c_content_master_timeline: ["{{PAGE_TITLE}}", "{{TIMELINE_TITLE}}", "{{PHASE_1_LABEL}}", "{{PHASE_2_LABEL}}", "{{PHASE_3_LABEL}}", "{{PHASE_4_LABEL}}", "{{MILESTONE_1}}", "{{MILESTONE_2}}", "{{MILESTONE_3}}", "{{PAGE_NUM}}"]
  04d_content_wp_status_dashboard: ["{{PAGE_TITLE}}", "{{WP_NAME}}", "{{WP_OWNER}}", "{{WEEK_NUM}}", "{{VARIANCE_DAYS}}", "{{SCHEDULE_STATUS}}", "{{ACTIVITY_1}}", "{{OWNER_1}}", "{{DUE_1}}", "{{STATUS_1}}", "{{ACTIVITY_2}}", "{{OWNER_2}}", "{{DUE_2}}", "{{STATUS_2}}", "{{ACTIVITY_3}}", "{{OWNER_3}}", "{{DUE_3}}", "{{STATUS_3}}", "{{MILESTONE_1}}", "{{MS_BASELINE_1}}", "{{MS_FORECAST_1}}", "{{MS_VAR_1}}", "{{RISK_1_TYPE}}", "{{RISK_1_DESC}}", "{{RISK_1_MITIGATION}}", "{{PAGE_NUM}}"]
  04e_content_production_plan: ["{{PAGE_TITLE}}", "{{PLAN_SUMMARY}}", "{{BATCH_1_NAME}}", "{{BATCH_1_QTY}}", "{{BATCH_1_DATE}}", "{{BATCH_1_STATUS}}", "{{BATCH_2_NAME}}", "{{BATCH_2_QTY}}", "{{BATCH_2_DATE}}", "{{BATCH_2_STATUS}}", "{{PAGE_NUM}}"]
  05_ending: ["{{THANK_YOU}}", "{{BRAND_LABEL}}", "{{CONTACT_INFO}}", "{{DATE}}"]
---

# AESC Project Management Design Specification

## I. Template Overview

| Property | Description |
| --- | --- |
| Template ID | `aesc_project` |
| Display name | AESC Project Management Template |
| Recurring family | BESS energy storage project management, weekly PMO reviews, master timeline tracking, work package updates, factory production, and logistics delivery |
| Audience and purpose | Project directors, work package owners, EPC customers, and executive steering committees assessing schedule adherence, risks, and next steps |
| Visual voice | Clean, tightly structured, data-dense, engineering-focused, and bilingual-capable (English default `"ΛESC"`, Chinese `"远景动力"`) |
| Theme and Master | Single `#FFFFFF` Master (`aesc_project_master` / `AESC Project Management`) paired with dark `#3B3B44` chrome, green-tinted photographic cover, and dark photographic ending |
| Canvas | 1280 × 720 (`ppt169`); interior content band y = 80–656 px |

## II. Color Scheme

| Role | Color | Application |
| --- | --- | --- |
| Dark Chrome | `#3B3B44` / `#3C3A45` | Top accent bar, title divider rule, table/section banners, compliance footer bar |
| Project Blue | `#4472C4` / `#41719C` / `#5B9BD5` | Milestone markers, category headers, active section indicators, Gantt phase bars |
| Status Green | `#00B050` / `#17795E` | `ON TRACK` indicator, forecast/actual bars, positive variances |
| Status Amber | `#FFC000` | `AT RISK` indicator and cautionary status items |
| Alert / Delay Orange-Red | `#ED7D31` | Contract milestone diamonds and risk/opportunity callout highlights |
| Table Header Fill | `#E6E8EC` / `#44546A` | Sub-headers in activity, facts, and milestone tables |
| Neutral Surface | `#F1F5F9` / `#F3F4F6` / `#F8FAFC` | KPI tiles, org-matrix cards, alternating rows, content frames |
| Dark Ink | `#000000` / `#1E293B` / `#22222A` | Primary titles, table values, metadata text |
| Muted Ink | `#334155` / `#475569` / `#64748B` / `#5A5D68` | Secondary labels, descriptions, subtitles |

## III. Typography

Root font stack across all structured prototypes: `Calibri, "Microsoft YaHei", sans-serif` (one Latin face plus one East Asian face for canonical DrawingML export).

| Role | Size | Treatment |
| --- | --- | --- |
| Cover & closing headline | 44 px | Bold white over tinted full-bleed background photograph |
| Chapter title / prefix | 44 / 28 px | Bold white title beneath blue `"CHAPTER"` prefix and number |
| Interior page title | 28 px | Bold `#000000` at x = 33, y = 65 |
| KPI big values | 30 px | Bold `#17795E` inside top KPI row |
| Section banners & table headers | 12–14 px | Bold uppercase column/banner headings |
| Table body & status lines | 12–13 px | Compact single-row metadata, milestones, and batch records |
| Compliance footer & page number | 11 / 14 px | Italic `#F2F2F2` three-line security notice and white page number |

## IV. Signature Design Elements

- **Top security chrome**: `6 px` solid top bar (`#3B3B44`) and top-right `"AESC CONFIDENTIAL"` label at `x = 1162, y = 24`.
- **Interior title divider**: `1 px` full-width horizontal rule at `y = 80` (`x = 20–1262`).
- **Compliance footer bar**: `64 px` dark bottom bar (`#3B3B44`, `y = 656–720`) carrying the white AESC logo (`../images/logo_aesc_white.png`), three-line italic security notice, and dynamic `{{PAGE_NUM}}` slot (`slide-number`).
- **Cover & closing tint overlays**: full-bleed `cover_bg.jpeg`, `chapter_bg.jpeg`, and `ending_bg.jpeg` images with translucent `#385723` / `#3B3B44` scrims placed on `layout`.
- **PMO operational widgets**:
  - Five KPI big-number tiles plus `PROJECT FACTS` table and `SITE & LOGISTICS ROUTE` proxy frame (`04a`).
  - Three-tier stakeholder/support org chart with `object` proxy matrices for Tier 2/Tier 3 sample structures (`04b`).
  - Master Gantt timeline with `2026 (Q3 - Q4)` / `2027 (Q1 - Q4)` scale and contract milestone markers (`04c`).
  - Work package status card (`BEHIND` / `ON TRACK` / `AHEAD`), dual-track baseline-vs-forecast comparison bar, activities table, upcoming milestones table, and risk/mitigation banner (`04d`).
  - Manufacturing batch & ETD tracking matrix (`04e`).
- **Brand wording rule**: English decks use `"ΛESC"`; Chinese decks use `"远景动力"`.

## V. Page Roster

All 10 structured prototypes share Master `aesc_project_master` (`AESC Project Management`):

| File | Layout Key | Picker Name | Role & Principal Slots |
| --- | --- | --- | --- |
| `01_cover.svg` | `aesc_project_cover` | AESC Project · Cover | Photographic cover with logo, divider, `title`, `subtitle`, `date`, `author` |
| `02_toc.svg` | `aesc_project_toc` | AESC Project · Agenda | Five numbered TOC cards (`01`–`05`) with title/description slots, compliance footer, `slide-number` |
| `03_chapter.svg` | `aesc_project_chapter` | AESC Project · Chapter | Photographic chapter divider with `CHAPTER` prefix, number, title, description, footer, `slide-number` |
| `04_content.svg` | `aesc_project_content` | AESC Project · General Content | Open workspace frame (`object`) between standard header and compliance footer |
| `04a_content_overview_kpis.svg` | `aesc_project_overview_kpis` | AESC Project · Overview and KPIs | 5 KPI tiles, 4-row Project Facts table, delivery schedule summary, logistics route `object` proxy |
| `04b_content_org_chart.svg` | `aesc_project_org_chart` | AESC Project · Organization Chart | 4 Tier-1 role/name cards plus Tier-2 and Tier-3 team matrix `object` proxies |
| `04c_content_master_timeline.svg` | `aesc_project_master_timeline` | AESC Project · Master Timeline | Multi-phase timeline title, 4 phase labels, Gantt bar `object` proxy, 3 milestone slots |
| `04d_content_wp_status_dashboard.svg` | `aesc_project_wp_status_dashboard` | AESC Project · WP Status Dashboard | WP status card, dual-track timeline `object` proxy, 3 activity rows, milestone row, risk/mitigation slots |
| `04e_content_production_plan.svg` | `aesc_project_production_plan` | AESC Project · Production Plan | Batch schedule header summary plus 2 manufacturing/shipment batch rows |
| `05_ending.svg` | `aesc_project_ending` | AESC Project · Closing | Dark photographic ending with headline, accent rule, `brand`, `contact`, `date` |

## VI. Assets

| Path | Provenance & Usage |
| --- | --- |
| `../images/cover_bg.jpeg` | Byte-identical copy from backup `aesc_project/assets/cover_bg.jpeg` (287,963 bytes); cover background |
| `../images/chapter_bg.jpeg` | Byte-identical copy from backup `aesc_project/assets/chapter_bg.jpeg` (199,154 bytes); chapter background |
| `../images/ending_bg.jpeg` | Byte-identical copy from backup `aesc_project/assets/ending_bg.jpeg` (197,954 bytes); closing background |
| `../images/logo_aesc_white.png` | Byte-identical copy from backup `aesc_project/assets/logo_aesc_white.png` (1,145 bytes); cover emblem and interior compliance footer logo |

Unused legacy file `assets/image3.png` (identical byte digest to `logo_aesc_white.png`, with zero references in the source SVGs or spec) is omitted from `images/`.

## VII. Placeholder Overrides

All slot tokens follow the frontmatter `placeholders` map:

- Compound metadata lines from the legacy SVGs (`{{DATE}} | {{AUTHOR}}`, `WP: {{WP_NAME}}`, `Status: {{SCHEDULE_STATUS}}`, `Variance vs. baseline: {{VARIANCE_DAYS}}`, `WP Owner: {{WP_OWNER}} | Week: {{WEEK_NUM}}`, `[{{RISK_1_TYPE}}] {{RISK_1_DESC}}`, `Mitigation / Next Step: {{RISK_1_MITIGATION}}`, `CHAPTER {{CHAPTER_NUM}}`, and `{{CONTACT_INFO}} | {{DATE}}`) are decomposed into fixed `layout` prefix labels paired with single-token text carrier slots.
- Composite illustrative regions (`logistics-map-slot` in 04a, `tier-2-matrix-slot` / `tier-3-wp-slot` in 04b, `timeline-bars-slot` in 04c, and `progress-timeline-slot` in 04d) use `object` (`data-pptx-binding="proxy"`) slots so PowerPoint-native slides preserve editable sample vector visuals ready for replacement.
