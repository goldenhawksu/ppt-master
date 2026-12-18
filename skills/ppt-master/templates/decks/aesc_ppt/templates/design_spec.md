---
deck_id: aesc_ppt
kind: deck
category: brand
summary: AESC corporate management reviews for CTS, quality, cost, and service logistics — storyline-led, evidence-first decks that turn data into decisions and follow-up actions.
keywords: [aesc, corporate, management-review, data-insights, operations]
primary_color: "#2563EB"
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
  01_cover: ["{{BRAND_LABEL}}", "{{TITLE}}", "{{SUBTITLE}}", "{{AUTHOR}}", "{{DATE}}"]
  02_toc: ["{{BRAND_LABEL}}", "{{PAGE_NUM}}", "{{TOC_TITLE}}", "{{TOC_ITEM_1_TITLE}}", "{{TOC_ITEM_1_DESC}}", "{{TOC_ITEM_2_TITLE}}", "{{TOC_ITEM_2_DESC}}", "{{TOC_ITEM_3_TITLE}}", "{{TOC_ITEM_3_DESC}}", "{{TOC_ITEM_4_TITLE}}", "{{TOC_ITEM_4_DESC}}", "{{TOC_ITEM_5_TITLE}}", "{{TOC_ITEM_5_DESC}}"]
  03_chapter: ["{{BRAND_LABEL}}", "{{PAGE_NUM}}", "{{CHAPTER_NUM}}", "{{CHAPTER_TITLE}}", "{{CHAPTER_DESC}}"]
  04_content: ["{{BRAND_LABEL}}", "{{PAGE_NUM}}", "{{PAGE_TITLE}}", "{{KEY_MESSAGE}}", "{{CONTENT_AREA}}", "{{SOURCE}}"]
  04a_content_chart_insight: ["{{BRAND_LABEL}}", "{{PAGE_NUM}}", "{{PAGE_TITLE}}", "{{KEY_MESSAGE}}", "{{INSIGHT}}", "{{EVIDENCE}}", "{{ACTION}}", "{{SOURCE}}"]
  04b_content_comparison: ["{{BRAND_LABEL}}", "{{PAGE_NUM}}", "{{PAGE_TITLE}}", "{{KEY_MESSAGE}}", "{{BASELINE_LABEL}}", "{{PROPOSED_LABEL}}", "{{BASELINE_EVIDENCE}}", "{{PROPOSED_EVIDENCE}}", "{{COMPARISON_TAKEAWAY}}", "{{SOURCE}}"]
  04c_content_hero_number: ["{{BRAND_LABEL}}", "{{PAGE_NUM}}", "{{PAGE_TITLE}}", "{{KEY_MESSAGE}}", "{{METRIC_LABEL}}", "{{VALUE}}", "{{BASELINE}}", "{{IMPLICATION}}", "{{SOURCE}}"]
  04d_content_bridge: ["{{BRAND_LABEL}}", "{{PAGE_NUM}}", "{{PAGE_TITLE}}", "{{KEY_MESSAGE}}", "{{BRIDGE_TAKEAWAY}}", "{{SOURCE}}"]
  04e_content_table_trend: ["{{BRAND_LABEL}}", "{{PAGE_NUM}}", "{{PAGE_TITLE}}", "{{KEY_MESSAGE}}", "{{TABLE_NOTE}}", "{{ACTION}}", "{{SOURCE}}"]
  05_ending: ["{{THANK_YOU}}", "{{BRAND_LABEL}}", "{{CONTACT_INFO}}", "{{DATE}}"]
---

# AESC Corporate — Design Specification

## I. Template Overview

| Application context | Definition |
| --- | --- |
| Recurring presentation family | AESC corporate management reviews covering CTS business reports, overseas project analysis, quality performance, cost, service logistics, and strategic planning |
| Intended audiences and outcomes | Business managers and leadership assessing verified evidence, evaluating comparable alternatives, and aligning on decisions, owners, and follow-up actions |
| Delivery and reading assumptions | Presented in management reviews and circulated afterward for close reading; each analytical slide carries a self-contained claim, evidence visual, source, and implication |
| Representative narrative/page roles | Cover, table of contents, chapter divider, flexible content canvas, chart-and-insight rail, two-column comparison, hero metric with trend, additive attribution bridge, lookup table with context trend, and closing slide |

