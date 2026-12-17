---
name: paper2ppt
description: "把论文 PDF/研究材料按给定 PPTX 模板转成可编辑、证据可追溯的学术汇报 PPT 的 Skill。触发条件：任务给出论文 PDF（或论文文本）、PowerPoint 模板 .pptx/.potx、task.md/case.json，要求输出 .pptx、讲稿/备注、页级证据映射、渲染 PDF/PNG 预览和 result.json；或明确提到“论文转学术 PPT”“论文汇报”“paper to slides”“speaker notes”“页级主张”“图表引用”“模板占位符”“导出渲染检查”等。适用于固定页数、给定听众/时长、给定模板的学术汇报；不适用于论文精读结论生成、科研绘图美化或纯 HTML 幻灯片。"
---

# paper2ppt：论文 → 可编辑学术 PPT（带页级证据）

把一个论文 PDF 和一份真实 PowerPoint 模板，转成**能放映、能逐页编辑、每页都能回去查论文**的学术汇报：`.pptx` + 逐页讲稿 + 页级证据映射 + 真实渲染的 `preview.pdf` / 逐页 PNG + `result.json`。全程离线，不调用外部 API。

## 先看这 4 个输入

`prepare` 会自动找，但你仍要实际读，不能只看文件名：

| 位置 | 是什么 | 你要确认 |
|---|---|---|
| `/input/case.json` | 案例编号、约束、`output_contract` | `case_id`、页数、听众、时长、必须输出的字段 |
| `/input/task.md` | 组织方任务说明 | 固定页数、听众/时长、来源与证据规则 |
| 论文 PDF（或论文文本） | 唯一事实来源 | 题目、主线、图/表/表注、页码、数值与单位、限制 |
| `.pptx` / `.potx` | 真实模板（母版/版式/占位符/主题） | 版式名与占位符；`work/template.json` 里有清单 |

`prepare` 的输出：

- `work/paper.md`：按物理 PDF 页标记的全文，**页码从 1 开始**
- `work/extract.json`：章节、句子、图注、图裁剪、表格、抽取限制
- `work/template.json`：母版、版式、占位符、主题字体/色、推荐版式
- `work/inputs.json`：输入文件、约束、`output_contract`
- `work/extract.json` 里的 `figures[].path` 是已渲染的图片；`tables[].headers/rows` 是可编辑表格数据

## 默认路径（一条一条执行）

```bash
python /skills/weekly-skill/scripts/paper2ppt.py prepare --input /input --work /app/work
python /skills/weekly-skill/scripts/paper2ppt.py draft --work /app/work
# 读 work/paper.md、work/extract.json、work/template.json、work/deck.plan.json
# 改写 work/deck.plan.json（见下面“改 plan 的检查单”）
python /skills/weekly-skill/scripts/paper2ppt.py assemble --plan /app/work/deck.plan.json --work /app/work --out /app/output
```

`assemble` 一次完成：套模板建 `.pptx` → 套真实版式/占位符 → 写讲稿和证据映射 → LibreOffice 导出 PDF → 逐页 PNG → 独立审计 → 写 `result.json`。

### 默认路径之后必须看

1. `result.json` 的 `status`：
   - `complete`：交付件与审计通过。
   - `partial`：已产出但存在显式限制（无模板、抽取缺失、字体替换、缺图等）。读 `limitations` 和 `qa.issues`。
   - `failed`：没有可用产物；读 `error`，不要伪造。
2. `qa_report.json` 的 `errors`/`warnings` 和 `checks`：
   - `text_overflow` / `rendered_text_missing`：删短文字或换版式，再 `assemble`。
   - `slide_count_mismatch`：改成任务要求的页数。
   - `missing_source` / `notes_auto_generated`：补来源或讲稿。
   - `numeric_value_not_in_paper`：数字/单位对不上；回论文改。
   - `figure_missing_from_deck` / `image_cropped`：修图路径或裁切。
3. 如果 `status` 是 `complete`，可以结束。**不要手改 `result.json` 或 `qa_report.json` 把失败改成通过**；改 plan 后重跑 `assemble`。

