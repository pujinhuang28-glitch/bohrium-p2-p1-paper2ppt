# 合成示例（不是官方案例）

本目录中的输入、图和 plan 都是**合成示例数据**，由 `scripts/make_demo.py` 生成或手工编写，用来演示接口与完整流程。它们不是组织方固定案例，也不是正式答案，不应作为正式案例结果提交。

## 1. 生成示例输入

```bash
python scripts/make_demo.py --out demo_data --variant regular
```

会生成：

```text
demo_data/regular/
  paper.pdf            3 页合成论文（2 图、1 表）
  template.pptx        16:9 合成模板（真实 master/layout/placeholder）
  case.json            8 页、10 分钟、English
  task.md              固定页数与证据规则
  _assets/fig1.png     make_demo 的作图源文件
  _assets/fig2.png
```

`--variant boundary` 生成 12 页、4:3、含 schematic 图与 5 列表格的边界案例；`--variant missing` 生成 6 页中文、无模板、无图表、无显式 limitations 段的缺失案例；`--variant all` 生成三组。

## 2. 默认路径

```bash
python scripts/paper2ppt.py prepare --input demo_data/regular --work demo_work
python scripts/paper2ppt.py draft --work demo_work
python scripts/paper2ppt.py assemble --plan demo_work/deck.plan.json --work demo_work --out demo_output
```

完成后：

- `demo_output/result.json`：`status` 应为 `complete`（前提：有 python-pptx、PyMuPDF、LibreOffice）
- `demo_output/preview.pdf` 与 `demo_output/preview/slide-01.png` 到 `slide-08.png`
- `demo_output/speaker_notes.md`
- `demo_output/evidence_map.csv`
- `demo_output/deck.pptx`

## 3. 用人工改写示例替换 draft

`sample_plan.json` 是对同一组合成论文的人工改写 8 页 plan，文件内 `"example": true`。它演示了短标题、页级主张、图/表/来源、讲稿和 `schematic`/`cited` 字段的用法。

在 `prepare` 之后、`assemble` 之前：

```bash
cp examples/sample_plan.json demo_work/deck.plan.json
python scripts/paper2ppt.py assemble --plan demo_work/deck.plan.json --work demo_work --out demo_output_example
```

`sample_plan.json` 中的图路径相对 `demo_work/`，因此必须先跑过 `prepare`。

## 4. 预期检查

- `result.json.status`：`complete`
- `qa_report.json`：`errors=0`，`warnings=0`
- 页数：8（`demo_data/regular/case.json` 的 `slide_count`）
- 模板：`template.used=true`，母版/版式/主题部件哈希与输入一致
- 来源：每页可见；图 1/图 2/表 1 的页码与标签能对上
- 图表：图 1/图 2 未裁切、未变形；表 1 为原生表格
- 讲稿：8 页都有 `speaker_notes.md` 条目，且写入 PowerPoint 备注
- 渲染：`preview.pdf` 8 页；`preview/slide-01.png` 到 `slide-08.png`

如果环境缺 LibreOffice，`render.status` 会是 `unavailable`、`result.json.status` 会是 `partial`；这属于如实降级，不是构建失败。

## 5. 示例中的改写原则

- 页标题改成“听众能记住的判断”，而不是“Figure 1”；
- 图注保留原 Figure 编号和关键条件（n、mean ± s.d.）；
- 示意图在 `figure.type` 写 `schematic`，生成后可见“示意图（非数据）”；
- 每页 `notes` 写讲解顺序、指向的证据、被问到时的补充和转场；
- 所有数字/单位都来自合成论文本身，不新增。

## 6. 边界与异常示例

```bash
python scripts/make_demo.py --out demo_data --variant boundary
python scripts/paper2ppt.py prepare --input demo_data/boundary --work demo_work_boundary
python scripts/paper2ppt.py draft --work demo_work_boundary
python scripts/paper2ppt.py assemble --plan demo_work_boundary/deck.plan.json --work demo_work_boundary --out demo_output_boundary
```

边界案例预期 12 页、4:3、表格为 5 列；其中 Figure 3 是 schematic，可见图注应带非数据标签。

```bash
python scripts/make_demo.py --out demo_data --variant missing
python scripts/paper2ppt.py prepare --input demo_data/missing --work demo_work_missing
python scripts/paper2ppt.py draft --work demo_work_missing
python scripts/paper2ppt.py assemble --plan demo_work_missing/deck.plan.json --work demo_work_missing --out demo_output_missing
```

缺失案例没有模板、没有图/表、没有显式 limitations 段；预期 `status: partial`，并有一条 `template_fallback` 错误。其余来源、页数、讲稿和渲染仍应按实际可用能力完成，缺失处不编造。
