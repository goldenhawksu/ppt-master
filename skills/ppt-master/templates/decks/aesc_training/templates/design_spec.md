---
deck_id: aesc_training
kind: deck
category: scenario
summary: 面向储能项目、工程交付与运维服务人员的工业科技培训模板，采用双母版分层导航、结论—证据—启示结构与优先生图的通用设备插图。
keywords: [AESC, 储能培训, 工程服务, 分层导航, 设备生图, 咨询式信息图]
primary_color: "#007F86"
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
  01_cover: ["{{BRAND_LABEL}}", "{{TITLE}}", "{{SUBTITLE}}", "{{AUTHOR}}", "{{DATE}}"]
  02_toc: ["{{BRAND_LABEL}}", "{{TOC_ITEM_1_TITLE}}", "{{TOC_ITEM_1_DESC}}", "{{TOC_ITEM_2_TITLE}}", "{{TOC_ITEM_2_DESC}}", "{{TOC_ITEM_3_TITLE}}", "{{TOC_ITEM_3_DESC}}", "{{TOC_ITEM_4_TITLE}}", "{{TOC_ITEM_4_DESC}}", "{{TOC_ITEM_5_TITLE}}", "{{TOC_ITEM_5_DESC}}", "{{TOC_ITEM_6_TITLE}}", "{{TOC_ITEM_6_DESC}}", "{{TOC_ITEM_7_TITLE}}", "{{TOC_ITEM_7_DESC}}", "{{PAGE_NUM}}"]
  03_chapter: ["{{BRAND_LABEL}}", "{{SECTION_NAME}}", "{{CHAPTER_NUM}}", "{{CHAPTER_TITLE}}", "{{CHAPTER_DESC}}", "{{LEARNING_GOAL}}", "{{PAGE_NUM}}"]
  04_content: ["{{BRAND_LABEL}}", "{{SECTION_NAME}}", "{{PAGE_TITLE}}", "{{KEY_MESSAGE}}", "{{CONTENT_AREA}}", "{{TAKEAWAY}}", "{{SOURCE}}", "{{PAGE_NUM}}"]
  04a_content_chart_insight: ["{{BRAND_LABEL}}", "{{SECTION_NAME}}", "{{PAGE_TITLE}}", "{{KEY_MESSAGE}}", "{{INSIGHT}}", "{{EVIDENCE}}", "{{ACTION}}", "{{SOURCE}}", "{{PAGE_NUM}}"]
  04b_content_comparison: ["{{BRAND_LABEL}}", "{{SECTION_NAME}}", "{{PAGE_TITLE}}", "{{KEY_MESSAGE}}", "{{BASELINE_LABEL}}", "{{PROPOSED_LABEL}}", "{{BASELINE_EVIDENCE}}", "{{PROPOSED_EVIDENCE}}", "{{COMPARISON_TAKEAWAY}}", "{{SOURCE}}", "{{PAGE_NUM}}"]
  04c_content_hero_number: ["{{BRAND_LABEL}}", "{{SECTION_NAME}}", "{{PAGE_TITLE}}", "{{KEY_MESSAGE}}", "{{METRIC_LABEL}}", "{{VALUE}}", "{{UNIT}}", "{{BASELINE}}", "{{IMPLICATION}}", "{{SOURCE}}", "{{PAGE_NUM}}"]
  04d_content_bridge: ["{{BRAND_LABEL}}", "{{SECTION_NAME}}", "{{PAGE_TITLE}}", "{{KEY_MESSAGE}}", "{{BRIDGE_TAKEAWAY}}", "{{SOURCE}}", "{{PAGE_NUM}}"]
  04e_content_table_trend: ["{{BRAND_LABEL}}", "{{SECTION_NAME}}", "{{PAGE_TITLE}}", "{{KEY_MESSAGE}}", "{{TABLE_NOTE}}", "{{ACTION}}", "{{SOURCE}}", "{{PAGE_NUM}}"]
  04f_content_timeline: ["{{BRAND_LABEL}}", "{{SECTION_NAME}}", "{{PAGE_TITLE}}", "{{KEY_MESSAGE}}", "{{CONTENT_AREA}}", "{{DATE_1}}", "{{EVENT_1}}", "{{DATE_2}}", "{{EVENT_2}}", "{{DATE_3}}", "{{EVENT_3}}", "{{DATE_4}}", "{{EVENT_4}}", "{{TAKEAWAY}}", "{{SOURCE}}", "{{PAGE_NUM}}"]
  04g_content_metrics: ["{{BRAND_LABEL}}", "{{SECTION_NAME}}", "{{PAGE_TITLE}}", "{{KEY_MESSAGE}}", "{{CONTENT_AREA}}", "{{LABEL_1}}", "{{VALUE_1}}", "{{UNIT_1}}", "{{SCOPE_1}}", "{{LABEL_2}}", "{{VALUE_2}}", "{{UNIT_2}}", "{{SCOPE_2}}", "{{LABEL_3}}", "{{VALUE_3}}", "{{UNIT_3}}", "{{SCOPE_3}}", "{{TAKEAWAY}}", "{{SOURCE}}", "{{PAGE_NUM}}"]
  04h_content_system: ["{{BRAND_LABEL}}", "{{SECTION_NAME}}", "{{PAGE_TITLE}}", "{{KEY_MESSAGE}}", "{{CONTENT_AREA}}", "{{TAKEAWAY}}", "{{SOURCE}}", "{{PAGE_NUM}}"]
  04i_content_summary: ["{{BRAND_LABEL}}", "{{SECTION_NAME}}", "{{PAGE_TITLE}}", "{{KEY_MESSAGE}}", "{{CONTENT_AREA}}", "{{CHECK}}", "{{ACTION}}", "{{DELIVERABLE}}", "{{REVIEW_QUESTION}}", "{{TAKEAWAY}}", "{{SOURCE}}", "{{PAGE_NUM}}"]
  05_ending: ["{{BRAND_LABEL}}", "{{THANK_YOU}}", "{{CONTACT_INFO}}", "{{DATE}}"]
