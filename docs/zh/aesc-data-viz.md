# AESC 数据洞察图表增强

## 1. 方案与当前状态

采用“独立原包引用 + AESC 按需加载 + 新结构模板 + 补充审计”的方案，
不覆盖整套运行时，不依赖个人 Hermes 安装路径，不改变其他模板。
“尽可能多使用图表”是逐个量化论点评估证据表达，不是设置图表数量配额。

| 方案 | 取舍 |
| --- | --- |
| 只修改提示语 | 成本低，但缺少结构化原型和可执行检查 |
| 覆盖安装说明中的整包 | 当前没有该整包，且覆盖现行运行时风险高 |
| 本次实施 | 保留原有机制，新建兼容工作区；规则、资产和验证证据可追溯 |

用户已于 2026-10-25 同意新建 `aesc_ppt_data_viz`，创建简报已确认。
**用户已确认完成正式注册；2026-10-25 已写入 Deck 模板库索引。**
旧 `aesc_ppt` 的 SVG、两张原始图片、历史项目和原有用户规范改动均未覆盖。
旧规范保留指向新规则的入口，不把旧平铺材料伪装成结构化模板。

## 2. 工作区与原型

工作区根：`skills/ppt-master/templates/decks/aesc_ppt_data_viz/`。
主规范：`templates/design_spec.md`；第 VIII 节是 AESC 图表适配规则的唯一维护位置。
画布 1280×720，单 AESC Master，白色正文、照片封面和深色照片结束页。
面向 CTS、质量、成本、售后物流及海外业务管理汇报，支持现场讲述和会后阅读。

| 原型 | 用途与主要内容槽 |
| --- | --- |
| `01_cover.svg` | 封面：标题、副标题、汇报人、日期 |
| `02_toc.svg` | 目录：标题、四组章节标题与说明 |
| `03_chapter.svg` | 章节：编号、标题、副标题 |
| `04_content.svg` | 通用正文：结论标题、关键信息、可编辑内容区 |
| `04a_chart_insight.svg` | 图表洞察：原生排名条形图、结论、证据、行动 |
| `04b_comparison_swing.svg` | 前后对比：基线/方案内容区、比较结论 |
| `04c_hero_number.svg` | 核心指标：大数、基线、含义、原生趋势图 |
| `04d_bridge_waterfall.svg` | 归因桥：原生瀑布图、归因结论 |
| `04e_table_with_trend.svg` | 明细趋势：原生表格、原生折线图、说明、行动 |
| `05_ending.svg` | 结束：致谢、联系信息、日期 |

图表中的数值和期间均为演示数据，不是 AESC 业务事实。原型不是未来报告的固定页数或必选章节。
支持的图表优先使用原生 PowerPoint 图表及嵌入数据；超出原生接口的图种使用可编辑矢量。
类型化图表/表格槽保持原类型，不能为容纳自定义图形而悄悄改成普通对象槽。

## 3. 图表能力与检查

- 独立 ZIP 的五个文件保存于 `skills/ppt-master/references/data-viz-grammar/`，保留作者、许可和版本。
- 仅规范化换行，逐个与 ZIP 原文核对；原包哈希和来源见脚本文档第 4 节。
- 当前真实图表目录有 **33 个键**，不宣称装入了安装说明中的 95 图表整包。
- Default 规划/执行与 Quick 活动上下文均在选中模板后按需加载，不加入所有任务常驻上下文。
- 优先结论驱动的证据图表；缺失值不自动补零，红色仅表达风险，不把成本降低机械标红。
- `check_aesc_viz.py` 补查意图、目录键、可见结论/来源及可编辑图元；原有 Verify Charts、原生载荷和最终 SVG 门禁仍需执行。

审计命令（替换项目绝对路径）：

```powershell
& 'C:\github-repo\ppt-master\.venv\Scripts\python.exe' 'C:\github-repo\ppt-master\skills\ppt-master\scripts\check_aesc_viz.py' '<项目绝对路径>' --require-charts --json
```

此检查只读，**不是导出器自动强制门禁**，也不证明事实真实性、图种适配、几何正确或全量可视化覆盖率。
规范原型故意保留占位符，不能拿它们冒充已经填完的证据页；应审计实际填充的页面。

