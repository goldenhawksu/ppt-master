---
deck_id: aesc_share
kind: deck
category: scenario
summary: AESC CTS 项目进展、系统架构分享与工程培训综合模板（严格遵循 CTS 黑白灰金规范与字号阶梯，内置甘特图进度规则、AI 工业设备图形及「剥洋葱」三级交互放大链路）。
keywords: [AESC, CTS, 分享, 项目进度, 甘特图, 系统架构, 培训课件, 黑白灰金]
primary_color: "#B78E52"
canvas_format: ppt169
canvas_width: 1280
canvas_height: 720
canvas_viewbox: "0 0 1280 720"
source_canvas_width: 1280
source_canvas_height: 720
source_viewbox: "0 0 1280 720"
replication_mode: standard
native_structure_mode: structured
page_count: 14
placeholders:
  01_cover: ["{{TITLE}}", "{{SUBTITLE}}", "{{VERSION}}", "{{AUTHOR}}", "{{DATE}}"]
  02_toc: ["{{TOC_TITLE}}", "{{TOC_ITEM_1_TITLE}}", "{{TOC_ITEM_1_DESC}}", "{{TOC_ITEM_2_TITLE}}", "{{TOC_ITEM_2_DESC}}", "{{TOC_ITEM_3_TITLE}}", "{{TOC_ITEM_3_DESC}}", "{{TOC_ITEM_4_TITLE}}", "{{TOC_ITEM_4_DESC}}", "{{PAGE_NUM}}"]
  03_chapter: ["{{SECTION_NAME}}", "{{CHAPTER_NUM}}", "{{CHAPTER_TITLE}}", "{{CHAPTER_DESC}}", "{{LEARNING_GOAL}}", "{{VISUAL_CAPTION}}", "{{PAGE_NUM}}"]
  04_content: ["{{SECTION_NAME}}", "{{PAGE_TITLE}}", "{{KEY_MESSAGE}}", "{{CONTENT_AREA}}", "{{SOURCE}}", "{{PAGE_NUM}}"]
  04a_two_col_compare: ["{{SECTION_NAME}}", "{{PAGE_TITLE}}", "{{KEY_MESSAGE}}", "{{LEFT_TITLE}}", "{{RIGHT_TITLE}}", "{{LEFT_CONTENT}}", "{{RIGHT_CONTENT}}", "{{TAKEAWAY}}", "{{SOURCE}}", "{{PAGE_NUM}}"]
  04b_visual_text_focus: ["{{SECTION_NAME}}", "{{PAGE_TITLE}}", "{{KEY_MESSAGE}}", "{{SUBSYSTEM_TITLE}}", "{{TECH_POINTS}}", "{{INTERFACE_BOUNDARY}}", "{{TAKEAWAY}}", "{{SOURCE}}", "{{PAGE_NUM}}"]
  04c_system_architecture: ["{{SECTION_NAME}}", "{{PAGE_TITLE}}", "{{KEY_MESSAGE}}", "{{CONTENT_AREA}}", "{{TAKEAWAY}}", "{{SOURCE}}", "{{PAGE_NUM}}"]
  04d_equipment_params: ["{{SECTION_NAME}}", "{{PAGE_TITLE}}", "{{KEY_MESSAGE}}", "{{LABEL_1}}", "{{SCOPE_1}}", "{{VALUE_1}}", "{{UNIT_1}}", "{{LABEL_2}}", "{{SCOPE_2}}", "{{VALUE_2}}", "{{UNIT_2}}", "{{LABEL_3}}", "{{SCOPE_3}}", "{{VALUE_3}}", "{{UNIT_3}}", "{{PIC_CAPTION}}", "{{TAKEAWAY}}", "{{SOURCE}}", "{{PAGE_NUM}}"]
  04e_master_gantt: ["{{SECTION_NAME}}", "{{PAGE_TITLE}}", "{{KEY_MESSAGE}}", "{{TIMELINE_TITLE}}", "{{PHASE_1_LABEL}}", "{{PHASE_2_LABEL}}", "{{PHASE_3_LABEL}}", "{{PHASE_4_LABEL}}", "{{MILESTONE_1}}", "{{MILESTONE_2}}", "{{MILESTONE_3}}", "{{SOURCE}}", "{{PAGE_NUM}}"]
  04f_wp_status_gantt: ["{{SECTION_NAME}}", "{{PAGE_TITLE}}", "{{KEY_MESSAGE}}", "{{WP_NAME}}", "{{SCHEDULE_STATUS}}", "{{VARIANCE_DAYS}}", "{{WP_OWNER}}", "{{WEEK_NUM}}", "{{ACTIVITY_1}}", "{{OWNER_1}}", "{{DUE_1}}", "{{STATUS_1}}", "{{ACTIVITY_2}}", "{{OWNER_2}}", "{{DUE_2}}", "{{STATUS_2}}", "{{ACTIVITY_3}}", "{{OWNER_3}}", "{{DUE_3}}", "{{STATUS_3}}", "{{NEXT_FOCUS}}", "{{MILESTONE_1}}", "{{MS_BASELINE_1}}", "{{MS_FORECAST_1}}", "{{MS_VAR_1}}", "{{RISK_1_TYPE}}", "{{RISK_1_DESC}}", "{{RISK_1_MITIGATION}}", "{{SOURCE}}", "{{PAGE_NUM}}"]
  04g_table_org_batch: ["{{SECTION_NAME}}", "{{PAGE_TITLE}}", "{{KEY_MESSAGE}}", "{{TABLE_INTRO}}", "{{TABLE_NOTE}}", "{{SOURCE}}", "{{PAGE_NUM}}"]
  04h_layer_summary: ["{{SECTION_NAME}}", "{{PAGE_TITLE}}", "{{KEY_MESSAGE}}", "{{CONTENT_AREA}}", "{{CHECK}}", "{{ACTION}}", "{{DELIVERABLE}}", "{{REVIEW_QUESTION}}", "{{TAKEAWAY}}", "{{SOURCE}}", "{{PAGE_NUM}}"]
  04i_image_detail_zoom: ["{{IMAGE_CAPTION}}", "{{PAGE_NUM}}"]
  05_ending: ["{{THANK_YOU}}", "{{CLOSING_NOTE}}", "{{CONTACT_INFO}}", "{{DATE}}"]
