---
template_id: aesc_training
display_name: AESC 储能系统培训模板
status: ready
category: scenario
use_cases: 储能项目培训、工程交付培训、运维与服务培训
design_tone: 工业科技、咨询式手册、扁平工程线稿、克制清晰
summary: 面向储能项目、工程与服务人员的工业科技培训模板，采用咨询式信息设计、分层导航与优先生图的设备插图。
keywords: [储能培训, 工程服务, 多层导航, 设备生图, 咨询式信息图]
primary_color: "#007F86"
canvas_format: ppt169
replication_mode: standard
source_template: aesc_ppt
equipment_image_policy: ai_first
visual_fidelity: adapted
image_rendering: vector-illustration
image_palette: cool-corporate
placeholders:
  01_cover: ["{{BRAND_LABEL}}", "{{TITLE}}", "{{SUBTITLE}}", "{{AUTHOR}}", "{{DATE}}"]
  02_toc: ["{{BRAND_LABEL}}", "{{PAGE_NUM}}", "{{TOC_ITEM_1_TITLE}}", "{{TOC_ITEM_1_DESC}}", "{{TOC_ITEM_2_TITLE}}", "{{TOC_ITEM_2_DESC}}", "{{TOC_ITEM_3_TITLE}}", "{{TOC_ITEM_3_DESC}}", "{{TOC_ITEM_4_TITLE}}", "{{TOC_ITEM_4_DESC}}", "{{TOC_ITEM_5_TITLE}}", "{{TOC_ITEM_5_DESC}}", "{{TOC_ITEM_6_TITLE}}", "{{TOC_ITEM_6_DESC}}", "{{TOC_ITEM_7_TITLE}}", "{{TOC_ITEM_7_DESC}}"]
  02_chapter: ["{{CHAPTER_NUM}}", "{{CHAPTER_TITLE}}", "{{CHAPTER_DESC}}", "{{LEARNING_GOAL}}", "{{SECTION_NAME}}"]
  03_content: ["{{PAGE_TITLE}}", "{{KEY_MESSAGE}}", "{{CONTENT_AREA}}", "{{TAKEAWAY}}", "{{SOURCE}}"]
  03a_content_chart_insight: ["{{PAGE_TITLE}}", "{{KEY_MESSAGE}}", "{{INSIGHT}}", "{{EVIDENCE}}", "{{ACTION}}", "{{SOURCE}}"]
  03b_content_comparison: ["{{PAGE_TITLE}}", "{{KEY_MESSAGE}}", "{{BASELINE_LABEL}}", "{{PROPOSED_LABEL}}", "{{BASELINE_EVIDENCE}}", "{{PROPOSED_EVIDENCE}}", "{{COMPARISON_TAKEAWAY}}", "{{SOURCE}}"]
  03c_content_hero_number: ["{{PAGE_TITLE}}", "{{KEY_MESSAGE}}", "{{METRIC_LABEL}}", "{{VALUE}}", "{{UNIT}}", "{{BASELINE}}", "{{IMPLICATION}}", "{{SOURCE}}"]
  03d_content_bridge: ["{{PAGE_TITLE}}", "{{KEY_MESSAGE}}", "{{BRIDGE_TAKEAWAY}}", "{{SOURCE}}"]
  03e_content_table_trend: ["{{PAGE_TITLE}}", "{{KEY_MESSAGE}}", "{{TABLE_NOTE}}", "{{ACTION}}", "{{SOURCE}}"]
  03f_content_timeline: ["{{PAGE_TITLE}}", "{{KEY_MESSAGE}}", "{{CONTENT_AREA}}", "{{DATE_1}}", "{{DATE_2}}", "{{DATE_3}}", "{{DATE_4}}", "{{EVENT_1}}", "{{EVENT_2}}", "{{EVENT_3}}", "{{EVENT_4}}", "{{TAKEAWAY}}", "{{SOURCE}}"]
  03g_content_metrics: ["{{PAGE_TITLE}}", "{{KEY_MESSAGE}}", "{{CONTENT_AREA}}", "{{LABEL_1}}", "{{LABEL_2}}", "{{LABEL_3}}", "{{VALUE_1}}", "{{VALUE_2}}", "{{VALUE_3}}", "{{UNIT_1}}", "{{UNIT_2}}", "{{UNIT_3}}", "{{SCOPE_1}}", "{{SCOPE_2}}", "{{SCOPE_3}}", "{{TAKEAWAY}}", "{{SOURCE}}"]
  03h_content_system: ["{{PAGE_TITLE}}", "{{KEY_MESSAGE}}", "{{CONTENT_AREA}}", "{{TAKEAWAY}}", "{{SOURCE}}"]
  03i_content_summary: ["{{PAGE_TITLE}}", "{{KEY_MESSAGE}}", "{{CONTENT_AREA}}", "{{CHECK}}", "{{ACTION}}", "{{DELIVERABLE}}", "{{REVIEW_QUESTION}}", "{{TAKEAWAY}}", "{{SOURCE}}"]
  04_ending: ["{{THANK_YOU}}", "{{BRAND_LABEL}}", "{{CONTACT_INFO}}", "{{DATE}}"]
