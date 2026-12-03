---
name: design-brief-builder
version: 1.1.0
description: >-
  把复杂任务的问题空间整理成可选的 Design Brief，并准备第一轮 grill-with-docs 交接。
  在用户要求创建、修订、合并 Grill 结论或检查 Design Brief 时执行。
  对复杂科研、跨专业工程或核心架构可以建议一次；用户未接受前不写文件。
  用户跳过、普通局部开发，或已有充分设计文档时，沿用 Workflow_RnD，不生成 Brief。
  不把 Brief 当作研发准入，不生成技术方案。
---

# Design Brief Builder

当前版本 1.1.0。升版本时同时改 frontmatter 的 `version` 和 [VERSION.md](VERSION.md)。

Brief 定义问题空间。科研仍从 Research Question 开始，工程仍从场景或需求开始。不做 Brief 时，Workflow_RnD 的后续步骤不变。

本技能不修改 `AGENTS.md`、`Workflow_RnD/`、问题索引、Sprint 和路线图，也不修改已有技能。

## 何时执行

用户明确要求创建、修订、合并 Grill 结论，或检查已有 Brief。

用户提出复杂科研、跨专业工程或核心架构，但没有提到 Brief：用一两句说明可以做，然后等待。不创建目录。

## 何时停止

下面几种情况在创建或修改 `design/briefs/` 之前结束。

- 用户明确跳过。科研指回 Research Question，工程指回场景或需求。
- 普通局部开发，例如修改一个已经写明的函数、补一条已经确定的校验。不建议做 Brief。
- 已有充分的设计输入。给出路径，继续使用它。用户要求补充或检查时，才修订那一份，不另起一份。

完成标准：属于停止分支时，没有新的 Brief 目录，也没有改写已有 Brief。

## 步骤

### 1. 确认这次要写还是要查

创建、修订、合并 Grill、检查就绪，四者取一个。

检查就绪时，只阅读已有 Brief 并报告：状态、BLOCKED 项、可能推翻问题定义的开放问题，「下一阶段设计任务要求」有没有写成选定方案。不调用外部模型，不把状态改成 Approved。

完成标准：四者居其一。检查就绪时不写新文件。

### 2. 确定类型

阅读 [references/brief-types.md](references/brief-types.md)。选择 Research、Engineering 或 Hybrid，写一句理由。用户指定类型时采用用户的类型。

科研任务从已有 Research Question 起。卡片已经存在时读取卡片，沿用边界，不改卡片。还没有卡片时，Brief 里只放候选问题，并注明索引仍由 `research-question` 在用户确认后处理。

工程任务从场景、使用者和范围外起。这三项都空着时，不编造场景。问题定义标 BLOCKED，只提一个问题，其余章节写「尚无」。

完成标准：恰好一个类型和一句理由。类型不确定时已向用户提问并停止。

### 3. 按相关性收集材料

先用用户本次给出的材料。再按 [references/brief-types.md](references/brief-types.md) 的材料规则选择文件。不扫描整个仓库。旧方案只进入证据索引，不写成当前 Decision。外部路径只记录，不在工作区外改文件。

完成标准：Brief 里列得出实际读过的路径。没读到的内容写「本次未发现」。已点名的术语表或命名真源里，问题句用到的词都读过；同一词的两句定义并列，并标成 Grill 的第一问。

### 4. 写专业知识

每个领域写它和当前问题的关系，并归入已有基础、需要调查、可能遗漏、会影响正确性的专业约束。只写学科名则这一节不算完成。

完成标准：已写的每个领域都有关系和归属。没有领域时写「本次未发现」，不从别的任务抄示例。

### 5. 决定科研技能

阅读 [references/skill-routing.md](references/skill-routing.md)。对 `scientific-brainstorming`、`literature-review`、`hypothesis-generation` 分别做出调用、不调用或未加载。

决定调用后，先读那个技能自己的 `SKILL.md`，再按它执行。不调用时不编造它的产出。

完成标准：证据索引里三个技能各有一行决定和一句理由。

### 6. 写草稿