## 改 plan 的检查单（这一步是质量来源）

`draft` 只给抽取式草稿。正式交付前逐页核对 `work/deck.plan.json`：

1. **主线**：封面 → 研究问题/缺口 → 方法 → 关键结果（1 页 1 个主张）→ 限制 → 结论。确有需要再加背景/讨论；不要按段落顺序切块。
2. **页级主张**：每页 `title` 和 `claim` 写清“这一页要听众记住什么”。`claim` 是完整判断，不是主题词。
3. **来源**：每页 `source` 必填，写 `p. 3, Figure 2` / `p. 4, Table 1` / `p. 2, Sec. 2.1`。页码是**物理 PDF 页码**。标题页也要有来源。
4. **数值和单位**：只写论文里的原数、原单位。不要四舍五入后改单位，不要把 `%`、`µM`、`fold` 抄错。审计会拿正文对数字；`numeric_value_not_in_paper` 必须回查。
5. **图**：优先 `figures` 中 `confidence` 为 `high/medium` 的裁剪。`type: "schematic"` 用于流程/架构/概念图；`type: "data"` 用于实验数据。拿不准时标 `schematic`，生成后会有“示意图（非数据）”字样；绝不把示意图当数据。`provenance: "cited"` 会加“引自其他研究”。
6. **表**：`table.headers` + `table.rows` 会写成原生可编辑表格。复杂表被拆成多块时，宁可手动按论文抄关键行列，也不要拿碎片冒充整表。
7. **讲稿**：`notes` 写给讲者，不重复页面文字。写：这一页先说什么、指向哪个证据、数字怎么解释、被问到时的补充、到下一页的转场。每页都有备注。
8. **模板**：`layout` 用 `work/template.json` 里的真实版式名（如 `Title Slide`、`Title and Content`、`Two Content`）。不写 `layout` 时构建器会按 `kind` 选。不要把母版/版式/主题当普通页面改；构建器只读它们。
9. **页数**：读 `work/inputs.json.constraints`。`slide_count` 是固定页数；`max_slides` 是上限。`meta.slide_count` 必须等于 `slides` 长度。固定页数下不要用附录凑页。
10. **受众/时长/语言**：`meta.audience`、`meta.duration_min`、`meta.language` 与任务说明一致；`language` 决定中文/英文备注与“来源/ Source”前缀。

### plan JSON 结构

```json
{
  "schema": "paper2ppt-plan/1.0",
  "meta": {
    "title": "论文标题",
    "subtitle": "Authors / venue / DOI",
    "audience": "First-year PhD students",
    "duration_min": 10,
    "language": "en",
    "slide_count": 8,
    "case_id": "from case.json"
  },
  "slides": [
    {
      "id": "s1",
      "kind": "title",
      "layout": "Title Slide",
      "title": "Paper title",
      "subtitle": "Authors",
      "claim": "One-sentence take-home claim",
      "source": "p. 1, title page",
      "notes": "Spoken opening. Transition to the question."
    },
    {
      "id": "s2",
      "kind": "result",
      "layout": "Two Content",
      "title": "Claim-style page title",
      "claim": "One-sentence page claim, with exact numbers and units",
      "bullets": [
        {"text": "Short bullet", "level": 0, "evidence": "p. 2, Results"},
        "A plain string is also accepted"
      ],
      "figure": {
        "path": "figures/fig-01-Figure-1-p2.png",
        "label": "Figure 1",
        "caption": "Figure 1 | Exact short caption from the paper.",
        "source": "p. 2, Figure 1",
        "type": "data",
        "provenance": "this_paper"
      },
      "source": "p. 2, Figure 1; p. 2, Results",
      "notes": "Point to the axis, the comparison, and the effect size. If asked, ... Transition: ..."
    },
    {
      "id": "s3",
      "kind": "table",
      "layout": "Title and Content",
      "title": "Table title",
      "claim": "What the table shows",
      "table": {
        "label": "Table 1",
        "caption": "Table 1 | Short caption",
        "source": "p. 3, Table 1",
        "headers": ["Group", "n", "Value"],
        "rows": [["Control", "6", "1.00"]]
      },
      "source": "p. 3, Table 1",
      "notes": "Use the table as a check; point to the key row. Transition."
    }
  ]
}
```

