---
deck_id: aesc_pnl
kind: deck
category: brand
summary: AESC CTS 经营业绩与损益复盘品牌模板——白底四象限卡片、编号经营仪表盘、痛点破局双徽标与核心转变横条，全页右上角固定 AESC | CTS GLOBAL SERVICE Logo。
keywords: [AESC, CTS, PNL, 经营汇报, 业绩达成, 降本增效, 四象限, 损益复盘]
primary_color: "#0F243E"
canvas_format: ppt169
canvas_width: 1280
canvas_height: 720
canvas_viewbox: "0 0 1280 720"
source_canvas_width: 1280
source_canvas_height: 720
source_viewbox: "0 0 1280 720"
replication_mode: standard
native_structure_mode: structured
page_count: 8
placeholders:
  01_cover: ["{{BRAND_LABEL}}", "{{TITLE}}", "{{SUBTITLE}}", "{{AUTHOR}}", "{{DATE}}", "{{PAGE_NUM}}"]
  02_toc: ["{{PAGE_TITLE}}", "{{SUBTITLE}}", "{{TOC_ITEM_1_TITLE}}", "{{TOC_ITEM_1_DESC}}", "{{TOC_ITEM_2_TITLE}}", "{{TOC_ITEM_2_DESC}}", "{{TOC_ITEM_3_TITLE}}", "{{TOC_ITEM_3_DESC}}", "{{TOC_ITEM_4_TITLE}}", "{{TOC_ITEM_4_DESC}}", "{{PAGE_NUM}}"]
  03_chapter: ["{{CHAPTER_NUM}}", "{{CHAPTER_TITLE}}", "{{CHAPTER_DESC}}", "{{PAGE_NUM}}"]
  04_content: ["{{PAGE_TITLE}}", "{{SUBTITLE}}", "{{CONTENT_AREA}}", "{{PAGE_NUM}}"]
  04a_content_quadrant_dashboard: ["{{PAGE_TITLE}}", "{{SUBTITLE}}", "{{Q1_TITLE}}", "{{Q1_NOTE}}", "{{Q2_TITLE}}", "{{Q3_TITLE}}", "{{Q4_TITLE}}", "{{DECISION_1}}", "{{DECISION_2}}", "{{DECISION_3}}", "{{PAGE_NUM}}"]
  04b_content_challenges: ["{{PAGE_TITLE}}", "{{SUBTITLE}}", "{{CHIP_1}}", "{{CHIP_2}}", "{{CHIP_3}}", "{{CHIP_4}}", "{{CARD_1_TITLE}}", "{{CARD_1_TAG}}", "{{CARD_1_PAIN}}", "{{CARD_1_PATH_1}}", "{{CARD_1_PATH_2}}", "{{CARD_1_PATH_3}}", "{{CARD_1_PATH_4}}", "{{CARD_2_TITLE}}", "{{CARD_2_TAG}}", "{{CARD_2_PAIN}}", "{{CARD_2_PATH_1}}", "{{CARD_2_PATH_2}}", "{{CARD_2_PATH_3}}", "{{CARD_2_PATH_4}}", "{{CARD_3_TITLE}}", "{{CARD_3_TAG}}", "{{CARD_3_PAIN}}", "{{CARD_3_PATH_1}}", "{{CARD_3_PATH_2}}", "{{CARD_3_PATH_3}}", "{{CARD_3_PATH_4}}", "{{CARD_4_TITLE}}", "{{CARD_4_TAG}}", "{{CARD_4_PAIN}}", "{{CARD_4_PATH_1}}", "{{CARD_4_PATH_2}}", "{{CARD_4_PATH_3}}", "{{CARD_4_PATH_4}}", "{{SHIFT_1}}", "{{SHIFT_2}}", "{{SHIFT_3}}", "{{SHIFT_4}}", "{{PAGE_NUM}}"]
  04c_content_opportunities: ["{{PAGE_TITLE}}", "{{SUBTITLE}}", "{{CARD_1_TITLE}}", "{{CARD_1_SUBTITLE}}", "{{CARD_1A_TITLE}}", "{{CARD_1A_BODY_1}}", "{{CARD_1A_BODY_2}}", "{{CARD_1B_TITLE}}", "{{CARD_1B_BODY_1}}", "{{CARD_1B_BODY_2}}", "{{CARD_2_TITLE}}", "{{CARD_2_SUBTITLE}}", "{{CARD_2A_TITLE}}", "{{CARD_2A_BODY_1}}", "{{CARD_2A_BODY_2}}", "{{CARD_2B_TITLE}}", "{{CARD_2B_BODY_1}}", "{{CARD_2B_BODY_2}}", "{{CARD_3_TITLE}}", "{{CARD_3_SUBTITLE}}", "{{CARD_3A_TITLE}}", "{{CARD_3A_BODY_1}}", "{{CARD_3A_BODY_2}}", "{{CARD_3B_TITLE}}", "{{CARD_3B_BODY_1}}", "{{CARD_3B_BODY_2}}", "{{CARD_4_TITLE}}", "{{CARD_4_SUBTITLE}}", "{{CARD_4_TAG}}", "{{CARD_4A_TITLE}}", "{{CARD_4A_BODY_1}}", "{{CARD_4A_BODY_2}}", "{{CARD_4B_TITLE}}", "{{CARD_4B_BODY_1}}", "{{CARD_4B_BODY_2}}", "{{PAGE_NUM}}"]
  05_ending: ["{{THANK_YOU}}", "{{ENDING_MESSAGE}}", "{{PAGE_NUM}}"]