---

# AESC CTS Share — Design Specification

> Consolidated v7.3.0 structured Deck combining the CTS department **Black-White-Gray-Gold (黑白灰金)** courseware standard, AESC project schedule/PMO tracking (Gantt charts & work package dashboards), and industrial-tech architecture/training courseware with AI-generated equipment graphics and interactive "peel-the-onion" drill-down navigation.

## I. Template Overview

| Application context | Definition |
| --- | --- |
| Recurring presentation family | Project progress sharing, PMO schedule updates, technical/product/system architecture sharing, and engineering/management training courseware |
| Intended audiences and outcomes | Project teams, middle managers, engineers, field service personnel, and cross-functional stakeholders aligning on schedules, architecture, or operational competencies |
| Delivery and reading assumptions | Live walkthroughs and interactive self-study; supports clickable bottom section navigation (`#slide-N`) and click-to-zoom detail inspection (`IMAGE DETAIL` + `← Back`) |
| Representative narrative/page roles | Minimalist industrial cover, interactive 4-pillar agenda, chapter & learning goal, flexible canvas, two-column comparison, equipment focus (Layer 1), global architecture topology (Layer 0), equipment parameter cards, master Gantt, dual-track WP status Gantt, structured matrix table, layer summary & check, interactive image zoom (Layer 2), and closing slide |