- **Visual voice**: clean, data-dense, restrained, evidence-led, and bilingual-capable (default English with brand label `ΛESC`; Chinese decks use `"远景动力"`).
- **Theme mode**: white interior pages (`#FFFFFF`), natural-tone photographic cover (`cover.jpg`), and dark photographic ending (`end.jpg`).
- **Structure**: one Master family (`aesc_corporate_master` / `AESC Corporate`) with 10 distinct Layouts covering canonical framing and five analytical evidence compositions. The roster provides reusable prototypes rather than a fixed page count, agenda, or mandatory sequence; downstream planning selects, repeats, skips, or reorders pages to fit actual material.

## II. Color Scheme

| Role | Color | Application |
| --- | --- | --- |
| Primary (Volt Blue) | `#2563EB` | Title accents, section markers, focused data series, bars, or headline metrics |
| Navy | `#0D1F6E` | Large headings on light fields when deeper contrast is needed |
| Main text | `#1A1818` | Titles and primary body text |
| Charcoal | `#374151` | Key messages, secondary emphasis, totals, and context series |
| Body text | `#3A3838` | Descriptions and prose |
| Header gray | `#9B9B9B` | Header metadata and source line |
| Neutral gray | `#6B7280` | Context and baseline series; decreases that are not problems |
| Rule gray | `#DDDDDD` | Header divisions and primary structural dividers |
| Light rule | `#EEEEEE` | Subtle content separators and table header fills |
| White | `#FFFFFF` | Shared Master background; cover text over photograph |
| Ending dark | `#1C1C1C` | Dark identity field of the photographic ending |
| Ending title | `#DEDEDE` | Closing headline text on dark background |
| Ending detail | `#888888` | Subdued contact and date lines on dark ending |
| Eco-Green | `#00C87A` | Source-supported positive meaning only (target met, verified improvement) |
| Alert Red | `#DC2626` | Semantic risk/problem indicator only — see binding rule below |

**Semantic red (binding)**: `#DC2626` is the only red permitted, and only for an explicit risk label, warning callout, named-threshold breach, chart anomaly annotation, unresolved-blocker banner, or a deviation the source explicitly identifies as a problem. Never use red (or `#EF4444`, `#B91C1C`, etc.) for headers, accent bars, dividers, card borders, bullets, icon fills, tinted panels, or decoration. Volt Blue focuses the evidence; neutrals carry context.

"Down" is not automatically "bad": lower cost, defects, delay, or complaints can be an improvement. Apply one test — *is the value explicitly flagged as a risk, an issue, or below a named threshold?* If yes, use `#DC2626`; if no, use `#6B7280` (direction only, no alarm) with a trend icon. Example: spare-parts cost +12% within the annual cap stays gray; first-time-fix rate 63% against an 80% SLA uses `#DC2626`.

## III. Typography

Root bilingual stack used across all prototypes: `Arial, "Microsoft YaHei", sans-serif` (one Latin face + one East Asian face so DrawingML export emits exact `a:latin` + `a:ea` pairs without redundant fallback warnings). Downstream decks may substitute language-appropriate installed faces (English: `Arial, sans-serif`; Chinese with installed brand typeface: `"方正兰亭黑_GBK", Arial, sans-serif` only when confirmed installed, otherwise `"Microsoft YaHei"` / `"PingFang SC"`).