---

# AESC CTS 经营业绩与损益复盘模板设计规范

> 基于 CTS 经营汇报参考图的叙事逻辑与展示风格构建的结构化 Deck 模板工作区；全套页面共享白底母版，右上角固定保留 AESC | CTS GLOBAL SERVICE 组合 Logo。

## I. Template Overview

| 属性 | 规范 |
| --- | --- |
| 模板定位 | AESC CTS 经营业绩、损益复盘与机会规划专用品牌模板（PNL 业务汇报） |
| 受众与目的 | 经营管理层与区域／职能负责人；用一页四象限讲清「结果 → 差距 → 结构 → 决策」 |
| 视觉范式 | 白底清爽 × 信息密集 × 四象限卡片化 × 结论与决策并重 |
| 主题与母版 | 单一白底母版 `aesc_pnl_master`（`#FFFFFF`），配合 8 个独立结构化 Layout |
| 画布规格 | 1280 × 720（`ppt169`）；左右安全边距 56 px，顶部 36 px 四分区页眉，正文区间 y = 96–650 px |
| 页眉规范 | 每页顶部 36 px 四分区页眉：左区粗体 `"远景动力"`，中左居中 `"aesc-group.com"`，中右居中 `"document level : confidential"`，右区页码 `{{PAGE_NUM}}`；竖分隔线 x = 320 / 640 / 1172，底横线 y = 36；右侧 Logo `../images/logo_aesc_cts.png` 固定于 x = 1050, y = 47, 182 × 26 |

**推荐叙事闭环（作为可选页面节奏，不强制页数或顺序）**

1. **结果页（04a）**：一页四象限——① 总体目标与达成进度（进度条与履约分布）② 区域调整前后对比（分组柱与达成率）③ 业务结构（柱线组合）④ 提请决策事项（三条编号底块），讲清「结果 → 差距 → 结构 → 诉求」。
2. **挑战与破局页（04b）**：顶部「四大痛点」标签条 → 2×2 区域／职能卡片（红色「核心痛点」+ 深蓝「破局路径」四条编号措施）→ 底部深蓝「核心转变」横条。
3. **机会与增效页（04c）**：2×2 编号业务域（深蓝 / 青绿 / 钢蓝 / 琥珀四色分域），每域 2 个左侧色条子卡片。

## II. Color Scheme