---

# AESC 储能系统培训模板设计规范

> 基于 aesc_ppt 的培训分支；按用户确认的简报采用适应性重构，复用原模板的结论—证据—启示结构，更新配色、导航与设备资产。

## I. Template Overview

| 属性 | 规范 |
| --- | --- |
| 模板定位 | 基于 aesc_ppt 的储能培训分支，面向项目、工程交付、运维与服务人员 |
| 视觉范式 | 工业科技 × 咨询式培训手册，专业、可靠、清晰、易学 |
| 主题模式 | 暖白正文，深海军蓝封面及章节页 |
| 内容组织 | 结论式标题、主体信息、工程启示；每层结束设置“对我们意味着什么” |
| 画布 | 16:9，1280 × 720；12 栏网格，安全边距为页面宽度的 5%—6% |
| 参考边界 | 截图用于借鉴导航与培训信息组织；主题与设备仍以储能系统为准 |

## II. Color Scheme

| 角色 | 色值 | 用途 |
| --- | --- | --- |
| 正文背景 | #F7F9FA | 正文页和浅底插图的背景匹配 |
| 深海军蓝 | #102B3A | 封面、章节页背景；浅底标题、设备结构与工程线稿 |
| 正文深灰 | #34454D | 正文、图表标签与页脚说明 |
| 电力青绿 | #007F86 | 核心结论、当前章节、重点连接与局部数据，面积约占页面的 3%—5% |
| 浅青灰 | #DCEBED | 启示模块、轻量分区与次级底色 |
| 冷灰 | #AABBC1 | 辅助线与非重点设备；不用于浅底小字号正文 |
| 琥珀色 | #C98728 | 少量风险、待核验事项提示 |
| 边框灰 | #CFDADD | 1 px 分隔线与卡片边框 |

材质采用平滑色块与细线；卡片原则上无阴影。禁止玻璃拟态、金属纹理、重阴影、霓虹辉光、炫目渐变及装饰性粒子。

## III. Typography

中文采用思源黑体或苹方，英文与数字采用 Inter 或 Roboto；回退字体使用微软雅黑及 Arial。采用非预装字体时，在生成项目前确认字体可用性。

标题半粗，正文常规，关键数字加粗放大。本模板正文基线为 20 px，正文页标题为 32 px，来源说明为 14 px；项目的实际字号由设计锁定文件确定。来源、适用口径、单位及图例保持清晰可读，不得通过持续缩小字号容纳过量内容。

## IV. Signature Design Elements

| 元素 | 规范 |
| --- | --- |
| 分层导航 | 固定在右上角，以简化导航条高亮当前章节；需要时补充当前小节，不将层级关系误画为因果或工序 |
| 结论式标题 | 标题明确本页结论，主体提供对应证据；定性判断与量化结论分清适用边界 |
| 层级启示 | 每层结束设置浅青灰底“对我们意味着什么”，以青绿短竖线标识 |
| 培训动作 | 启示优先写成“需要确认什么—采取什么动作—形成什么交付物”；责任人与验收条件依据资料填写 |
| 版式关系 | 政策演进用水平时间轴，量化指标用并列数字模块，标准对比用双栏，系统与产品用分层流程图 |
| 留白 | 保留约 25%—35% 的留白；减少重复数字、卡片套框与无信息价值的插画 |
| 页脚 | 保留数据来源、版本或日期、适用对象、单位与统计口径，避免只写“内部资料” |