---

# AESC 储能系统培训模板设计规范

> 基于工业科技培训手册风格重构的 v7.3.0 结构化 Deck 工作区；采用深海军蓝与暖白双母版设计，贯穿七段式分层导航、结论—证据—启示结构和通用储能设备插图。

## I. Template Overview

| 属性 | 规范 |
| --- | --- |
| 模板定位 | 面向储能项目、工程交付与运维服务团队的系统培训专用场景模板 |
| 视觉范式 | 工业科技 × 咨询式培训手册；平滑色块、细线框与明确留白，无重阴影或炫目装饰 |
| 主题与双母版 | 深色母版 `aesc_training_dark_master`（`#102B3A`，用于封面／章节／结束页）与浅色母版 `aesc_training_light_master`（`#F7F9FA`，用于目录与全部正文页） |
| 内容组织 | 结论式标题、主体证据／设备讲解、底部浅青灰“工程／行动／系统启示”模块 |
| 画布规格 | 1280 × 720（`ppt169`）；12 栏网格，左右安全边距 72 px |

## II. Color Scheme

| 角色 | 色值 | 用途 |
| --- | --- | --- |
| 正文背景 | `#F7F9FA` | 浅色母版正文页与浅底设备插图背景匹配 |
| 深海军蓝 | `#102B3A` | 深色母版封面／章节／结束页背景；浅底标题、设备结构与工程线稿 |
| 正文深灰 | `#34454D` | 正文、图表标签、指标单位与页脚说明 |
| 电力青绿 | `#007F86` | 核心结论、导航高亮块、重点连接与关键数值 |
| 浅青灰 | `#DCEBED` | 启示模块、表头、EMS／并网节点功能块底色 |
| 冷灰 | `#AABBC1` | 辅助线、次要对比柱与深底弱化辅助文字 |
| 琥珀色 | `#C98728` | 待核验口径与少量风险提示 |
| 边框灰 | `#CFDADD` | 1 px 分隔线与功能框边框 |

