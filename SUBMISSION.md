# paper2ppt：论文转学术 PPT

## 好任务

学术组会/答辩前，研究者手里通常是一篇 PDF 加一份单位或会议的 `.pptx` 模板。真实难点不是“生成几张幻灯片”，而是同时守住四件事：

1. 主线是论文自己的问题—方法—证据—限制，而不是摘要和段落的顺序切块；
2. 每一页的主张都能回到论文的页码、图号、表号或章节，数字和单位不被改写；
3. 模板的母版、版式、占位符、主题字体和主题色被真实继承，而不是用默认版式重画；
4. 导出 PDF 后，字体替换、文字溢出、图片裁切能被发现，而不是等讲者到现场才发现。

这四件事决定了一份 PPT 能不能进入真实科研流程。`paper2ppt` 把它们串成一条可复跑的离线流程：给定论文、模板和任务约束，产出可编辑 `.pptx`、逐页讲稿、页级证据映射、真实渲染的 PDF/PNG 和结构化 `result.json`。它不负责论文精读结论生成，也不重新画科研图；它负责把已有论文内容变成**可讲、可核验、可编辑、可套版**的学术汇报。

## 好作品

### 入口与职责

- `SKILL.md`：Agent 入口。先给 4 个输入、4 条默认命令，再给 plan 改写检查单、模板/版式硬规则、异常处理表。
- `scripts/paper2ppt.py`：主 CLI，`probe / prepare / draft / assemble / build / render / audit`。
- `scripts/paper_ingest.py`：输入发现、约束抽取、PDF 文本/章节/图注/图裁剪/表格抽取、模板母版/版式/占位符/主题盘点。
- `scripts/deck_build.py`：套真实模板建 `.pptx`，填占位符，插入无裁切图片、原生表格、来源定位和备注，记录每页文本框与模板部件哈希。
- `scripts/render_check.py`：LibreOffice 导出 PDF，PyMuPDF/pdftoppm 生成 PNG，再读真实 PDF 做审计，写 `qa_report.json` 与 `result.json`。
- `scripts/skill_common.py`：公共工具与可选依赖探测。
- `scripts/make_demo.py`：合成示例数据生成器，仅用于本地验证/示例，不冒充正式案例。
- `examples/`：最小调用示例与一个明确标注 `example` 的 8 页 plan。

### 默认流程（一条一条命令可跑通）

```bash
python /skills/weekly-skill/scripts/paper2ppt.py prepare --input /input --work /app/work
python /skills/weekly-skill/scripts/paper2ppt.py draft --work /app/work
# 读论文抽取、模板清单与 draft，改写 work/deck.plan.json
python /skills/weekly-skill/scripts/paper2ppt.py assemble --plan /app/work/deck.plan.json --work /app/work --out /app/output
```

`draft` 是抽取式草稿，不是成品；`SKILL.md` 要求逐页检查主线、主张、来源、数值、图/表、讲稿、版式与页数。这样既给 Agent 一个确定可跑的起点，又不把“看论文”这件事省掉。

### 关键设计

**1. 论文主线与页级证据**

每页 plan 同时有 `title`、`claim`、`bullets[].evidence`、`source`。`source` 必填并写入每页可见的来源行，还进入 `evidence_map.csv/.md/.json`。抽取的图注/表格/章节都带物理 PDF 页码；审计回查页码是否越界、图/表标签是否能在抽取结果中找到。数字还会与论文正文/图注/表格比对，找不到的列在 `qa.checks.numeric`。

**2. 模板真实套用**

构建器只读取模板的 master/layout/theme，从真实 layout 建页，标题/正文/图注优先写入占位符。模板的 `slideMasters`、`slideLayouts`、`theme` XML 部件在构建前后做 SHA-256 比对；任何改动都会报 `template_parts_modified`。模板自带的示例幻灯片默认移除，避免残留占位文字；要保留时必须显式 `--keep-existing`。

**3. 图表与数值纪律**

- 图来自 PDF 裁剪，不重画；保留图号；不裁切、不拉伸，审计检查图片 crop、长宽比和越界。
- `schematic` 图（包括抽取器识别出的 architecture、building block、workflow）可见地标注“示意图（非数据）/ Schematic (not data)”；`cited` 图标注“引自其他研究”。
- 表格用 `headers/rows` 生成原生可编辑表格；抽取器产生的多块碎片不会自动伪装成整表。
- 复杂论文的图内文字/表格单元不会进入正文句子抽取，避免把坐标轴标签当“研究发现”。