- **Visual voice**: crisp, architectural, black-white-gray with restrained muted gold (`#B78E52`), zero heavy gradients or shadows, and zero large dark-blue backgrounds.
- **Structure**: single light Master `aesc_share_master` (`#FFFFFF`) with 14 structured Layouts. Downstream planning adapts, selects, repeats, or reorders prototypes per chosen scenario (§VIII) while enforcing exact Gantt and peel-the-onion rules.

## II. Color Scheme

Aligned strictly with the CTS department PPT standardization guide (`黑白灰金`):

| Role | Color | Application |
| --- | --- | --- |
| Background (White) | `#FFFFFF` | Shared Master background across cover, interior, detail zoom, and closing |
| Primary Ink (Black) | `#1A1818` | Titles, active navigation capsules, bold headings, primary structure bars |
| Secondary Ink (Charcoal) | `#3A3838` | Key messages, left edge top tab, subtitles, secondary Gantt tracks |
| Accent Gold | `#B78E52` | Restrained emphasis: eyebrow dash, edge notch, active borders, Layer highlights, energy lines, chapter numerals |
| Muted Ink | `#6E6C69` | Eyebrow section labels, inactive navigation text, captions, scope notes |
| Chrome Gray | `#9B9B9B` | Source footnotes, minor metadata, architectural connector lines |
| Soft Surfaces | `#F2F0EE` / `#F5F3EE` / `#F7F6F3` / `#F5F5F4` | BCG 4-layer tonal hierarchy in CTS palette: warm gold-tint synthesis strips (`#F5F3EE`), stone framing surfaces (`#F7F6F3`), and left architectural strip (`#F2F0EE`) |
| Hairline Rules | `#D2D0CD` / `#E5E5E3` | Header/footer separators, card outlines, table gridlines |
| PMO Status Green *(restricted)* | `#00B050` | **Only** for explicit `ON TRACK` / positive variance status marks on `04e`, `04f`, `04g` |
| PMO Caution Amber *(restricted)* | `#D97706` | **Only** for explicit `AT RISK` / monitor status marks on `04f`, `04g` |
| PMO Risk Red *(restricted)* | `#DC2626` | **Only** for explicit `BEHIND` / blocker / risk labels on `04f` |

**CTS visual exclusions (binding)**: avoid large dark-blue backgrounds, decorative full-bleed color washes, complex gradients, glassmorphism, or heavy drop shadows. Reserve green/amber/red strictly for semantic PMO status/risk indicators — never decorative accents.

## III. Typography

Root bilingual stack across all prototypes: `Arial, "Microsoft YaHei", sans-serif` (one Latin face + one East Asian face for canonical DrawingML export and cross-machine portability).

- **Company brand typeface override**: when target Windows presentation machines are explicitly confirmed to have **`AESC Display`** pre-installed, Strategist switches Latin and numeral typography to `AESC Display, "Microsoft YaHei", sans-serif` in `spec_lock.md`.
- **Type discipline**: maintain `1.5×` body line spacing and `1.0–1.15×` table leading; justify body paragraphs or left-align titles cleanly; **tighten copy or restructure layout rather than shrinking font sizes below legible bounds**.

| Role | CTS Guide Target | SVG Canvas Scale (`1280×720`, 1pt ≈ 1.333px) |
| --- | --- | --- |
| Cover headline / subtitle | 33–36 / 16 pt | 44 / 22 px |
| Chapter numeral / title | 63 / 32 pt | 84 / 42 px |
| Page title (`{{PAGE_TITLE}}`) | 24 pt | 32 px |
| Key message / card heading | 14–18 pt | 18–24 px |
| Body copy & technical points | 14 pt | 18 px |
| Captions, eyebrow & table rows | 11–12 pt | 14–16 px |
| Bottom navigation & source | 9–10 pt | 12–13 px |

## IV. Signature Design Elements