| Role | Size | Appearance |
| --- | --- | --- |
| Cover title / subtitle / author | 56 / 24 / 28 px | Bold white / white / bold primary ink; title and subtitle sit over the cover photograph |
| Chapter numeral / title / description | 52 / 40 / 20 px | Bold Volt Blue / bold primary ink / body text |
| TOC title / item / description | 28 / 22 / 16 px | Bold primary ink; description in body text |
| Content title | 32 px | Bold primary ink; evidence-backed claim on analytical pages |
| Key message | 20 px | Charcoal |
| Insight / takeaway | 24–28 px | Bold Volt Blue |
| Hero metric | 80 px | Bold Volt Blue; unit and baseline set separately |
| Chart labels / values | 16 / 18 px | Charcoal; values bold |
| Header | 16 / 13 px | Brand (`16 px` bold) / auxiliary metadata (`13 px`) |
| Source | 12 px | Header gray (`#9B9B9B`) |
| Ending | 36 / 20 / 14 / 12 px | Thanks / brand / contact / date |

Rewrite copy or adapt composition rather than shrinking text below readable viewing size.

## IV. Signature Design Elements

- **Four-zone header** on all interior pages (`02_toc` through `04e_content_table_trend`): editable brand slot at `x = 24`, fixed domain `aesc-group.com` centered at `x = 480`, fixed classification `document level : confidential` centered at `x = 880`, and centered `slide-number` slot at `x = 1200`; vertical dividers at `x = 320, 640, 1120` (`y = 10–28`); lower rule at `y = 38`.
- **Shared title block** on content pages (`04_content` and `04a`–`04e`): left Volt Blue bar (`x = 56, y = 55, 5 × 38`), claim title baseline `y = 84` with a `200 px` Volt Blue underline at `y = 98`, key-message baseline `y = 128`, light separator at `y = 148`, primary evidence area `y = 154–656` (or `y = 184–598` on structured evidence pages), and source baseline `y = 700`.
- **Photographic cover (`01_cover`)**: full-width photograph at `x = 0, y = 44, 1280 × 534` in its original natural tones — **no overlay, scrim, gradient, filter, or local darkening** behind the title. Title and subtitle remain left-aligned over the photograph; author and date sit in the lower white strip (`y = 578–720`).
- **TOC and chapter rhythm**: five TOC rows separated by subtle horizontal rules with pale-blue (`0.3` opacity) numerals; chapter divider carries a tall left Volt Blue bar (`x = 56, y = 80, 5 × 340`) as a breathing transition between dense analytical sections.
- **Alignment exceptions**: general body and object carriers enter upper-left (`text-anchor="start"`). Centered closing slots on `05_ending`, centered fixed header metadata (`x = 480, 880`), and the centered header `slide-number` field (`x = 1200`) are intentional short focal/field exceptions.
- **Layer ownership**: the shared `#FFFFFF` canvas background belongs to `aesc_corporate_master`; page chrome, photographs, dividers, and fixed evidence-rail headings/icons belong to each Layout; variable copy and composite visual zones belong to placeholder slots.
- **Optional AESC "A" arch watermark**: path `M-54 98 L0 0 L54 98 L40 98 L0 20 L-40 98 Z` (`100 × 98` base) may be placed subtly with `fill-opacity` via `transform="translate(cx,cy) scale(s)"`.

## V. Page Roster

All prototypes share Master `aesc_corporate_master` (`AESC Corporate`). Each Layout has one complete prototype.

