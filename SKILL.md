---
name: weekly-skill
description: Academic citation insertion, sequential renumbering & bidirectional sync, explainable reference deduplication (DOI/title/preprint-to-journal without over-merging same-surname authors), GB/T 7714-2015 / APA (含 author_year 著者-出版年制别名) / IEEE / BibTeX formatting, and 7-dimension deterministic verification skill. Use whenever a task requires organizing, deduplicating, renumbering, formatting, or verifying citations and reference lists.
---

# 写作04｜参考文献与引用管理：去重归并、双向重排与来源核验

本 Skill 将科研稿件（Markdown / LaTeX `.tex` / `.txt` / `.json` / PDF）与多源文献库（BibTeX `.bib` / RIS `.ris` / EndNote `.enw`、Web of Science `.ciw` / JSON）转化为**正文编号连续、正文—文末双向 100% 同步、重复文献可解释去重、格式符合目标规范、无编造 DOI/文献**的完整可编辑产物集（`result.json`、`manuscript_cited.md`、`references_formatted.md`、`references.bib`）。

核心工程护栏：
1. **可解释文献去重与防误合并（`ref_engine.py dedup`）**：按 DOI 精确匹配或归一化标题+首作者姓氏（含年份跨度 `>3` 年防误合并护栏）合并预印本与期刊正式版并记录 `dedup_log[]`；**同名同姓作者的不同论文绝不误合并**，强制写入 `non_merge_decisions[]`；
2. **正文与文末双向连续重排（`ref_engine.py renumber`）**：支持 `[1,2]`、`[1-3]`、`\cite{}` 与著者-出版年制 `(Author et al., Year)` 三向输入解析，按目标规范（GB/T 7714—2015、APA 7th、IEEE）双向同步重排，确保零断号、零悬空引用；
3. **论断插引定位推荐（`ref_engine.py suggest`）**：自动为含 `[NEEDS_CITE_HINT]` 的待插引论断句匹配候选文献（跳过图注/表注与纯标题行，落实“挂得对”）；
4. **多维度确定性门禁（`verify_citations.py`）**：严格比对 `original` 防自证攻击，硬拦截断号、悬空引用、伪造/畸形 DOI、跨 DOI 误合并、APA 混用数字编号与占位符，并检测图注错挂与论断-标题零词重合错配（定义见 `references/method.md`）。

---

## 执行前路径约定（每段命令自洽定位 `SKILL_DIR`）

```bash
SKILL_DIR="/skills/weekly-skill"
[ -f "$SKILL_DIR/scripts/ingest_refs.py" ] || SKILL_DIR="$(cd "$(dirname "$(find /skills /app -maxdepth 4 -name 'ingest_refs.py' 2>/dev/null | head -n 1)")/.." && pwd)"
```

---

## 6 步工作流（64 次请求 / 900 秒预算）

### Step 1：探测 `/input` 稿件、文献库与目标规范并落盘初始骨架（预算 ≤ 3 次请求）
```bash
SKILL_DIR="/skills/weekly-skill"
[ -f "$SKILL_DIR/scripts/ingest_refs.py" ] || SKILL_DIR="$(cd "$(dirname "$(find /skills /app -maxdepth 4 -name 'ingest_refs.py' 2>/dev/null | head -n 1)")/.." && pwd)"
mkdir -p /app/work /app/output
python3 "$SKILL_DIR/scripts/ingest_refs.py" inspect --input-dir /input --out /app/work/case_brief.json
python3 "$SKILL_DIR/scripts/make_result.py" init --case /input/case.json --out /app/output/result.json
```

### Step 2：解析稿件句段与多源文献库（预算 ≤ 3 次请求）
```bash
SKILL_DIR="/skills/weekly-skill"
[ -f "$SKILL_DIR/scripts/ingest_refs.py" ] || SKILL_DIR="$(cd "$(dirname "$(find /skills /app -maxdepth 4 -name 'ingest_refs.py' 2>/dev/null | head -n 1)")/.." && pwd)"
python3 "$SKILL_DIR/scripts/ingest_refs.py" parse --manuscript <MANUSCRIPT> --refs <REF_FILES...> --out /app/work/parsed
```
- 读 `/app/work/parsed/digest.md` 查看含 `[NEEDS_CITE_HINT]` 的待插引论断句与已有引用分布，并可运行推荐命令定位最佳候选文献（跳过图注/标题）：
```bash
python3 "$SKILL_DIR/scripts/ref_engine.py" suggest --manuscript /app/work/parsed/manuscript.json --library /app/work/library_deduped.json --out /app/work/cite_suggestions.json
```

### Step 3：确定性去重与按序重排渲染（预算 ≤ 5 次请求）
```bash
SKILL_DIR="/skills/weekly-skill"
[ -f "$SKILL_DIR/scripts/ref_engine.py" ] || SKILL_DIR="$(cd "$(dirname "$(find /skills /app -maxdepth 4 -name 'ref_engine.py' 2>/dev/null | head -n 1)")/.." && pwd)"
python3 "$SKILL_DIR/scripts/ref_engine.py" dedup --library /app/work/parsed/library.json --out /app/work/library_deduped.json
python3 "$SKILL_DIR/scripts/ref_engine.py" renumber --manuscript /app/work/parsed/manuscript.json --library /app/work/library_deduped.json --style <gbt7714|apa|author_year|ieee> --out /app/work/citation_draft.json
```
- 若稿件中存在 `[NEEDS_CITE_HINT]` 句且文献库有明确对应文献，可在 `citation_draft.json` 中插入 `\cite{key}` 或对应序号后重跑 `renumber` 保持连续编号；严禁插入文献库中不存在的文献或编造 DOI。