| 角色 | 色值 | 用途 |
| --- | --- | --- |
| 深海军蓝（主色） | `#0F243E` | 标题分隔线、编号圆、进度条主色、标签／横条底色 |
| 中蓝 | `#24415F` | 深蓝横条内的转变胶囊、柱状图主系列 |
| 钢蓝 | `#4A7EAF` | 业务结构折线柱、图表次系列、第三业务域主题色 |
| 浅钢蓝 | `#AEC3D6` | 图表弱系列、履约次级块 |
| 青绿 | `#10A37F` | 达成／在手正向语义、第二业务域主题色、达成率标注 |
| 琥珀 | `#D5862D` | 占比折线、未达标／待关注标注、第四业务域主题色 |
| 语义红 | `#C00000` | **仅用于**「核心痛点」徽标等明确问题／风险标签，禁止作装饰色 |
| 标题墨色 | `#0F172A` | 页面标题、卡片标题、关键数值 |
| 正文深灰 | `#3F4A5A` / `#1F2937` | 正文、编号措施、决策事项文字 |
| 次级灰 | `#64748B` / `#4D5361` | 副标题、图例、区域标签、标签胶囊文字 |
| 弱化灰 | `#94A3B8` | 坐标轴刻度、目录说明 |
| 页眉灰 | `#9B9B9B` | 页眉域名、密级与页码；页眉品牌为 `#1A1818`，分隔线为 `#8A8A8A` |
| 面板与底块 | `#F4F7FA` / `#F1F5F9` / `#FEF5EB` | 子面板、痛点／决策底块与强调底块 |
| 描边与网格 | `#DCE3EB` / `#E2E8F0` / `#EDF1F6` | 卡片边框、分隔线、图表横向参考线 |
| 背景 | `#FFFFFF` | 母版共享背景 |

## III. Typography

全模板根字体栈采用跨平台双字体回退：`Arial, "Microsoft YaHei", sans-serif`（1 个西文字体 + 1 个中文字体，满足 DrawingML 标准映射与规范检查）。

| 角色 | 字号 | 说明 |
| --- | --- | --- |
| 封面主标题 / 副标题 | 46 / 20 px | 粗体深墨色 / 灰色 |
| 章节编号 / 标题 / 说明 | 110 / 42 / 18 px | 浅蓝灰大编号 / 粗体深墨色 / 灰色 |
| 正文页标题 / 副标题 | 28 / 14 px | 粗体深墨色 / 灰色，位于同一基线（副标题不超过 x = 1036） |
| 卡片标题 | 15–16 px | 粗体，前置深色编号圆（12 px 白字） |
| 子标题 / 关键数值 | 13 / 14 px | 粗体；图表标注 10–11.5 px |
| 正文 / 编号措施 | 12.5–13 px | 清晰单行承载，避免溢出卡片子面板 |
| 标签胶囊 / 图例 | 10.5–11.5 px | 深灰或白字胶囊 |
| 页眉品牌 / 辅助信息 / 页码 | 18 / 12 / 11 px | 品牌粗体 `#1A1818`；其余 `#9B9B9B` 常规 |

## IV. Signature Design Elements

- **母版与版式职责分离**：`aesc_pnl_master` 仅持有全幅 `#FFFFFF` 共享背景；四分区页眉、固定分隔线、右侧 `logo_aesc_cts.png`、卡片框与固定徽标均作为 Layout 原生固定元素平铺在对应页面中。
- **标题区与 Logo 安全间距**：28 px 标题左起 x = 56，同行 14 px 副标题左起 x = 620 且宽度限制在 416 px 内，确保不与 x = 1050 处的 Logo 重叠；y = 82 设 1.2 px 深色通栏底线。
- **四象限网格与示例数据声明**：04a 中的目标、区域柱图与业务结构均为结构化占位可视化示例（通过 `object` proxy 插槽封装），正式使用时需整组替换为经核验的实际业绩数据与口径；其中业务结构图例已规范定位至第三象限卡片右上角（x = 468 / 556）。
- **组织口径规则**：封面 `{{BRAND_LABEL}}` 英文页用 `"ΛESC"`、中文页用 `"远景动力"`，不得中英混写；顶部页眉左区按参考截图固定显示 `"远景动力"`。