| File | Master | Layout key | PowerPoint picker name | Visual character | Reusable slots |
| --- | --- | --- | --- | --- | --- |
| `01_cover.svg` | AESC Corporate | `aesc_corporate_cover` | AESC Corporate · Cover | White top/bottom strips framing full-bleed cover photograph | Brand (`body`), title (`title`), subtitle (`subtitle`), author (`body`), date (`date`) |
| `02_toc.svg` | AESC Corporate | `aesc_corporate_toc` | AESC Corporate · Contents | 4-zone header with five rule-separated numbered TOC rows | Brand (`body`), page number (`slide-number`), TOC title (`title`), five indexed title/description pairs (`body`) |
| `03_chapter.svg` | AESC Corporate | `aesc_corporate_chapter` | AESC Corporate · Chapter | 4-zone header with tall left Volt Blue vertical bar | Brand (`body`), page number (`slide-number`), chapter number (`body`), chapter title (`title`), chapter description (`subtitle`) |
| `04_content.svg` | AESC Corporate | `aesc_corporate_content` | AESC Corporate · Flexible Content | 4-zone header, claim title block, open `1168 × 502` evidence canvas | Brand (`body`), page number (`slide-number`), page title (`title`), key message (`body`), content area (`object`), source (`footer`) |
| `04a_content_chart_insight.svg` | AESC Corporate | `aesc_corporate_chart_insight` | AESC Corporate · Chart and Insight | Dominant left chart zone (~62% width) + right `CONCLUSION / EVIDENCE / ACTION` icon rail | Brand, page number, title, key message, chart evidence (`object` proxy), insight/evidence/action (`body`), source (`footer`) |
| `04b_content_comparison.svg` | AESC Corporate | `aesc_corporate_comparison` | AESC Corporate · Comparison | Two parallel evidence columns (neutral baseline vs Volt Blue proposed) + full-width takeaway | Brand, page number, title, key message, baseline/proposed labels (`body`), baseline/proposed evidence (`object`), comparison takeaway (`body`), source (`footer`) |
| `04c_content_hero_number.svg` | AESC Corporate | `aesc_corporate_hero_number` | AESC Corporate · Hero Metric | Left `80 px` decision metric with baseline & implication + right supporting trend zone | Brand, page number, title, key message, metric label/value/baseline/implication (`body`), supporting trend (`object` proxy), source (`footer`) |
| `04d_content_bridge.svg` | AESC Corporate | `aesc_corporate_bridge` | AESC Corporate · Attribution Bridge | Full-width additive waterfall bridge zone + bottom attribution takeaway bar | Brand, page number, title, key message, bridge visual (`object` proxy), bridge takeaway (`body`), source (`footer`) |
| `04e_content_table_trend.svg` | AESC Corporate | `aesc_corporate_table_trend` | AESC Corporate · Table and Trend | Left exact-lookup table + right context trend chart + action callout & table note | Brand, page number, title, key message, lookup table (`object` proxy), context trend (`object` proxy), table note (`body`), action (`body`), source (`footer`) |
| `05_ending.svg` | AESC Corporate | `aesc_corporate_ending` | AESC Corporate · Closing | Full-bleed dark watermark photograph with centered closing stack | Closing message (`title`), brand (`body`), contact (`body`), date (`date`) |

The sample charts, table rows, and numbers inside the `object` (`data-pptx-binding="proxy"`) slots of `04a`–`04e` are synthetic illustrations (marked "Illustrative"), not AESC business data. Downstream slides replace them with verified data and the visualization form that fits the argument (§IX) while keeping the Layout zones intact.

## VI. Assets

| Path | Role and preserved treatment |
| --- | --- |
| `../images/cover.jpg` | Full-bleed cover photograph (landscape + AESC "A"); byte-identical to original; display in natural tones with no overlay, gradient, filter, or local darkening |
| `../images/end.jpg` | Full-bleed dark ending photograph (AESC "A" watermark); byte-identical to original; centered aspect-fill |
| `../icons/chunk-filled/lightbulb.svg` | Synced `chunk-filled` icon for `CONCLUSION` rail heading on `04a` |
| `../icons/chunk-filled/chart-bar.svg` | Synced `chunk-filled` icon for `EVIDENCE` rail heading on `04a` |
| `../icons/chunk-filled/flag.svg` | Synced `chunk-filled` icon for `ACTION` headings on `04a` and `04e` |
| `../icons/chunk-filled/arrow-trend-down.svg` | Synced `chunk-filled` icon for baseline/delta direction indicators on `04c` and `04e` |

**Cover and ending image lock**: cover pages reference `cover.jpg` and ending pages reference `end.jpg`. Do not substitute AI-generated or web-sourced images unless the user explicitly supplies custom cover or ending imagery.

## VII. Placeholder Overrides

Declared in the `placeholders:` frontmatter map:

- `{{BRAND_LABEL}}`: editable corporate wording (`ΛESC` default for English, `"远景动力"` for Chinese).
- `{{TOC_TITLE}}` and indexed `{{TOC_ITEM_1_TITLE}}`–`{{TOC_ITEM_5_TITLE}}` / `{{TOC_ITEM_1_DESC}}`–`{{TOC_ITEM_5_DESC}}` on `02_toc`.
- `{{CHAPTER_DESC}}`: chapter lead-in line on `03_chapter`.
- `{{KEY_MESSAGE}}`: management implication line directly beneath the claim title on `04_content` and `04a`–`04e`.
- Analytical slot placeholders: `{{INSIGHT}}`, `{{EVIDENCE}}`, `{{ACTION}}` (`04a`); `{{BASELINE_LABEL}}`, `{{PROPOSED_LABEL}}`, `{{BASELINE_EVIDENCE}}`, `{{PROPOSED_EVIDENCE}}`, `{{COMPARISON_TAKEAWAY}}` (`04b`); `{{METRIC_LABEL}}`, `{{VALUE}}`, `{{BASELINE}}`, `{{IMPLICATION}}` (`04c`); `{{BRIDGE_TAKEAWAY}}` (`04d`); `{{TABLE_NOTE}}`, `{{ACTION}}` (`04e`).
- **Schedule preference**: milestone-driven action plans prefer a clean ThinkCell-style Gantt schedule (`gantt_chart`) with readable dates, milestones, and dependencies over decorative timeline cards.

## VIII. Business Reporting Story Guidance

For recurring AESC management reviews (CTS, overseas projects, quality, cost, service logistics), the deck argues toward a decision rather than listing activities. The six-stage arc below is a reusable default that Strategist adapts, merges, reorders, or trims to fit the actual audience and material (keeping actions and resource requests identifiable even when sharing a slide):

| Stage | Management question | Core evidence | Sample Chinese TOC wording |
| --- | --- | --- | --- |
| 1. Scope & baseline | What is in scope and what capability exists today? | Reporting boundary, operational scale, existing capability, reference period | `"管理范围与基础能力"` |
| 2. Gap & priority | Where is the gap and how severe is it? | Actual vs comparable baseline; affected region, customer, or process | `"执行侧痛点与现状差距"` |
| 3. Explanation | What drives the gap and where are the levers? | Factor contributions, observed handoffs, case evidence; separate hypothesis from verified cause | `"问题根因分析"` |
| 4. Alternatives | How do options compare and what are the trade-offs? | Comparable options on shared dimensions, assumptions, expected effects | `"改进方案设计"` |
| 5. Execution | Who delivers what, by when? | SMART deliverable, owner, acceptance criterion, deadline, dependencies | `"行动计划"` |
| 6. Decision required | What support is needed and what does it return? | Requested support, cost, benefit horizon, uncertainty, consequence of delay | `"资源诉求与预期收益"` |

**Evidence discipline**:

- **Claim title + implication**: analytical pages lead with an evidence-backed claim (`{{PAGE_TITLE}}`) and a non-redundant management implication (`{{KEY_MESSAGE}}`) following `[value] vs [benchmark] — [management implication]`.
- **Traceability & reconciliation**: distinguish observed actuals, derived calculations, targets/benchmarks, forecasts, and qualitative hypotheses. Recompute totals, shares, percentage changes vs percentage-point (`pp`) changes, and target attainment from verified inputs so headlines, charts, tables, and notes agree. Keep missing observations explicitly missing; never use template illustration numbers as real data. Put a concise, locatable source in `{{SOURCE}}` (`"internal data"` alone is insufficient).
- **SMART actions**: tie each resource request to the action it enables; keep pending owners, approvals, budgets, or dates visibly pending rather than inventing commitments.

## IX. Evidence-Led Data Visualization

**Principle — maximize useful evidence, not chart count.** Choose the visual form from the relationship the reader must understand (`templates/charts/charts_index.json` and `templates/tables/tables_index.json`). Every analytical page in stages 2–4 should carry a meaningful chart, table, or structured diagram rather than bullets alone; avoid defaulting to a grid of unrelated KPI cards.