阅读 [references/knowledge-type-mapping.md](references/knowledge-type-mapping.md)，以及与类型对应的一份模板：

- Research：[templates/research-brief-template.md](templates/research-brief-template.md)
- Engineering：[templates/engineering-brief-template.md](templates/engineering-brief-template.md)
- Hybrid：[templates/hybrid-brief-template.md](templates/hybrid-brief-template.md)

同时使用：

- [templates/evidence-index-template.md](templates/evidence-index-template.md)
- [templates/open-issues-template.md](templates/open-issues-template.md)

产物写到 `design/briefs/<ascii-slug>/`。slug 用短英文。与已有目录撞名时，修订就地更新并追加修订记录；新任务则换 slug。不覆盖无关 Brief。

产物不包含模板里的填写纪律。空章节写「尚无」或「本次未发现」。日期写「日期未核对」，除非用户当次给出日期。

知识类型只用 Fact、Evidence、Hypothesis、Inference、Speculation、Decision、Open Question。Assumption、Unknown、Preference 只作为辅助属性，并指回知识类型条目。

完成标准：四份文件互相链接，并且写着同一个版本号和同一个状态。下一阶段设计任务要求没有选定架构。

### 7. 做质量门

阅读 [references/quality-gate.md](references/quality-gate.md)。八项都标 PASS、PARTIAL 或 BLOCKED，各附一句依据。BLOCKED 先查已读材料；没有答案时留下一个澄清问题。

完成标准：质量报告在 Brief 末尾，八项都有标记。

### 8. 准备第一轮交接

按 [templates/grill-handoff-template.md](templates/grill-handoff-template.md) 写 `grill-handoff.md`，填入本次路径和要拷问的问题。BLOCKED 项放在拷问列表前面。四份文件互相链接。

状态改为 Ready for Grill。用户只要草稿时保持 Draft，交接文件仍然写好。

用户没有明确要求现在开始拷问时，写完交接即停止，不调用 `grill-with-docs`。

用户明确要求现在开始时，把交接文件作为输入，按 `grill-with-docs` 执行。本轮只澄清问题。不写技术方案，不把 Preference 收成 Decision，不在用户未要求时创建 `GLOSSARY.md` 或 `docs/adr/`。

完成标准：`grill-handoff.md` 含一段可直接使用的启动说明。未获要求时没有开始 Grill。

## 修订与批准

合并 Grill 结论时，更新知识类型、辅助属性、开放问题和修订记录，状态改为 Reviewed。同时改写正文里会被下一步直接执行的句子，使它们与最新 Decision 一致。冲突的旧句改掉，或在该句末尾标明「Grill 前的句子」并指向新的 Decision。背景里已经发生过的事实可以保留，不把它们写成当前操作指令。

四份文件里的版本号和状态写成同一句。升版本时一起改。

用户明确批准后才改为 Approved。没听到批准，不使用 Approved。

批准时告诉用户：第一轮 Grill 在共同理解被确认时结束。下一轮只在新的对照结果可能推翻已确认 Decision 时再开。

修订记录只增加版本序号，例如 v2。不删除已确认的 Decision。发现与已确认 Decision 冲突时，并列写下，请用户决定。只把正文对齐到已经确认的 Decision 时，状态保持不变。

## 移交外部仓库

用户要求把已批准的 Brief 写入外部研究仓库时才做。先列出命名真源、术语表和表征包三处与 Decision 的冲突，再落笔。

命名真源和术语表里，与已批准用语冲突的句子改成 Decision 的用词。旧称留一条，标明不再用于新句。计算规则、字段和「是否已经完成」保持不动，除非用户单独要求修改。

移交之后，把副本路径写进 Brief，并改掉「本次不改外部仓库」这类已经失效的句子。四份文件的版本号和状态仍保持同一句。

## 产物

```text
design/briefs/<ascii-slug>/
├── design-brief.md
├── evidence-index.md
├── open-issues.md
└── grill-handoff.md
```

证据索引只服务这一次 Brief。它不代替证据卡片、审计日志或 Research Hub。用户没有要求沉淀时，不把索引复制到那些位置。