## 4. 验证记录（2026-10-25）

| 检查 | 实测结果 |
| --- | --- |
| 新模板门禁 | 10/10 页通过，0 错误、0 警告，含结构一致性与规范化创作检查 |
| 槽位 | 68 个占位符通过导出框架核验；63 个文本槽基线位于各自允许范围 |
| 正式注册 | `register_template.py aesc_ppt_data_viz --kind deck` 成功；已回读确认索引条目 |
| 预览导出 | 10 Slides、1 Master、10 Layouts；主题、注册关系和占位符全框匹配通过 |
| 原生数据对象 | 3 个普通图表、1 个 ChartEx 瀑布图、4 个嵌入工作簿、1 个原生表格 |
| 包结构 | ZIP 完整性及全部 XML/关系文件解析通过 |
| 瀑布归因 | 演示值闭合：120 − 18 − 12 + 6 = 96 |
| 图表数值一致性 | 4 个图表的 SVG JSON、PPTX 图表缓存和嵌入工作簿数值三方一致 |
| 新原型审计副本 | 4 页、4 图表，填充演示结论和来源后 0 错误、0 警告；原型文件不改 |
| 回归测试 | `tests.test_check_aesc_viz`：20 项通过，覆盖九类意图及缺来源等反例 |
| 旧真实页面正反例 | 加审计属性的单页副本通过；移除来源文本 ID 后如期拒绝；未重新认证历史数据 |
| 品牌图片 | 新旧封面与结束图片 SHA-256 分别相同，字节保留 |
| PowerPoint | 本机只读打开 10 页成功，并导出 10 张 1280×720 PNG；没有保存或修改预览 |
| Windows ACL | PPTX 含继承的 `BUILTIN\Users:(RX)`，可供桌面用户读取 |
| 精确提示词预算 | 未完成：环境缺 `tiktoken`；不宣称提示词预算通过 |
| 原型审阅 | 用户反馈后已删除封面压暗遮罩；用户于 2026-10-25 明确要求完成正式注册 |

本轮在项目虚拟环境补装 `PyYAML 6.0.3`，用于注册预检。首次因 SOCKS 依赖缺失失败，
经授权仅对重试命令绕过代理；未修改 `.env` 或持久代理配置。

## 5. 审阅材料与后续使用

以下路径均相对于新工作区根目录：

- `exports/aesc_ppt_data_viz_template_preview.pptx`：可编辑的 10 页审阅稿。
- `exports/aesc_ppt_data_viz_contact_sheet.jpg`：10 页总览。
- `exports/preview/`：PowerPoint 实际渲染的逐页 PNG。
- `exports/verification_report.json`：结构、图片哈希、槽位与审计结果。

`exports/` 是本地审阅证据，不参与模板应用，也不纳入 Git。
已正式注册到 `skills/ppt-master/templates/decks/decks_index.json`，可通过 Deck 模板库发现。
Generate 仍按原流程确认使用模板，不自动替用户选择。
后续建议表述：“使用 AESC 数据洞察模板 aesc_ppt_data_viz，优先用图表表达量化论点。”
基础版 `aesc_ppt` 已合并升级并注册为十页企业报告模板（见 `aesc-template-upgrade.md`）。
两者保留独立条目；旧版同名 Layout 索引已退役，不把基础版静默替换成十页数据洞察版。

后续真实项目仍需用真实来源填充并执行图表审计、Verify Charts、最终 SVG 检查和原生导出验证。
本轮验证的是模板与演示数据导出能力，不等同于已完成一份真实业务报告。

## 6. 2026-12-18 统合更新

- `aesc_ppt`、`aesc_ppt_data_viz` 与 `aesc_pnl` 已统合为综合工作汇报模板 `skills/ppt-master/templates/decks/aesc_report/`（13 页原生结构化 Deck），其中 `templates/design_spec.md` §IX 为 AESC 图表规则与 `data-viz-grammar` 适配的唯一所有权入口（`AESC-V1`）。
- 原先的 5 套旧 `aesc_*` Deck 已从 `decks_index.json` 退役，完整归档版本保留在 `backup/pre-upstream-merge-20261218` 分支与当前分支前序提交中。