| Analytical intent | Starting visualization references | Matching prototype |
| --- | --- | --- |
| Ranking / magnitude | `horizontal_bar_chart`, `bar_chart`, `dumbbell_chart` | `04a` |
| Deviation vs target | `bullet_chart`, `butterfly_chart`, `progress_bar_chart` | `04a` |
| Change over time | `line_chart`, `area_chart`, `dual_axis_line_chart` | `04c`, `04a` |
| Part-to-whole | `stacked_bar_chart`, `donut_chart`, `treemap_chart` | `04a` |
| Regional / multi-series comparison | `grouped_bar_chart`, `heatmap_chart` | `04a`, `04b` |
| Distribution / concentration | `box_plot_chart`, `pareto_chart` | `04a` |
| Correlation / cost-benefit | `scatter_chart`, `bubble_chart`, `quadrant_bubble_scatter` | `04a` |
| Additive attribution | `waterfall_chart` | `04d` |
| Flow / conversion | `sankey_chart`, `funnel_chart` | `04` |
| Schedule / milestones | `gantt_chart`, `project_schedule_table`, `timeline` | `04` |
| Exact lookup | `basic_table`, `consulting_table`, `comparison_table` | `04e` |

**Chart styling rules**:

- One dominant chart per page; Volt Blue (`#2563EB`) highlights the claim series/bar/point while Neutral Gray (`#6B7280`) and Charcoal (`#374151`) carry context (no rainbow palettes).
- Label values directly; drop redundant gridlines and legends; sort ranked bars by value; start bar axes at zero; preserve true calendar spacing on time axes.
- Show period, unit, denominator, baseline/target, and source wherever interpretation depends on them; annotate exceptions directly and apply `#DC2626` only under the §II semantic-red rule.

**AESC data-visualization grammar & supplementary audit**: after `aesc_ppt` is selected, read `${SKILL_DIR}/templates/decks/aesc_ppt_data_viz/templates/design_spec.md` §VIII (which owns the AESC adaptation of `${SKILL_DIR}/references/data-viz-grammar/SKILL.md` and triggers `${SKILL_DIR}/scripts/check_aesc_viz.py "<project_path>" --require-charts --json` before Verify Charts and final SVG gates). Resolve these paths from the retained absolute Skill root, apply them to this workspace's own 10 prototypes and Layout keys, and audit filled evidence rather than unfilled template markers.

## X. Icons as Evidence Marks

- **Locked icon library**: `chunk-filled` (`data-icon="chunk-filled/<name>"`). Sync needed icons into `<workspace>/icons/chunk-filled/` via `icon_sync.py`.
- **Purpose**: use icons only when they communicate direction, status, category, or step faster than prose (trend beside a KPI/delta, risk/target status, comparison category, process step, action owner/deliverable, or insight-rail headings). Never use icons as decorative bullets or quantity stand-ins.
- **Sizing & color**: `24–32 px` inline with `16–22 px` text; `40–48 px` as a category anchor; at most one icon per unit and roughly six per page. Use Volt Blue (`#2563EB`) for focus, Neutral Gray (`#6B7280`) for context, Eco-Green (`#00C87A`) and Alert Red (`#DC2626`) strictly under §II rules (for a non-problem decrease, use `arrow-trend-down` in `#6B7280`).
- **Verified starting pool (`chunk-filled`)**: `arrow-trend-up`, `arrow-trend-down`, `triangle-exclamation`, `circle-exclamation`, `circle-checkmark`, `badge-check`, `shield-check`, `target-arrow`, `gauge-high`, `gauge-low`, `clock`, `calendar`, `hourglass-half-top`, `stopwatch`, `truck`, `ship`, `plane`, `box`, `route`, `factory`, `wrench`, `toolbox`, `cog`, `battery-full`, `bolt`, `dollar`, `coin`, `wallet`, `receipt`, `globe`, `map-pin`, `building`, `users`, `user`, `lightbulb`, `chart-bar`, `chart-line`, `chart-pie`, `arrows-rotate-clockwise`, `flag`, `clipboard`, `list-ordered`.
