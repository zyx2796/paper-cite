# zzu-citation-manager-skill (`weekly-skill/citation-manager 2.0.0`)

面向 **Bohrium AI Product Challenge｜写作04｜参考文献与引用管理** 的可验证引用与文献管理 Skill。

## 目录结构
- `SKILL.md`：6 步工作流、红线约束与异常处置手册
- `scripts/ingest_refs.py`：稿件（MD/TeX/TXT/JSON/PDF，含中英文无空格断句与文末 `References` 提取）与文献库解析（`rc=2` 缺文件 / `rc=4` 损坏或无文本层 / `rc=5` 加密）
- `scripts/ref_engine.py`：可解释去重（`dedup`，支持预印本跨 DOI 合并、中文 bigram 与年份跨度防误合并）、三向引用重排（`renumber`，支持 `[N]`/`\cite{}`/`(Author, Year)`）与候选插引推荐（`suggest`）
- `scripts/verify_citations.py`：9 维确定性门禁（含 `--strict` 生效、`canonical_id` 元数据回比防伪造、图注错挂拦截、中英主题零重合拦截与歧义阻断）
- `scripts/make_result.py`：全契约 `result.json`（含 `claim_citation_matrix`、`page_evidence_map`、`human_confirm`、`coverage_stats`）+ 多格式导出
- `scripts/benchmark_compare.py`：可复算 `--ab-eval` 单元测试工具
- `scripts/selftest.py`：50 项回归与对抗测试套件

## 快速本地验证
```bash
python3 scripts/selftest.py
python3 scripts/benchmark_compare.py --ab-eval
```

## 端到端复算记录（zyx2796，2026-12-03）

在本机（Windows, Python 3.11 venv）对合成稿件（Markdown，含 `[NEEDS_CITE_HINT]`）+ 双源文献库
（BibTeX 5 条 + RIS 4 条，含 DOI 重复、预印本/正式版、同名 Han 不同论文）完整复算
`parse → dedup → renumber → suggest → verify → finalize → validate`：

| 环节 | 结果 |
|-|-|
| parse | 9 条文献、稿件 10 句、引用标记全解析 |
| dedup | 9→8 条：RIS 重复条目按 **DOI 精确匹配**合并进 BibTeX 正式版并写入 `dedup_log`；同名 Han/Dosovitskiy 不同论文 **2 条防误合并记录**（`non_merge_decisions`） |
| renumber | gbt7714 顺序编码制双向重排；格式化输出 `[J]/[C]//[EB/OL]` 文献类型标识 + DOI 全保留 |
| suggest | `[NEEDS_CITE_HINT]` 剪枝论断句正确推荐 Deep Compression（Han 2016），图注/标题行被跳过 |
| verify | 初轮 5 条 `topic_alignment_warning` 精准抓出「论断-文献主题错配」（如预训练论断挂了剪枝文献）；修正句子语义后 **all_passed: true** |
| finalize | `status: success`、`case_status: complete`，产物 `manuscript_cited.md` / `references_formatted.md` / `references.bib` / `result.json` 全契约字段齐备 |

50/50 回归与对抗测试通过（`scripts/selftest.py`）。


## 2026-12-04 v1.2 增补（格式转换覆盖扩展）
- `ingest_refs.py` 新增 **EndNote tagged（`.enw`）与 Web of Science（`.ciw`）摄取**：`%A/%T/%D/%J/%B/%V/%N/%P/%R/%U/%0/%F` 全字段映射、entry_type 词表归一（Journal Article→article、Conference Paper→inproceedings 等）、**URL 内嵌 DOI 自动回收**（`https://doi.org/10.xxxx/...` → `10.xxxx/...`）、缺字段 `missing_fields[]` 诚实标注。
- `ref_engine.py` / `verify_citations.py` 新增 **`author_year`（著者—出版年制）规范别名**（同 `harvard`/`author-year`）：复用 APA 著者-年份机制，正文内嵌引文用 `(Vaswani et al., 2017)` 形态，文末列表年份加括号且不输出 GB/T `[J]/[C]` 标签——对应题目"引用插入与定位：顺序编码制、著者—出版年制"的格式覆盖缺口。
- 回归：`selftest.py` **52/52 通过**（新增 #51 ENW 摄取与 DOI 回收、#52 author_year 别名与格式断言）。

---

## 附：v1.3.0 实测记录（2026-12-04）

**跨语言门禁降级（评测环境关键修复）**：v1.2 及以前，`--strict/--pedantic` 把"论断与所引文献零词重合"判为 error——中文论断引用英文题录时词面必然零重合，agent 永远无法修复，陷入"修正-重跑"死循环烧尽预算。v1.3 修复：

| 场景 | v1.2 行为 | v1.3 行为 |
|-|-|-|
| 中文论断 + 英文题录零词重合 | error（不可修复，阻塞交付） | **cross_lingual_topic_match advisory**（warning + uncertainty，不阻塞） |
| 句中含作者姓氏/年份共现 | 仍报 error | 二次锚定，不报 |
| 同语言零词重合（真错配） | error | error（保留，真信号） |
| 孤儿文献条目（pedantic） | error | 始终 warning（诚实保留待人工） |

实测：中文稿件+英文文献库全链路 parse→dedup→renumber→verify→finalize = `all_passed: true`、`status: complete`，4 条跨语言 advisory 全部进入 uncertainty 供人工复核；selftest 52/52（新增 4 组断言：跨语言 advisory、同语言 error 保留、作者锚点抑制、orphan 降级）。
