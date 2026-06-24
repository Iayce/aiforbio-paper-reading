---
name: aiforbio-paper-reading
description: 系统化阅读 AI for Bio / Medical 领域论文并生成结构化中文阅读记录（{模型名}record.md）。在用户已提供 MinerU/转换后的 Markdown（含 images/ 与可选代码）、要求「读论文」「做阅读笔记」「写 record」「文献收集」「生物医学论文精读」「模型/数据集论文拆解」「公式推导解读」「数据流示例」时使用；即使未明确说 record.md 也应触发。融合 Keshav 三读法、figure-first 图→主张、methods-reverse-engineer 流水线重建与 ARIS 公式逐元素推导；§2.2 对每个关键公式做符号表+逐步推导，§5 用具体样本走通端到端数据流（含 shape/格式追踪）。涵盖模型类与数据类论文、跨学科术语解释、实验表格与架构图引用、可解释性与临床转化分析。不要用于期刊正式审稿（用 peer-review）、PDF 首次转换（用 mineru/pdf）、或仅搜索/导入文献（用 lightread-cli）。
---

# AI for Bio & Medical 论文阅读

## 何时使用

- 用户已在论文目录下准备好 `full.md`（或等价 Markdown）及 `images/`
- 需要产出**同目录**下的 `{模型名}record.md` 中文精读笔记
- 领域涵盖：计算生物学、医学 AI、药物设计、单细胞、蛋白质/核酸、医学影像、临床预测等

**不要用于**：PDF 转 Markdown（`mineru` / `pdf`）、正式 peer review（`peer-review`）、仅检索论文元数据（`lightread-cli`）。

## 输入约定（用户侧已就绪）

| 资源 | 典型路径 | 说明 |
|------|----------|------|
| 论文正文 | `full.md` 或同目录主 `.md` | 已由用户/MinerU 转换 |
| 图片 | `images/` | 记录中按 **相对路径** 引用，如 `images/xxx.jpg` |
| 代码 | 同目录或子目录 | 有则分析关键函数 |
| 输出 | `{ModelName}record.md` | **必须**写在当前论文文件夹内 |

**命名**：从论文标题或方法名提取简短标识（如 `AnewOmni` → `AnewOmnirecord.md`；`HE2RNA` → `HE2RNArecord.md`）。多词模型名去掉空格，保持与项目既有习惯一致。

## 执行原则

1. **分步完成**：任务复杂；先读 `full.md` 判定论文类型，再分章节写入 `record.md`，多次小步编辑，避免一次生成超长文档。
2. **先读后写**：每节写入前，在 Markdown 中定位对应章节、图注、表格与补充材料。
3. **图片**：架构图、主结果图、关键表格截图——读清图注后，在记录中用 Markdown 图片语法嵌入（路径与 `full.md` 一致）；结果图按 [figure-to-claim-guide.md](references/figure-to-claim-guide.md) 分离「可见内容 / 作者主张 / 支持强度」。
4. **中文为主**：术语首次出现给英文全称与缩写；生物/医学概念要讲清机制与临床意义。
5. **诚实留白**：原文未给出的数字、未开源的代码，标「原文未说明」而非编造。
6. **公式深读（必做）**：Methods 中每个**核心公式**按 [formula-deep-dive-guide.md](references/formula-deep-dive-guide.md) 写符号表 + 逐步推导（每步含原理）；禁止只贴公式不解释。
7. **数据流实例（必做）**：§5 必须用一个**具体样本**（论文 case 或标注为合成的示例）走通输入→预处理→训练/推理→生物学解读，含 shape/格式逐步追踪；见 [dataflow-worked-example-guide.md](references/dataflow-worked-example-guide.md)。

## 融合阅读法（SKMP / 开源蒸馏）

完整来源与分工见 [fused-reading-methods.md](references/fused-reading-methods.md)。写 record 前建议：

| 阶段 | 方法 | 动作 |
|------|------|------|
| 预读 | Keshav Pass 1 | 摘要、标题层级、结论、图题 → 判定模型/数据类 |
| 方法 | methods-reverse-engineer + formula-derivation | §2 有序流水线 + §2.2 公式深读 |
| 实验 | figure-first-paper-reader | §3.5 图→主张表 + 核心图识别 |
| 深读 | Keshav Pass 3 + paper-xray 技术拆解 | §5 单样本复现式数据流 + 隐含假设 |

## 工作流总览

```
1. 定位论文目录 → 确认 full.md、images/、代码
2. 通读摘要+引言+图1 → 判定：模型类 vs 数据类
3. 创建 {Name}record.md 骨架（见 references 模板）
4. 按节填充（每节：读原文 → 写记录 → 必要时插图/表）
5. 自检：路径、缩写、伦理、可重现性清单
6. 向用户汇报完成路径与待确认项
```

## 论文类型判定

| 信号 | 倾向类型 |
|------|----------|
| 新架构/新损失/训练范式、SOTA 对比、消融 | **模型类** → [model-paper-template.md](references/model-paper-template.md) |
| 新数据集/benchmark、采集与标注协议、基线评测 | **数据类** → [dataset-paper-template.md](references/dataset-paper-template.md) |
| 两者并重 | 以**主要贡献**为准；另一类型内容并入对应章节 |

## 生物医学横切要求（每篇必做）

阅读 [bio-medical-checklist.md](references/bio-medical-checklist.md)，在记录中体现：