材质采用平滑色块与 1–3 px 细线，禁止玻璃拟态、重阴影、霓虹辉光或装饰性渐变。

## III. Typography

全模板根字体栈固定为跨平台双字体回退：`Arial, "Microsoft YaHei", sans-serif`（1 个西文字体 + 1 个中文字体，满足规范 DrawingML 映射；如目标演示环境确认已安装 `Inter` 与思源黑体，可在生成项目阶段显式指定）。

| 角色 | 字号 | 说明 |
| --- | --- | --- |
| 封面／结束主标题 | 54 px | 半粗浅白 `#F7F9FA` |
| 章节编号 / 标题 | 72 / 46 px | 浅青灰编号 + 半粗浅白标题 |
| 正文页标题 / 核心结论 | 32 / 20 px | 32 px 半粗标题 + 20 px 深灰关键启示 |
| 关键参数 / 并列大数字 | 80 / 52 px | 电力青绿或深海军蓝加粗放大，单位与口径单独成行 |
| 正文／表头／启示 | 18–24 px | 半粗小标题 + 常规说明正文 |
| 页眉导航与页脚来源 | 14–16 px | 七段导航与页脚来源／页码 |

## IV. Signature Design Elements

- **双母版主题切换**：深色母版持有 `#102B3A` 全幅背景，浅色母版持有 `#F7F9FA` 全幅背景；七段式导航条（`1 政策` … `7 服务`）、装饰电气线框、标题竖条和浅青灰启示横幅均作为 Layout 原生元素平铺。
- **分层高亮导航**：正文大多数版式默认高亮第 3 段 `"3 系统"`，04f 高亮第 1 段 `"1 政策"`，04g 高亮第 2 段 `"2 需求"`；复用时可按实际章节修改标签、调整高亮位置。
- **每层行动闭环**：底层总结页 04i 采用「01 需要确认什么 — 02 采取什么动作 — 03 形成什么交付物」三栏加上理解检查，固定配合「对我们意味着什么」横幅。
- **示例数据声明**：04a、04d、04e 中的数值均为 `"演示数据"`，04f、04g、04h 中的时间轴、量纲和电气示意均为结构化占位样例；正式交付前需全部替换为已核验的工程资料与项目口径。

## V. Page Roster

全部 14 个页面分别挂载于 `aesc_training_dark_master` 与 `aesc_training_light_master`：