## V. Page Roster

| SVG | 版式与适用内容 |
| --- | --- |
| `01_cover.svg` | 深蓝封面，大标题与局部电气线框，组织、讲师和版本日期分区 |
| `02_toc.svg` | 七行培训地图，章节名称与学习目标对齐；未使用的章节删除，不强制七章 |
| `02_chapter.svg` | 深蓝章节页，章节编号、导入与学习目标，右上角高亮当前层级 |
| `03_content.svg` | 设备讲解与自由内容区：设备生图在左，可编辑结构说明在右，底部一条启示 |
| `03a_content_chart_insight.svg` | 单一主图与结论／证据／行动解释栏，用于量化比较 |
| `03b_content_comparison.svg` | 两栏同维度标准或方案比较；没有演进关系时不画方向箭头 |
| `03c_content_hero_number.svg` | 单一关键参数、独立单位与基线，右侧设备图与适用边界 |
| `03d_content_bridge.svg` | 可加总的因素归因瀑布图，保留起终值与因素口径 |
| `03e_content_table_trend.svg` | 精确查阅表格、独立趋势及待核验提示，避免把缺失值视为零 |
| `03f_content_timeline.svg` | 水平时间轴，日期、政策／标准节点及工程影响；使用实际日期间距 |
| `03g_content_metrics.svg` | 三项并列量化指标，独立显示单位、范围及口径，避免不同指标共享虚假尺度 |
| `03h_content_system.svg` | 设备生图作为节点的分层功能链路，能量与控制连接分别可编辑 |
| `03i_content_summary.svg` | 层级总结：确认事项、执行动作、交付物与理解检查，固定“对我们意味着什么”模块 |
| `04_ending.svg` | 深蓝结束页，回顾／问答与后续联系信息，呼应封面线框 |

样例图表中的数值均标记为“演示数据”，不是 AESC 产品参数或业务事实。正式使用时替换数据、标题、单位、时间、来源和适用口径；不得直接保留样例结论。

## VI. Assets

### 6.1 储能设备优先生图

**强制策略：涉及储能系统领域的各类设备，应尽可能优先使用生图模型生成设备插图。** 需要设备外观、构成或场景表达时，默认进入 AI 生图路径，不将通用图标、手工拼接矩形或现成照片作为默认替代方案。

适用范围包括但不限于电芯、模组、电池包、电池簇、电池架、储能柜、储能集装箱、PCS、BMS、EMS、直流汇流设备、变压器、开关柜、配电柜、保护与计量设备、液冷及温控设备、消防设备、监测装置，以及与储能项目直接相关的电网和负载设备。

设备插图用于帮助学员识别设备、理解功能与系统位置。根据教学目标生成单体设备、成套设备、局部结构或场景组合；不为增加装饰而在每页强制放置设备图。

### 6.2 生图风格与交付

| 项目 | 规范 |
| --- | --- |
| 渲染 | 统一采用 2D 扁平矢量风格与工程线稿，保持线条粗细、转角、视角和细节密度一致 |
| 配色 | 深海军蓝描绘设备和结构，青绿标记局部重点，浅青灰与冷灰承载背景及非重点部件 |
| 视角 | 同类设备复用统一的正视图或侧视图，避免混用透视、等距和写实视角 |
| 背景 | 优先透明背景；不支持透明时匹配目标页面底色，禁止白边、杂乱背景和设备拼贴 |
| 清晰度 | 按最终展示尺寸选择 2K／4K 等可用分辨率；检查实际输出尺寸与放大效果，避免低清图片拉伸 |
| 文字 | 默认 text_policy: none；设备名称、编号、参数、图例及说明由可编辑文本叠加 |
| 复用 | 同一项目的同类设备优先复用已核验资产；需要变体时以已确认参考图保持系列一致性 |