- 生物学/医学背景与假设
- 数据来源的生物学意义（组织、细胞系、队列、伦理）
- 模型决策的生物学解释与临床可操作性
- 与已知生物学/医学知识的一致性
- 伦理、隐私、偏见与可重现性

## 分步编写 record.md（推荐顺序）

### 阶段 A：骨架（第 1 次写入）

在论文目录创建 `{ModelName}record.md`，仅含各级标题与「待填」占位，按类型选用模板。

### 阶段 B：摘要与背景（第 2–3 次写入）

- §0 摘要与核心任务
- §1 任务/数据背景与生物医学知识

### 阶段 C：方法或数据构建（第 4–6 次写入）

- 模型类：§2 算法与实现（**methods 流水线表** + **§2.2 公式深读** + 架构图引用）
- 数据类：§2–3 构建、质控与统计（**采集→QC→标注 有序步骤表**）

### 阶段 D：实验与验证（第 7–9 次写入）

- 数据集表、指标、对比与消融
- 提取关键表格（Markdown 表格或引用图）
- §3.5 **figure-to-claim 表**（panel 级、支持强度）
- 生物学/临床验证与可解释性

### 阶段 E：流程示例与收尾（第 10+ 次写入）

- §5（模型）或 §5–6（数据）：**具体样本**端到端数据流（shape 逐步追踪 + 复现就绪度）
- §2.2 公式推导补全（与 §5 交叉引用式编号）
- 局限性、未来方向、可重现性
- 删除占位，通读润色

## 图片引用规范

从 `full.md` 复制相对路径，勿改文件名：

```markdown
![图注：统一原子生成框架概览](images/c05788afe84f8021f2ec1f25743b7db7efb07fab4051e1e1e9ea3a9700bb4069.jpg)
```

- 每张图下用 1–3 句说明：**看什么、支持什么结论、与生物学/临床的关系**。
- 实验数据表：优先转写为 Markdown 表；列过多时摘核心列并注明「完整见原文 Table X」。

## 代码分析（若存在）

- 定位训练/推理入口、数据加载、损失与采样
- 说明与论文公式、生物学假设的对应关系
- 标注仓库路径、依赖、是否可复现

## 与其他 skill 协作

| 场景 | Skill |
|------|--------|
| 目录仅有 PDF / 需先下载并转 Markdown | **`paperdown2md`**（推荐一条龙：`PDF` + `full.md` + `images/`）→ 再本 skill 写 record |
| 目录仅有 PDF、已有 PDF 不需下载 | `mineru` 或 `pdf` 先转 Markdown |
| 正式审稿意见 | `peer-review` |
| 从表格/图中抠数值 | `xlsx` / `scientific-data-extraction` |
| 学术搜索与引用格式 | `lightread-cli` |

## 与 paperdown2md 联动（推荐流水线）

**上游**：[`paperdown2md`](https://github.com/Iayce/paperdown2md) 把 arXiv/DOI/链接 → 论文目录下的 `full.md` + `images/`（+ 可选 `.pdf`、代码）。

**本 skill（下游）**：在同一论文目录写 `{ModelName}record.md` 精读笔记。

```
paperdown2md  -o <文献目录> "<标识>"
       ↓  产出 <文献目录>/<论文名>/{pdf, full.md, images/}
aiforbio-paper-reading  →  <文献目录>/<论文名>/{ModelName}record.md
```

触发本 skill 前请确认 `full.md` 与 `images/` 已就绪；若用户只有 PDF/链接，**先提醒并调用 `paperdown2md`**，不要在本 skill 内重复实现下载或 MinerU 转换。

本仓库与 `paperdown2md` 均位于 `skillscreate-workplace`；安装到各 Agent 时运行 `bash scripts/link-skills.sh` 软链接到 `~/.cursor/skills`、`~/.codex/skills`、`~/.lightest/skills`（无需每次 git pull 后手动复制）。

## 完成自检

- [ ] `record.md` 位于**当前论文文件夹**
- [ ] 文件名符合 `{ModelName}record.md`
- [ ] 模型/数据类章节齐全
- [ ] 关键图/表已引用且图注已解读
- [ ] §3.5 含 figure-to-claim 表（可见内容 ≠ 作者主张）
- [ ] §2.2 每个核心公式有符号表 + 逐步推导（每步含原理）
- [ ] §5 含具体样本数据流（≥5 步，含 shape/格式变化）
- [ ] 合成示例已标注，无捏造 p 值/n/样本 ID
- [ ] 缩写首次全称、生物实体已标注
- [ ] 伦理与可重现性已提及
- [ ] 无捏造数值或实验

## 详细模板与清单

- 模型类结构：[references/model-paper-template.md](references/model-paper-template.md)
- 数据类结构：[references/dataset-paper-template.md](references/dataset-paper-template.md)
- 生物医学检查项：[references/bio-medical-checklist.md](references/bio-medical-checklist.md)
- 公式深读：[references/formula-deep-dive-guide.md](references/formula-deep-dive-guide.md)
- 数据流实例：[references/dataflow-worked-example-guide.md](references/dataflow-worked-example-guide.md)
- 图→主张：[references/figure-to-claim-guide.md](references/figure-to-claim-guide.md)
- 融合方法论：[references/fused-reading-methods.md](references/fused-reading-methods.md)

撰写记录时：**先打开对应模板**，按标题逐项填充，勿跳过 §0、§2.2 公式深读与 §5 数据流实例。