**4. 讲稿与备注**

`notes` 写入 PowerPoint 备注页，并生成 `speaker_notes.md`。`SKILL.md` 要求备注写讲解顺序、证据指向、数字解释、被问到的补充与转场；审计检查是否缺失、是否过短、是否与页面文字高度重复。

**5. 真实渲染与回读**

`assemble` 用 LibreOffice 导出 `preview.pdf`，再生成逐页 PNG；审计重新打开 PDF：
- 应有文字是否缺失（`rendered_text_missing`）
- 每个 span 是否越出预设文本框/幻灯片（`text_overflow`）
- 图片是否裁切/变形/越界
- 字体替换（区分已知度量兼容替代）
- 备注、页数、PNG 数、来源可见性

**6. 优雅降级**

- 无模板：内置 16:9 兜底版式，`template.fallback=true`，`status=partial`，不冒充模板。
- 无 PyMuPDF：回退 `pypdf`/`pdftotext`；图/表/版式能力显式标 `partial`，不编造图。
- 无 LibreOffice：`render.status=unavailable`，不伪造 PDF/PNG。
- 缺图：`missing_figure` + `figure_missing_from_deck`，不伪造图。
- PDF 加密/扫描件：不编造正文。
- 缺 `python-pptx`：无法生成可编辑 `.pptx`，`status=failed`。

**7. 可复核的输出**

`deck.pptx`、`speaker_notes.md`、`evidence_map.*`、`preview.pdf`、`preview/slide-*.png`、`build_manifest.json`、`render_report.json`、`qa_report.json`、`change_log.md`、`result.json`。`result.json` 保留 `case_id`、`status`、`slides`、`sources`、`template`、`render`、`qa`、`uncertainty`、`limitations`、`changes`、`version`，并把 `output_contract` 的每个字段提升到顶层。

### 适用条件与边界

适用于：论文 PDF（或论文文本）+ 真实 `.pptx/.potx` 模板 + `task.md/case.json` 的学术汇报，页数/听众/时长/语言可约束；中英文论文；16:9 或 4:3 模板。
不适用于：扫描件 OCR、图片公式识别、重新绘制科研图、论文精读结论生成、要求外部数据库/网页补全的任务。

## 好效果

以下结果都在本机实际运行过（Windows 11、Python 3.11.16、python-pptx 1.0.2、LibreOffice、PyMuPDF、Pillow；**未在 Linux 平台评测容器运行过**）。本地没有做受控的基础 Agent 对照，平台会做；这里只报告作品自身的可复核运行结果，不报告任何官方分数或自评分数。

### 1. 六个脚本的 `--self-test` 全部退出码 0

| 脚本 | 结果 |
|---|---|
| `skill_common.py --self-test` | 5 passed, 0 failed |
| `paper_ingest.py --self-test` | 5 passed, 0 failed |
| `deck_build.py --self-test` | 3 passed, 0 failed |
| `render_check.py --self-test` | 5 passed, 0 failed |
| `paper2ppt.py --self-test` | 2 passed, 0 failed |
| `make_demo.py --self-test` | 3 passed, 0 failed |

合计 23 项脚本内自检全部通过。

### 2. 三组自造数据端到端

每组都从 `make_demo.py` 生成论文/图/表/模板/任务，再从空工作目录跑 `prepare → draft → assemble`。

| 数据 | 覆盖 | 实测结果 |
|---|---|---|
| 常规 | 3 页英文论文；2 图 1 表；16:9 模板；固定 8 页；10 分钟 | 8 页；`status=complete`；0 error / 0 warning；8/8 页有来源与讲稿；PDF 8 页；PNG 8 张；模板部件哈希一致 |
| 边界 | 12 页；4:3 模板；3 图（含 1 张 schematic）；5 列表格；混合听众；15 分钟 | 12 页；`status=complete`；0 error / 0 warning；12/12 页有来源与讲稿；PDF 12 页；PNG 12 张；schematic 图可见标注；表格为 5 列原生表格 |
| 含缺失/异常 | 6 页中文；无模板；无图/表；无显式 limitations 段；8 分钟 | 6 页；`status=partial`；1 条预期内 error（无模板，使用兜底版式）；6/6 页有来源与讲稿；PDF 6 页；PNG 6 张；未编造缺失数据 |