字段补充：

- `kind` 可取 `title`、`section`、`question`、`method`、`result`、`table`、`limitation`、`conclusion`、`background`、`discussion`。
- `bullets` 支持字符串或对象；对象可带 `level`（0 起）与 `evidence`。
- `figure.path` 相对 `work` 目录（`prepare` 写出的 `figures/...`），也可写绝对路径。
- `placeholders` 可选：`{"某个占位符名或 idx": "文字"}`，用于模板自定义占位符。
- `output_filename` 可选：只接受安全的 `.pptx` 文件名；缺省 `deck.pptx`。

## 模板与版式的硬规则

- 必须打开真实模板；构建器使用模板的 **slide master / slide layouts / placeholders / theme**。没有模板才用明确标注的内置兜底版式，且 `status` 为 `partial`。
- 不修改母版、版式、主题 XML。模板自带的示例幻灯片默认会被清掉（避免残留占位文字）；确实要保留时用 `--keep-existing`，或设 `meta.keep_template_slides: true`。
- 标题、正文、副标题、图注优先写入模板占位符。图表是原生图片/表格，可编辑；图注、来源、表格说明是幻灯片上的独立文本。
- 文字放不下时，构建器只下调字号（保持主题字体、颜色、加粗层级），并在 `build_manifest.json` 的 `fit_adjustments` 记录；字号下限标题 24 pt、正文 14 pt、图注 11 pt。若还放不下，审计报 `text_overflow`，需要删短文字或换版式。
- 套版后审计会逐字节比对模板的 `slideMasters` / `slideLayouts` / `theme` 部件，必须完全一致。

## 图、表与数值的证据规则

- 图的裁剪只来自论文 PDF；不会重新画数据，也不会把示意图伪装成数据。
- 图注保留原图号；`type: "schematic"` 或抽取器识别为 schematic/architecture/building block/workflow 的图，会在图注前加“示意图（非数据）/ Schematic (not data)”。
- 表格用 `table.headers/rows` 转成原生表格；数字和 `±`、单位保持原样。
- 每页 `source` 与 `bullets[].evidence`、图的 `source`、表的 `source` 都会进入 `evidence_map.csv`、`evidence_map.md`、`evidence_map.json`。
- 审计会做数字核对：把页面上的数与论文正文/图注/表格对比；找不到的列在 `qa.checks.numeric`，不通过被静默放过。

## 渲染与审计（真实测量，不靠声明）

`assemble` 会：

1. 用 LibreOffice 把 `.pptx` 导出 `preview.pdf`，再用 PyMuPDF（缺则 pdftoppm）逐页生成 `preview/slide-01.png` 等。
2. 打开导出的 PDF 回查：
   - 每页应有的文字是否都出现（`rendered_text_missing`）
   - 逐 span 的渲染框是否越出幻灯片或预设文本框（`text_overflow`）
   - 图片是否被裁切、长宽比是否变形、是否越界（`image_cropped`、`image_distorted`）
   - 字体是否被替换；已知度量兼容替代（如 Calibri→Carlito）单独标注（`font_substitution`、`font_metric_substitute`）
   - 实际 PDF 页数、PNG 数是否等于幻灯片数
   - 幻灯片上的来源定位是否可见、页码是否越界、图/表标签是否能对上抽取结果
   - 备注是否过短、是否只是复述页面
3. 输出 `qa_report.json`、`render_report.json`、`build_manifest.json`、`speaker_notes.md`、`evidence_map.*`、`outline.json`、`change_log.md` 和 `result.json`。

`result.json` 会：

- 保留 `case_id`、`status`、`summary`、`slides`、`sources`、`uncertainty`、`limitations`、`changes`、`version`
- 提升 `output_contract` 的每个字段到顶层；别名映射记在 `contract_fill`，无法识别的字段记在 `contract_unresolved`
- 给出 `.pptx`、讲稿、证据映射、预览 PDF、PNG 列表、渲染报告、QA 报告的路径