生图输出是位图资产，可呈现矢量插画风格；不得将其宣称为真实矢量或逐对象可编辑图形。

### 6.3 工程准确性与表达边界

- 生图前依据项目资料确定设备类型、主要结构、安装方式与功能边界；具有参考图时优先采用参考图约束生成。
- 不臆造接口、端子、接线、数量比例、额定参数、认证标志或品牌标识。缺少可靠依据时使用通用示意并标注“设备示意，以项目资料为准”。
- 生成后核对设备结构是否合理、关键部件是否缺失或重复、不同设备是否被错误混合；有误则修改提示词或参考图后重生成。
- 系统拓扑、单线图、能量路径、控制信号、保护关系、接口位置与连接方向必须依据工程资料，用可编辑 SVG／PPT 元素表达；设备生图作为其中的视觉节点。
- 涉及具体型号、尺寸、安装接线、检修步骤或安全操作时，以已核验的厂家资料、批准图纸及项目文件为准；无法准确复现时保留原始工程资料作为依据。

### 6.4 生图流程接入

项目策划时，将适用的设备插图在图片资源清单中默认标记为 Acquire Via: ai，并在设计锁定文件中保留本模板的设备优先生图策略、统一渲染和配色要求。

所有设备生图任务写入项目 images/image_prompts.json，即使只有一张图也使用清单模式；执行方式与状态维护遵循 [Image_Generator](../../../references/image-generator.md)。

提示词应明确设备名称、教学用途、已知结构、视角、页面背景、配色、输出比例、分辨率及无文字要求。设备工程约束与参考素材应随任务保留，便于核验和后续复用。

仅在用户指定必须使用原图、精确型号或认证资料不可由生图替代、资产必须逐对象编辑，或生图能力不可用时，采用已核验的原始素材或工程矢量图，并记录采用该方式的原因。生图失败时保留任务与提示词，按图片工作流降级，不将未生成资产标记为已完成。

### 6.5 已打包设备资产

| 文件 | 实际尺寸 | 用途与状态 |
| --- | --- | --- |
| `equipment_battery_cabinet.png` | 1254 × 1254 | 生图已完成，通用储能柜外观，复用于设备讲解和系统节点 |
| `equipment_pcs.png` | 1254 × 1254 | 生图已完成，通用 PCS 外观，复用于关键参数和系统节点 |
| `equipment_transformer.png` | 1254 × 1254 | 生图已完成，通用变压器外观，复用于并网功能链路 |

设备图由项目配置的生图后端生成，并经模板五色色板归一化，去除平滑渐变与背景色差。源生图保留在 images/originals/；提示词、生成状态与提示词侧记保留在 images/image_prompts.json 和 images/image_prompts.md。实际返回尺寸为 1254 × 1254，按实际像素记录，不宣称其为 2K 输出。

根目录 PNG 是正式模板资产；项目复用时与页面 SVG、design_spec.md 一起复制。保留高分辨率供更大版式使用，质量检查中“图片大于展示尺寸”的体积建议为有意保留。所有设备仅为通用示意，不代表具体型号、认证或厂家批准图纸。

## VII. Placeholder Overrides

占位符契约以 frontmatter 的 placeholders 为准；所有 {{...}} 字段在正式项目中替换为已核验内容。章节页新增 LEARNING_GOAL，关键参数页将 UNIT 单独留出，避免单位和数值混为一体。CONTENT_AREA 表示可自由替换的主内容区域，其余非占位的说明文字均为示例教学内容。

正文页的 BRAND_LABEL、SECTION_NAME、PAGE_NUM 分别表示组织、当前章节及页码。右上角七段导航为可编辑的示例章节，正文多数版式默认第三段高亮，时间轴和并列指标页分别示例高亮第一、第二段；复用时根据实际目录修改标签、删除多余项并移动高亮，不把七段固定为业务结构。

设备图片与可编辑的名称、参数、连接关系分层组织，便于替换设备资产而不重绘整页。每项定量内容直接保留单位、基线与适用范围；不从区间端点随意推导倍数，不将趋势判断混同当前实测值。
