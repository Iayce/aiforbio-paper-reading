# 融合阅读方法论（来源与分工）

本 skill 在原有 AI-for-Bio record 模板基础上，融合了 SKMP / 开源生态中经评估的论文阅读方法。各方法在 record 中的**插入点**如下。

| 来源 | 核心思想 | 本 skill 中的位置 |
|------|----------|-------------------|
| **Keshav 三读法**（wentorai `paper-reading-assistant`） | Pass1 扫结构 → Pass2 理解 → Pass3 复现式深读 | 阶段 0 预读（见 SKILL.md） |
| **paper-parse-guide Mode B** | 分节批判性深读：方法威胁、结果-主张对齐 | §3–§4 实验与讨论批判 |
| **figure-first-paper-reader**（AIPOCH） | 图→主张、panel 拆分、支持强度 | §2.3、§3.5；[figure-to-claim-guide.md](figure-to-claim-guide.md) |
| **methods-reverse-engineer**（AIPOCH） | 方法流水线有序重建、复现就绪度 | §2、§5；[dataflow-worked-example-guide.md](dataflow-worked-example-guide.md) |
| **formula-derivation**（ARIS） | 符号表、逐步推导、假设边界 | §2.2；[formula-deep-dive-guide.md](formula-deep-dive-guide.md) |
| **paper-xray 技术拆解** | 架构/公式/实验/隐含假设四层拆解 | §2 方法 + §5 实例的整体深度标准 |
| **paper-summarize-academic** | 按论文类型选摘要策略 | 已有：模型类 vs 数据类判定 |

---

## 推荐阅读顺序（写 record 前）

```
Pass 1（5–10 min）
  摘要 + 引言首尾 + 各级标题 + 结论 + 图题表题
  → 判定模型类/数据类，标记核心图

Pass 2（配合写 record 阶段 A–D）
  逐节读 Methods/Results，同步填模板
  架构图 + 公式 → 开 §2.2 符号表与推导
  结果图 → 开 figure-to-claim 表

Pass 3（写 record 阶段 E，用户最看重）
  选一个具体样本走通 §5 数据流
  对主公式做「若我要手推一遍」的逐步推导
  对照代码（若有）核对实现
```

---

## 深度标准（相对泛读摘要的提升）

| 维度 | 泛读 | 本 skill record |
|------|------|-----------------|
| 公式 | 抄一行 | 符号表 + 逐步推导 + 生物含义 + 假设边界 |
| 方法 | 段落复述 | 有序流水线 + 与代码/图对齐 |
| 实验图 | 描述趋势 | 可见内容/主张/支持强度分离 |
| 理解检验 | 能否概括 | 能否用**一个样本**从输入追到临床解读 |

---

## 不宜越界

- 不做正式 peer review（用 `peer-review`）
- figure-first **不替代**完整方法审计；方法细节仍以原文 Methods + §5 数据流为准
- 不捏造数值、样本 ID、未给出的超参
