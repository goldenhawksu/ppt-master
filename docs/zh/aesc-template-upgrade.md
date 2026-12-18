# AESC 基础模板新版转换与注册

## 1. 结果与授权

用户于 2026-10-25 确认转换简报，并授权代理完成原型复核，验证通过后直接注册。
本次已完成转换与正式注册，模板名保持 **`aesc_ppt`**，类型调整为符合品牌语义的 Deck。

| 项目 | 当前状态 |
| --- | --- |
| 新版根目录 | `skills/ppt-master/templates/decks/aesc_ppt/` |
| 主规范 | 新版根目录下的 `templates/design_spec.md` |
| 新版索引 | `skills/ppt-master/templates/decks/decks_index.json` 中的 `aesc_ppt` |
| 旧版索引 | `skills/ppt-master/templates/layouts/layouts_index.json` 中的同名条目已退役 |
| 旧版源材料 | `skills/ppt-master/templates/layouts/aesc_ppt/` 保留，SVG 与原图没有原地修改 |
| 数据洞察版 | `aesc_ppt_data_viz` 保持独立，既有注册条目和工作区未改变 |

原名称不变不等于原路径不变。旧版目录留作来源与历史兼容证据，不再作为新版生成工作区。
既有项目不会被自动改写；新任务应选择注册后的 Deck，或显式提供新版完整根路径。

## 2. 页面与保留内容

新系统采用 1280×720 画布、一个 AESC Master、五个 Layout 和 33 个可编辑文本/内容占位符。
五个原型均为新建的完整 SVG，不是向旧文件补写 Master/Layout 字段。

| 原型 | 角色与主要槽位 |
| --- | --- |
| `01_cover.svg` | 封面：品牌、标题、副标题、汇报人、日期，共 5 槽 |
| `02_toc.svg` | 目录：品牌、页码、目录标题、五组章节标题/说明，共 13 槽 |
| `03_chapter.svg` | 章节：品牌、页码、编号、标题、说明，共 5 槽 |
| `04_content.svg` | 正文：品牌、页码、结论标题、关键信息、证据内容区、来源，共 6 槽 |
| `05_ending.svg` | 结束：致谢、品牌、联系方式、日期，共 4 槽 |

保留原版的蓝灰品牌体系、双语字体栈、四区页眉、五项目录、章节长竖线和灵活正文区。
封面图与结束图均为原件字节复制。**封面不加遮罩、渐变、滤镜或局部压暗**，
只保留原有展示区域与居中等比铺放，不对图片本身进行处理。

原型复核中的调整：

- 去掉旧封面的压暗渐变，落实用户已确认的不加工原图要求。
- 把正文示意占位文字改为左上开始的完整内容槽，不把居中的设计指南当作正式内容。
- 移除正文重复页码，只保留页眉页码。
- PowerPoint 首次测量发现右对齐页码有 2.75 磅外溢；恢复原版 x = 1200 的居中位置后复测，无文字越界。

这些是五类基础原型，不规定未来报告页数和章节。旧规范中的六章汇报示例仅作场景参考，
不转成每次生成必须包含的章节。没有复制数据洞察版的十页原型，也没有捏造演示业务数据。

## 3. 图表与规则接入

基础版保留图表优先的证据表达入口、语义红和 ThinkCell 风格甘特图偏好。
新规范第 VIII 节指向 `aesc_ppt_data_viz` 规范第 VIII 节这一唯一 AESC 图表适配规则位置，
由该位置按需加载仓库内的 data-viz-grammar。不会复制成第二套容易漂移的规则。

提示词审计清单新增独立可选加载集 `stage.generate.template.aesc`，记录基础规范及必要引用。
它只用于审计，不是运行时加载器；实际加载由选中模板后的规范入口触发，没有增加全局常驻上下文。

基础原型没有示例图表载荷。真实数据页仍须按实际论点选择图表，执行补充审计、Verify Charts
和最终 SVG 门禁。不得把“模板五页通过”理解为未来业务数据与图表已经通过验证。

## 4. 验证记录（2026-10-25）