## V. Page Roster

全部 8 个页面均挂载于母版 `aesc_pnl_master`（`AESC CTS PNL Review`）：

| File | Layout Key | Picker Name | 版式角色与核心插槽 |
| --- | --- | --- | --- |
| `01_cover.svg` | `aesc_pnl_cover` | AESC PNL · Cover | 白底封面：右侧四象限装饰，左侧品牌标签、主副标题、三色条、汇报人、日期、页码 |
| `02_toc.svg` | `aesc_pnl_toc` | AESC PNL · Agenda | 四行编号目录（01–04 分色），含标题、副标题、4 组条目名称与说明、页码 |
| `03_chapter.svg` | `aesc_pnl_chapter` | AESC PNL · Chapter | 章节过渡页：左侧深蓝竖条、大号章节编号、章节标题、三色条、章节说明、页码 |
| `04_content.svg` | `aesc_pnl_content` | AESC PNL · General Content | 通用内容页：四分区页眉 + 标题区 + 圆角空白内容承载区（`object`）+ 页码 |
| `04a_content_quadrant_dashboard.svg` | `aesc_pnl_quadrant_dashboard` | AESC PNL · Quadrant Dashboard | 经营仪表盘页：2×2 编号卡片（Q1–Q3 `object` 图表代理区 + Q4 三条决策文本区） |
| `04b_content_challenges.svg` | `aesc_pnl_challenges` | AESC PNL · Challenges and Breakthroughs | 挑战与破局页：四大痛点条 + 2×2 痛点／破局路径卡片 + 底部核心转变横条 |
| `04c_content_opportunities.svg` | `aesc_pnl_opportunities` | AESC PNL · Opportunities and Efficiency | 机会与增效页：2×2 分色业务域（每域独立标题、副标题与 A/B 两条子卡片） |
| `05_ending.svg` | `aesc_pnl_ending` | AESC PNL · Closing | 结束页：左侧感谢语、三色短横条与结束寄语，右侧四象限装饰、页码 |

## VI. Assets

| Path | 尺寸与用途 |
| --- | --- |
| `../images/logo_aesc_cts.png` | 340 × 49 px 透明底 `AESC \| CTS GLOBAL SERVICE` 组合 Logo（与备份源字节一致），全部 8 个页面固定于右上角（x = 1050, y = 47, 182 × 26），保持原色与原始纵横比 |

## VII. Placeholder Overrides

完整占位符清单以 frontmatter 中的 `placeholders` 映射为准：

- `{{PAGE_NUM}}`：位于顶部四分区页眉最右侧（所有 8 个页面通用）。
- `{{SUBTITLE}}`：内容页与标题同行，用于数据截止时间、货币单位或统计口径说明。
- **04a**：`{{Q1_TITLE}}`–`{{Q4_TITLE}}` 与 `{{Q1_NOTE}}` 为各象限标题与调整注释；Q4 内固定编号 `"1."` / `"2."` / `"3."` 由版式层承载，插槽仅保留纯净 `{{DECISION_1}}`–`{{DECISION_3}}`。
- **04b**：`{{CHIP_1}}`–`{{CHIP_4}}` 对应顶部痛点摘要；固定序号 `"①"`–`"④"` 与徽标文字「四大痛点」「核心痛点」「破局路径」「核心转变」归属版式固定元素；插槽仅保留 `{{CARD_n_TITLE}}`、`{{CARD_n_TAG}}`、`{{CARD_n_PAIN}}`、`{{CARD_n_PATH_1}}`–`{{CARD_n_PATH_4}}` 与 `{{SHIFT_1}}`–`{{SHIFT_4}}`。
- **04c**：原单行混排的标题与副标题已拆分为独立、互不重叠的 `card-n-title`（`{{CARD_n_TITLE}}`）与 `card-n-subtitle`（`{{CARD_n_SUBTITLE}}`）两个文本插槽，第四域额外支持右上角 `{{CARD_4_TAG}}`。
