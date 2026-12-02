# 科研技能路由

Builder 只决定三个已安装技能是调用还是不调用。决定调用后，先阅读该技能自己的 `SKILL.md`，再按它执行。不把它们的步骤抄进本文件，不运行个人技能库 inbox 里的源副本。

技能名以当次会话能加载的名字为准：

- `scientific-brainstorming`
- `literature-review`
- `hypothesis-generation`

会话里看不到某个名字时，证据索引记「未加载」和原本的调用理由，Brief 继续写。不把模型记忆里的论文、想法或假说写成那个技能的产出。

用户要求不调用科研技能时，三个都记「未调用：用户要求跳过」，然后继续写 Brief。

## 调用

调用意味着接受该技能自己的工作量、边界和引用要求。Builder 不转述其许可证，也不替它写引用。它要求注明贡献时，按它自己的 `SKILL.md` 处理。

- `scientific-brainstorming`：研究方向还没有定下来，存在多种解释，或需要避免被最初的想法钉死。产出保持为提案，写入 Speculation 或待核对的 Inference。不把候选方向写成结论或 Decision。
- `literature-review`：本次 Brief 依赖可追溯的研究现状、专业概念或知识缺口，并且值得做一轮真实检索。检索结果在来源打开、句子对上之前，不写成 Fact 或 Evidence。不根据标题补结论。
- `hypothesis-generation`：已经有观察、初步结果或一份冻结的现象描述，需要竞争性解释和能把它们区分开的预测。没有这份观察时不调用。产出写入 Hypothesis，并带否定条件。不把假说写成 Fact。

开放探索可以先独立构思，再看文献边界，然后调整假说。这是建议顺序，不是每次都要走完的固定流程。已有问题卡片或用户已经写明研究方向时，不再为了凑齐三个技能去构思新方向，除非用户要求重开方向。

## 不调用

- 工程任务没有需要解释或检验的科学问题时，三个都不调用。点名的系统、框架和仿真器写入 Preference 或约束，不因此变成科研任务。
- 问题、边界和主张类型已经由 Research Question 写清时，不调用 `scientific-brainstorming`，除非用户要重开方向。
- 还没有观察或初步结果时，不调用 `hypothesis-generation`。缺口留在 Unknown。
- 只是知道「以后可能要读文献」时，不调用 `literature-review`。把要核验的问题写入 Unknown 或 Open Question。
- 单篇已经点名的一手材料，指向工作区的 `research` 与 `research-primary-audit`，不把这种阅读叫做 `literature-review`。
- 交通术语需要术语站、ARC-IT 和 HCM 的对照时，指向 `its-concept-card`。用户没有要求厘清概念时，不自动展开卡片。

每次决定都在证据索引里留一行：技能名、调用或不调用、一句理由。调用完成后，补上产出位置。不编造该技能没有写出的论文、数据和实验。

## 与其他技能的边界

`research-question` 负责问题卡片。Builder 可以在 Brief 里写下候选问题，确认前不写入 `Research_Hub/Research_Questions.md`。

`research-critique` 负责检查论证。Brief 草稿不自动送去批判。

`grill-with-docs` 负责第一轮拷问。路由文件不调用它。

`to-spec`、`wayfinder`、`codebase-design` 和 `long-running-dev-waves` 不在本路由里调用。