- **BCG 4-layer tonal depth in CTS 黑白灰金**: zero bare floating text and zero dark blue — (1) Deep Charcoal Ink `#1A1818` anchor headers/banners paired with crisp `#B78E52` gold accent rules, (2) Warm Gold-Tint `#F5F3EE` synthesis strips and micro-headers, (3) Elevated `#FFFFFF` framed cards (`1–1.2px #D2D0CD` stroke) atop subtle `#F7F6F3` stages, and (4) solid `#1A1818` or gold-accented bottom synthesis bar anchoring the key takeaway above `{{SOURCE}}`.
- **CTS architectural frame**: `14 px` left vertical strip (`#F2F0EE`) capped with `#1A1818` (`h = 68`) and a `#B78E52` gold notch (`y = 68, h = 6`), top `#1A1818` hairline on cover/closing, paired with top-right `logo_aesc_cts.png` (`x = 1040, y = 18, 184 × 27`) on slides 1–13 and bottom-center on `05_ending`.
- **Interactive bottom chapter bar (`#slide-N` jumps)**: Slide-local `<g id="bottom-nav">` at `y = 664..694` carrying 4 rounded navigation capsules (`01 概览与目标` → `#slide-2`, `02 架构与设备` → `#slide-7`, `03 进度与甘特` → `#slide-9`, `04 总结与详情` → `#slide-12`) plus `{{PAGE_NUM}}` at bottom right (`x = 1224, y = 684`). Downstream decks retarget `#slide-N` anchors strictly to actual 1-based slide indices of the generated deck.
- **Interactive `IMAGE DETAIL` zoom (`04i`)**: dedicated full-canvas (`1112 × 540`) detail page with `{{IMAGE_CAPTION}}` and a clickable `← Back` capsule (`<a href="#slide-N">`) returning directly to the parent overview/equipment slide (`04c` / `04b`).
- **Pre-delivery CTS QA discipline**: verify zero confidential customer data leaks in shared materials, confirm real schedule dates and parameter scopes, and check hyperlink targets match final slide numbers before export.
- **Visual craft & anti-degeneration contract (binding)**:
  1. Never collapse `04_content` into bare unframed color blocks or floating unframed text; maintain the CTS 4-layer `"黑白灰金"` depth (`#1A1818` anchor headers, `#F5F3EE` warm gold-tint synthesis strips, and `#FFFFFF` bordered cards over `#F7F6F3`).
  2. Style native `semantic-table.v2` matrices with `#1A1818` bold white headers and crisp hairline borders rather than pale gray headers.
  3. Deploy semantic `chunk-filled` icons as purposeful anchors where helpful (avoid `icons: 0` across multi-slide decks unless explicitly disabled).
  4. Label non-empirical schematic diagrams explicitly (for example, `"概念示意 · 非实测"` / `"Conceptual · non-empirical"`) without fabricating technical ratings or dates.
  5. Keep large dark-blue backgrounds strictly excluded throughout the deck.

## V. Page Roster

All 14 structured prototypes belong to Master `aesc_share_master` (`AESC CTS Share`). Prototype `#slide-N` anchors map 1-to-1 to this 14-page canonical order (`1..14`):