| File | Master | Layout Key | Picker Name | 版式角色与核心插槽 |
| --- | --- | --- | --- | --- |
| `01_cover.svg` | Dark | `aesc_training_cover` | AESC Training · Cover | 深蓝封面：七段导航示例、电气线框、品牌、主副标题、讲师、日期 |
| `02_toc.svg` | Light | `aesc_training_toc` | AESC Training · Map | 七行培训地图（章节主题与本层学习目标对齐）与页码 |
| `03_chapter.svg` | Dark | `aesc_training_chapter` | AESC Training · Chapter | 深蓝章节页：章节编号、标题、导语、学习目标与高亮导航 |
| `04_content.svg` | Light | `aesc_training_content` | AESC Training · Equipment Briefing | 通用设备讲解页：左侧通用储能柜插图 + 右侧结构说明占位区 |
| `04a_content_chart_insight.svg` | Light | `aesc_training_chart_insight` | AESC Training · Chart and Insight | 单一主图（`object` 代理）+ 结论／证据／行动右侧解释栏 |
| `04b_content_comparison.svg` | Light | `aesc_training_comparison` | AESC Training · Comparison | 同维度双栏比较（基线 vs 方案）与底部比较启示 |
| `04c_content_hero_number.svg` | Light | `aesc_training_hero_number` | AESC Training · Hero Parameter | 80 px 核心参数（独立单位／基线）+ 右侧 PCS 设备图 |
| `04d_content_bridge.svg` | Light | `aesc_training_bridge` | AESC Training · Attribution Bridge | 因素归因瀑布图（`object` 代理）+ 归因启示 |
| `04e_content_table_trend.svg` | Light | `aesc_training_table_trend` | AESC Training · Table and Trend | 左侧对照表（`object` 代理）+ 口径备注 + 右侧独立演示序列（`object` 代理） |
| `04f_content_timeline.svg` | Light | `aesc_training_timeline` | AESC Training · Timeline | 水平时间轴（高亮 `"1 政策"`），4 组日期与节点事件 |
| `04g_content_metrics.svg` | Light | `aesc_training_metrics` | AESC Training · Parallel Metrics | 三项量纲独立并列指标（高亮 `"2 需求"`），每项拆分标签／数值／单位／范围 |
| `04h_content_system.svg` | Light | `aesc_training_system` | AESC Training · System Architecture | 可编辑分层系统架构（`object` 代理：EMS + 三台设备图 + DC/AC 双向箭头） |
| `04i_content_summary.svg` | Light | `aesc_training_summary` | AESC Training · Layer Summary | 三栏学习总结（确认／动作／交付物）+ 理解检查 + 「对我们意味着什么」 |
| `05_ending.svg` | Dark | `aesc_training_ending` | AESC Training · Closing | 深蓝结束页：电气线框呼应封面，感谢语、联系方式与日期 |

## VI. Assets

### 6.1 储能设备优先生图策略

涉及储能系统（电芯、模组、储能柜／集装箱、PCS、BMS、EMS、变压器、液冷／消防等）且需设备外观或系统节点表达时，默认优先采用配置好的 AI 生图后端按统一五色浅底扁平工程线稿风格生成，不臆造接线端子、额定参数或认证标识，并在项目中通过 `images/image_prompts.json` 记录约束；系统拓扑与能量／控制连线保持可编辑 SVG／PPT 元素。

### 6.2 已打包设备资产

| Path | 实际尺寸 | 用途与来源 |
| --- | --- | --- |
| `../images/equipment_battery_cabinet.png` | 1254 × 1254（11,958 字节） | 通用储能柜外观示意，复用于 04 与 04h（自备份源字节一致提取） |
| `../images/equipment_pcs.png` | 1254 × 1254（11,838 字节） | 通用 PCS 外观示意，复用于 04c 与 04h（自备份源字节一致提取） |
| `../images/equipment_transformer.png` | 1254 × 1254（15,533 字节） | 通用变压器外观示意，复用于 04h 并网链路（自备份源字节一致提取） |

原备份中的 `images/originals/` 与 `images/image_prompts.*` 属于历史生图溯源副件，未打入可复用 v7 模板工作区，继续完整保留在 `backup/pre-upstream-merge-20261218` 分支。根目录三张高分辨率 PNG 保留原始像素尺寸，供放大版式复用。

## VII. Placeholder Overrides

完整占位符映射以 frontmatter 中的 `placeholders` 为准：

- `{{BRAND_LABEL}}` 与 `{{SECTION_NAME}}` 置于各内容页页眉左右两侧；`{{LEARNING_GOAL}}` 为章节页底部的本层学习目标。
- 关键参数页（04c）与并列指标页（04g）将数值（`{{VALUE}}` / `{{VALUE_n}}`）与单位（`{{UNIT}}` / `{{UNIT_n}}`）、口径（`{{BASELINE}}` / `{{SCOPE_n}}`）拆分为独立插槽，避免单位与数值混排。
- `04i` 底部高亮栏的起始位置向右对齐至 x = 352，给左侧固定标题「对我们意味着什么」预留充足宽度。