## 可选命令

```bash
# 只重跑某一步（例如改了 plan 之后）
python /skills/weekly-skill/scripts/paper2ppt.py build --plan /app/work/deck.plan.json --work /app/work --out /app/output
python /skills/weekly-skill/scripts/paper2ppt.py render --pptx /app/output/deck.pptx --out /app/output
python /skills/weekly-skill/scripts/paper2ppt.py audit --plan /app/work/deck.plan.json --pptx /app/output/deck.pptx --work /app/work --out /app/output

# 重新生成抽取式草稿（会覆盖）
python /skills/weekly-skill/scripts/paper2ppt.py draft --work /app/work --slides 10 --force

# 仅探测输入与约束
python /skills/weekly-skill/scripts/paper2ppt.py probe --input /input --work /app/work
```

可选参数：`--template` 显式换模板；`--keep-existing` 保留模板已有幻灯片；`--out` 给 `draft` 换输出 plan 路径。以上都在 `--help` 中。

## 异常处理（按这个顺序做）

| 情况 | 行为 | 你该做什么 |
|---|---|---|
| 没有模板 `.pptx/.potx` | 用内置兜底版式，`template.fallback=true`，`status=partial` | 在 `uncertainty/limitations` 说明；如任务要求模板，向用户指出 |
| PDF 加密/扫描件/无文本层 | `extract.status=failed/partial`，不编造；`draft` 给失败页 | 需要密码/OCR 或用户提供可复制文本；不要生成假论文内容 |
| 模板打不开或版式缺失 | 兜底版式；请求的版式找不到时用最接近的真实版式，记 `layout_not_found` | 读 `qa.issues`；必要时换 `layout` |
| 图片裁剪失败/图片文件缺失 | 跳过该图，`figure_missing_from_deck` 或 `missing_figure`；不会伪造图 | 从 PDF 页手工截图/换图，或删掉该页并说明 |
| 表格碎片/复杂表 | 草稿不拿多块碎片当整表；可手动把关键行列写入 `table` | 按论文核对表头、单位、行名 |
| 文字溢出 | 降字号到可读下限并记录；仍溢出则审计报错 | 删短标题/要点，拆页，或换 `Two Content`/`Title Only` |
| 字体缺失/被替换 | 在 `qa.checks.fonts` 与 `font_substitution` 标注；不保证换机一致 | 平台有模板字体则保留；缺字体时说明替代，必要时渲染前装字体 |
| 无 LibreOffice | `render.status=unavailable`，`status=partial`，没有真 PDF/PNG | 不要声称已渲染；在有 LibreOffice 的环境重跑 |
| 缺 `python-pptx` | 无法生成可编辑 `.pptx`，`status=failed` | 使用带 python-pptx 的 Python 环境 |

## 资源、依赖与版本

- 只用 Python 标准库 + 运行时探测的可选库。本地已测：Python 3.11、python-pptx 1.0.2、PyMuPDF、Pillow、LibreOffice。
- 必要库：`python-pptx`（生成/编辑 `.pptx`）。可选：`PyMuPDF`（PDF 版式、图/表裁剪、渲染回读）、`Pillow`（图和文字测量）、`pypdf`（无 PyMuPDF 时的文本兜底）、`reportlab`/`matplotlib`（仅合成示例数据用）。
- 不依赖网络、外部 API、绝对路径或作者本机文件；所有路径用命令行传入。
- 版本：`paper2ppt 1.0.0`；plan schema `paper2ppt-plan/1.0`。

## 最小示例

见 `examples/README.md` 与 `examples/sample_plan.json`：用合成论文/合成模板跑通 `prepare → draft → assemble`，并给出一个 8 页的示例 plan。示例是合成数据，不是官方案例答案。

## 自检

```bash
python /skills/weekly-skill/scripts/paper2ppt.py --self-test
python /skills/weekly-skill/scripts/paper2ppt.py prepare --help
```

完整逐脚本自检命令见 `README.md`。`--self-test` 全部只用本地标准库/可选库，不联网。