| File | Layout key | Picker name | Role & key slots / interactive links |
| --- | --- | --- | --- |
| `01_cover.svg` | `aesc_share_cover` | AESC Share · Cover | Black-white-gray-gold industrial drafting cover; `title`, `subtitle`, `version`, `author`, `date`, `cover-visual-slot` (`object`) |
| `02_toc.svg` | `aesc_share_toc` | AESC Share · Interactive Agenda | 4-pillar agenda cards + clickable `前往本节 →` jumps (`#slide-3`, `#slide-7`, `#slide-9`, `#slide-12`) |
| `03_chapter.svg` | `aesc_share_chapter` | AESC Share · Chapter and Goal | Chapter numeral, title, desc, `本节学习目标` (`{{LEARNING_GOAL}}`), right `picture` slot + bottom nav |
| `04_content.svg` | `aesc_share_content` | AESC Share · Flexible Content | CTS header + open `1152 × 476` `object` canvas + source + bottom nav |
| `04a_two_col_compare.svg` | `aesc_share_two_col_compare` | AESC Share · Two-Column Comparison | Parallel comparison columns (charcoal vs gold header) + `要点总结` + bottom nav |
| `04b_visual_text_focus.svg` | `aesc_share_visual_text_focus` | AESC Share · Equipment and Visual Focus | **Peel-the-Onion Layer 1**: left equipment `picture` + `放大设备细节 →` (`#slide-13`) + right function/interface breakdown |
| `04c_system_architecture.svg` | `aesc_share_system_architecture` | AESC Share · System Architecture Overview | **Peel-the-Onion Layer 0**: global layered topology (`object` proxy with AI equipment PNGs + editable gold flow arrows) + `进入细节放大页 →` (`#slide-13`) |
| `04d_equipment_params.svg` | `aesc_share_equipment_params` | AESC Share · Parameters and Metrics | 3 dimension-separated metric cards (`LABEL`/`VALUE`/`UNIT`/`SCOPE`) + right `equipment_pcs.png` `picture` + caption |
| `04e_master_gantt.svg` | `aesc_share_master_gantt` | AESC Share · Master Gantt Schedule | ThinkCell-style multi-phase master Gantt (`object` proxy + calendar grid) + 3 contract milestone callouts |
| `04f_wp_status_gantt.svg` | `aesc_share_wp_status_gantt` | AESC Share · WP Status and Dual-Track Gantt | WP status lights + Baseline vs Forecast dual-track Gantt (`object` proxy) + 3 activities + milestone + risk/mitigation |
| `04g_table_org_batch.svg` | `aesc_share_table_org_batch` | AESC Share · Structured Table and Batch Matrix | Lead summary + native `semantic-table.v2` editable matrix + table note + bottom nav |
| `04h_layer_summary.svg` | `aesc_share_layer_summary` | AESC Share · Layer Summary and Check | 3-column learning closure (`01 确认 / 02 动作 / 03 交付物`) + `理解检查` + `对我们意味着什么` banner |
| `04i_image_detail_zoom.svg` | `aesc_share_image_detail_zoom` | AESC Share · Image Detail Zoom | **Peel-the-Onion Layer 2**: full-canvas `1112 × 540` detail `picture` + caption + clickable `← Back` (`#slide-7`) |
| `05_ending.svg` | `aesc_share_ending` | AESC Share · Closing | Centered `#F5F5F4` closing band + gold rule + `thank_you`, `closing_note`, `contact`, `date` + bottom CTS logo |

Sample Gantt bars, topology nodes, and matrix rows are illustrative scaffolds; downstream slides replace them with verified project or engineering facts.

## VI. Assets & AI Industrial Illustration Policy

### 6.1 AI Industrial Illustration Standard (Mandatory for Architecture & Equipment)

Whenever a shared deck depicts industrial systems, battery storage subsystems, hardware architecture, or equipment details without verified client-provided diagrams:
- Generate visual assets first via the configured AI image backend (`text_policy: none` — zero baked-in labels inside bitmaps) using one unified visual direction: **clean industrial-tech flat/isometric engineering graphic, crisp black/charcoal/gray linework and minimal muted gold (`#B78E52`) accents on a clean `#F7F9FA` or `#FFFFFF` ground, no clutter or heavy shadows**.
- **Never fabricate technical ratings, terminal pinouts, or certification marks** inside images. Record prompt constraints in `<project_path>/images/image_prompts.json`.
- Keep **all text annotations, boundary boxes, energy/signal arrows, and legends as natively editable SVG/DrawingML elements** overlaid outside the bitmap so reviewers can edit labels directly in PowerPoint.

### 6.2 Packaged Assets