| 项目 | 实测结果 |
| --- | --- |
| SVG 模板门禁 | 5/5 通过，0 错误、0 警告，无重复 Layout 警告 |
| 原型与规范 | 五个 SVG 与主规范第 V 节一一对应 |
| 槽位复核 | 33 个载体基线均在允许范围；Latin/CJK 容量报告已生成 |
| 字体 | 33 槽保留 Arial 与 Microsoft YaHei 字体栈；中文解析使用 Microsoft YaHei |
| 编译结构 | 5 Slides、1 Master、5 Layouts、1 Theme、33 个全框占位符；注册关系与框架匹配通过 |
| ZIP/XML | 包完整性及全部 XML/关系文件解析通过 |
| 原图一致性 | 两张新图片与旧原图及 PPTX 嵌入图片字节分别相同 |
| 原材料与增强版保护 | 对转换前快照中的 20 个源文件逐一核对 SHA-256，均未改变 |
| PowerPoint | 本机只读打开 5 页成功，导出 5 张 1280×720 PNG |
| 文字边界 | 对预览中的 33 个文字对象测量；以 1.5 磅容差检查，最终 0 处越界 |
| 文件可读性 | 导出文件含继承的 `BUILTIN\Users:(RX)` 权限 |
| 正式注册 | 注册器成功；回读确认 Deck 中存在 `aesc_ppt`、Layout 中不再存在同名旧条目 |
| 其他库条目 | 与转换前快照比对，其他 Layout/Deck 条目及 `aesc_ppt_data_viz` 条目保持不变 |

本次复核方式为用户授权的代理复核：检查原型角色、槽位、容量、字体及原生渲染结果，
不声称已进行人工逐像素视觉审阅。文字测量针对预览样本，不能保证任意未来文案都不越界。
精确提示词预算审计仍受环境缺少 `tiktoken` 限制，未声称已通过该项。

## 5. 交付与使用

以下相对路径均位于新版根目录：

- `exports/aesc_ppt_template_preview.pptx`：可编辑的五页原型预览。
- `exports/aesc_ppt_contact_sheet.jpg`：五页总览。
- `exports/preview/`：PowerPoint 渲染的逐页 PNG。
- `exports/slot_capacity_report.json`：33 槽容量与基线报告。
- `exports/powerpoint_review.json`：原生文字边界测量记录。
- `exports/verification_report.json`：汇总验证与授权复核记录。

这些导出目录是本地审阅证据，不纳入 Git，也不参与模板应用。
以后可以提出：“使用 aesc_ppt 模板制作 PPT，优先用图表表达数据洞察。”
需要更多预制数据版式时，独立选择 `aesc_ppt_data_viz`，两者不会互相冒名替代。

## 6. v7.3.0 合并升级补充说明（2026-12-18）

在 `feat/upstream-v7.3.0-aesc` 分支基于上游 `v7.3.0` 重构后，全部 AESC 品牌与场景模板已按新版结构化 Deck 契约完成统一迁移与注册（`skills/ppt-master/templates/decks/decks_index.json`）：

- `aesc_ppt`：合并 2026-11-03 的 10 页企业报告原型与本仓库的数据可视化扩展指针（`templates/design_spec.md` §IX），替代早期 5 页试点版本，并完成 `icon_sync.py` 图标同步。
- `aesc_ppt_data_viz`（10 页）、`aesc_pnl`（8 页）、`aesc_project`（10 页）、`aesc_training`（14 页双母版）：均已按 v7.3.0 `--template-mode --canonical-authoring` 与 `template_preview_pptx.py` 验证并注册为内建 Deck。

## 7. 5 合 2 综合模板统合（2026-12-18）

经审查并对齐 CTS 部门 PPT 规范后，已将上述 5 套旧 `aesc_*` Deck 统合并重构为 2 套结构化综合 Deck：

- **`aesc_report`**（`skills/ppt-master/templates/decks/aesc_report/`，13 页）：整合 `aesc_ppt` + `aesc_ppt_data_viz` + `aesc_pnl`，沿用公司摄影封面/封底与四分区保密页眉（仅 R1 CTS 经营复盘场景叠加 `logo_aesc_cts.png`），支持 R1–R4 四类汇报场景选择与原生 Chart/Table JSON。
- **`aesc_share`**（`skills/ppt-master/templates/decks/aesc_share/`，14 页）：整合 `CTS_课件模板_黑白灰金_交互版V1` + `aesc_project` + `aesc_training`，采用黑白灰金视觉、底部交互导航条、强制甘特图进度规则与 AI 工业图形「剥洋葱」三级放大链路（`04c` → `04b`/`04d` → `04i` + `← Back`）。
- 原 5 套旧 Deck 已从 `decks_index.json` 与活跃目录移除，历史内容可通过 `backup/pre-upstream-merge-20261218` 分支或 Git 历史追溯。