常规案例的图表页码/标签和数字（`12.5%`、`5.1-fold`、`n = 6`、`mean ± s.d.`）都能回到合成论文；边界案例的 `schematic` 图有可见的非数据说明；缺失案例没有伪造模板或数据。

### 3. 人工改写示例与异常图

- `examples/sample_plan.json`（合成常规论文的人工改写 8 页 plan）：`status=complete`，0 error / 0 warning，PDF/PNG 各 8 页；用于演示短标题、页级主张、图表、讲稿和 `schematic`/`cited` 字段。
- 在常规 plan 中把一张图改成不存在的路径：仍产出 8 页与 8 张 PNG，`status=partial`，精确报出 `Slide 4 has a figure in the plan but no figure shape in the deck` 与 `Slide 4 references a figure file that does not exist`，没有崩溃，也没有伪造图。

### 4. 真实论文稳健性（额外测试，不是官方固定案例）

用公开的 arXiv 论文 *Deep Residual Learning for Image Recognition*（1512.03385，12 页，双栏，7 张图，含矢量架构图与多块表格）跑完整流程，固定 8 页、套用同一份 16:9 模板：

- 抽取：12 页、7 张图、15 个抽取章节（含 Preamble 与 References）；题名/作者能对上 PDF 首页；矢量架构图、曲线图、图注与表格都能抽取。
- 套版：8 页，`status=complete`，0 error / 0 warning，PDF/PNG 各 8 页。
- 渲染回读确认：无文字缺失、无文字越界、无图片裁切/变形；母版/版式/主题部件未改。
- 说明：draft 是抽取式草稿，真实论文的标题/讲稿仍需要 Agent 按 `SKILL.md` 改写；这条测试验证的是**流程/抽取/套版/审计**，不是宣称 draft 可直接作为最终学术表达。

### 5. 缺库与降级实测（通过本地 monkeypatch 模拟）

- 把 PyMuPDF 入口替换为不可用：从常规论文重跑完整 `prepare → draft → build → render → audit`。结果：`extract.status=partial`、`backend=pypdf`、8 页文本型计划、0 条 error、`result.status=partial`；图/表不再被抽取，说明限制被如实保留。
- 把 LibreOffice 入口替换为不可用：`render.status=unavailable`，没有生成 `preview.pdf`，`png_count=0`，`limitations` 写明未做真实渲染；没有伪造预览。
- 这两项是本地模拟，不是平台容器环境；平台实际缺库行为可能受安装差异影响。

### 6. 模板 / 占位符 / 样式核验

在常规、边界、真实论文和人工示例运行中：

- 模板 `slideMasters`、`slideLayouts`、`theme` 部件哈希与输入一致；
- 标题/正文/图注走真实占位符；占位符里没有显式 font-family / color / bold 覆盖；
- 文字放不下时只做字号适配并在 `build_manifest.json.fit_adjustments` 记录，最终渲染无 `text_overflow`；
- 审计的 `placeholder_style_inherited` 与 `template_parts_intact` 为通过信息。

### 7. 仍未覆盖 / 已知限制

- 没有在官方隐藏的 3 个固定案例上运行，也没有官方分数；上述结果全部来自本地合成数据与一篇公开论文。
- 没有在 Linux 评测容器实测字体集合、LibreOffice 版本差异或中文缺字；字体替代只按渲染 PDF 实际嵌入字体判断。
- 扫描版 PDF 不做 OCR；图片型公式不解析；跨页图/图注在上方的图的裁剪需要人工复核。
- 复杂多列表格可能被 PyMuPDF 拆成多块；draft 会跳过碎片表，需要人工按论文抄关键行列。
- 没有验证 Microsoft PowerPoint 桌面版的逐像素外观；本地真实渲染使用 LibreOffice，`.pptx` 用 python-pptx 打开/生成并可在其中逐页编辑。
- 没有做受控基础 Agent 对照，也没有做人工排版耗时统计；本地只报告可核验的产物与审计结果。