| Path | Size | Usage |
| --- | --- | --- |
| `../images/logo_aesc_cts.png` | `340 × 49 px` (`9,251 B`) | Byte-identical `AESC \| CTS GLOBAL SERVICE` header/closing mark |
| `../images/equipment_battery_cabinet.png` | `1254 × 1254 px` | BESS battery cabinet visual node (`03_chapter`, `04b`, `04c`) |
| `../images/equipment_pcs.png` | `1254 × 1254 px` | PCS converter visual node (`04c`, `04d`, `04i`) |
| `../images/equipment_transformer.png` | `1254 × 1254 px` | Transformer / grid tie visual node (`04c`) |

## VII. Placeholder Overrides

- `{{SECTION_NAME}}`: top-left eyebrow beside gold dash; align wording with the active chapter pill in `bottom-nav`.
- **Interactive anchors (`<a href="#slide-N">`)**: live inside Slide-local `<g id="bottom-nav">`, `<g id="toc-jump-links">`, `<g id="zoom-trigger">`, `<g id="arch-zoom-trigger">`, and `<g id="zoom-back-control">` (never on `master`/`layout` atoms). Every generated deck must update all `#slide-N` targets to valid 1-based output slide numbers matching its real roster (`native-hyperlinks.md`).
- **Dimension separation (`04d`)**: keep `{{VALUE_n}}`, `{{UNIT_n}}`, and `{{SCOPE_n}}` in separate slots so engineering magnitudes, units, and test conditions remain unambiguous.

## VIII. Scenario Playbook (S1–S3) & Mandatory Visual Rules

Present these 3 selectable sharing scenarios during Stage 2 (`design_directions` / `template_application` or chat fallback) so the user can confirm the flow:

| Code | Scenario | Target use cases | Primary prototype subset |
| --- | --- | --- | --- |
| **S1** | 项目进度与 PMO 分享 | Weekly/monthly project progress, milestone tracking, work-package updates, production/logistics schedules | `01_cover` → `02_toc` → `04e_master_gantt` + `04f_wp_status_gantt` + `04g_table_org_batch` → `05_ending` |
| **S2** | 系统架构与技术方案分享 | System architecture briefings, product/subsystem deep dives, technical solution reviews | **Peel-the-Onion chain**: `04c_system_architecture` (Layer 0) → `04b`/`04d` (Layer 1) → `04i_image_detail_zoom` (Layer 2) |
| **S3** | 工程与运维培训课件 | Engineering, O&M, and middle-management technical training courseware | `03_chapter` (`{{LEARNING_GOAL}}`) → `04a`/`04b`/`04c`/`04d` → `04h_layer_summary` (`确认/动作/交付物` + `理解检查`) → `04i_image_detail_zoom` |

### Mandatory Representation Rules

1. **Schedule = Mandatory Gantt Chart**: any slide conveying project schedules, delivery roadmaps, work-package progress, or dated milestones **MUST** use `04e_master_gantt` (multi-phase calendar bars + milestone diamonds) or `04f_wp_status_gantt` (status indicator + baseline-vs-forecast dual-track Gantt). Decorative card timelines are prohibited when date spans or schedule variances exist.
2. **System Architecture = AI Industrial Visuals + "剥洋葱" Three-Layer Drill-Down**:
   - **Layer 0 (Global Overview — `04c`)**: show the complete system topology from a top-down bird's-eye perspective using AI-generated industrial visual nodes + editable energy/control arrows and clear subsystem boundaries.
   - **Layer 1 (Subsystem / Equipment Focus — `04b`, `04d`)**: peel into individual subsystems or core equipment, pairing AI industrial graphics with structured principles, boundaries, and dimension-separated parameters.
   - **Layer 2 (Interactive Detail Zoom — `04i`)**: when dense architecture schematics or detailed equipment graphics need close inspection, add linked `IMAGE DETAIL` zoom slide(s) connected bidirectionally via `<a href="#slide-N">` triggers on Layer 0/1 and `← Back` on `04i`.