### Step 4：运行 9 维确定性门禁校验（预算 ≤ 5 次请求）
```bash
SKILL_DIR="/skills/weekly-skill"
[ -f "$SKILL_DIR/scripts/verify_citations.py" ] || SKILL_DIR="$(cd "$(dirname "$(find /skills /app -maxdepth 4 -name 'verify_citations.py' 2>/dev/null | head -n 1)")/.." && pwd)"
python3 "$SKILL_DIR/scripts/verify_citations.py" /app/work/parsed/manuscript.json /app/work/library_deduped.json /app/work/citation_draft.json --out /app/work/qa_report.json --strict --pedantic
```
若 `all_passed: false`：`errors[]` 只含**可修复项**（断号/悬空引用/编号乱序/格式违规/图注错挂/伪造 DOI/误合并冲突/占位符），逐条修正后重跑至 `all_passed: true`（通常 1-2 轮）。**注意**：中文论断引用英文题录（或反之）而词面零重合时，门禁自动降级为 `warnings` 中的跨语言 advisory（`advisory: cross_lingual_topic_match`，按作者姓氏/年份共现锚点二次判定）——它**不阻塞交付**，但必须逐条复核并在 `uncertainty`/`human_confirm` 中保留（离线无法跨语言判定语义匹配，绝不冒充已核验）；孤儿文献条目始终是 `warnings`（诚实保留待人工增删），同样不阻塞。

### Step 5：装配全契约 `result.json` 与多格式产物并终检（预算 ≤ 4 次请求）
```bash
SKILL_DIR="/skills/weekly-skill"
[ -f "$SKILL_DIR/scripts/make_result.py" ] || SKILL_DIR="$(cd "$(dirname "$(find /skills /app -maxdepth 4 -name 'make_result.py' 2>/dev/null | head -n 1)")/.." && pwd)"
python3 "$SKILL_DIR/scripts/make_result.py" finalize \
  --case /input/case.json \
  --manuscript /app/work/parsed/manuscript.json \
  --library /app/work/library_deduped.json \
  --draft /app/work/citation_draft.json \
  --qa /app/work/qa_report.json \
  --out /app/output/result.json
python3 "$SKILL_DIR/scripts/make_result.py" validate --case /input/case.json --result /app/output/result.json
```

### Step 6：交付前自检（预算 ≤ 2 次请求）
重读 `/app/output/result.json` 并逐项确认：
1. 原 `output_contract` 每个字段都存在且有可靠值（或如实 `null` 并解释），`validate` 无缺失告警；
2. 正文编号连续、正文—文末双向 1:1 同步（`qa_report.json` 中无断号/悬空项）；
3. 每条合并都有 `dedup_log` 依据，同名同姓未误合并项在 `non_merge_decisions[]`；
4. 未引用孤儿条目保留在 `warnings[]` 而非删除；缺 DOI 字段在 `not_reported[]`，零编造；
5. `status` 诚实：全部通过才 `complete`，否则 `partial` 并写明缺什么。可在预算内修复后重跑 Step 4–5，不伪填。

---

## 异常处置手册（Failure Modes）
- **路径不存在（`rc=2`, `fatal: "not_found"`）**：检查 `stdout` 的 `fatal` 字段，修正路径后重跑。
- **加密 PDF（`rc=5`, `fatal: "encrypted"`）**：直接 `make_result.py finalize --answers '{"status":"refused","status_reason":"encrypted PDF requires password"}' --out /app/output/result.json`。
- **纯图无文字层（`rc=4`, `fatal: "no_text"`）**：直接 `make_result.py finalize --answers '{"status":"undeterminable","status_reason":"scanned PDF without extractable text"}' --out /app/output/result.json`。
- **文献字段缺失或未引用孤儿条目**：缺失字段保留在 `not_reported[]`（严禁编造 DOI）；未引用条目保留在 `warnings[]` 由人工决定增删。
- **文献库为空（`library.json` 无条目）**：稿件保持原状，待插引句一律保留 `[NEEDS_CITE_HINT]` 并写入 `human_confirm`；零编造题录，`status="partial"`。
- **目标规范未指定**：默认 `gbt7714`（顺序编码制）并在 `uncertainty` 记录默认假设；任务正文或 `case.json` 明确指定时从其指定。
- **同名同姓作者的不同论文**：绝不合并，两条均保留并在 `non_merge_decisions[]` 记录判定依据；仅当 DOI 精确相同或归一化标题+首作者姓氏+年份跨度 ≤3 年同时成立才可合并。
- **稿件与文献库均无任何可读内容**：直接 `finalize --answers '{"status":"unable","status_reason":"..."}'`，写明缺失文件类型，不凭任务猜写。
- **`verify_citations` 报 `topic_alignment` 错配**：说明论断与所引文献语义不重合——优先修正所引条目或换用更贴切文献；若无更优候选，降级为 `warnings` 并写入 `human_confirm`，绝不强行保留错配引用冒充通过。
- **跨语言稿件（中文论断 + 英文题录）**：词面零重合自动降级为 `cross_lingual_topic_match` advisory（不阻塞）；若句中含作者姓氏或年份共现则视为已锚定不报。每条 advisory 都要人工复核后写入 `uncertainty`。
- **未引用的孤儿文献条目**：始终保留在 `warnings[]`（诚实交付，不删不编造），交人工决定增删；`--pedantic` 下也不再判 error。
- **finalize 崩溃或产物缺失兜底**：任何脚本异常退出（非 0/1/2/3/4/5 已知码）时，改用 `make_result.py finalize --answers '{"status":"partial","status_reason":"<脚本失败点>"}'` 直接落盘诚实 partial `result.json`，并重读 `output_contract` 手工补齐可交付字段——`/app/output` 不得空手而归。
