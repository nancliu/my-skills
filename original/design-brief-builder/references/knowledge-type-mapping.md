# 知识类型与 Brief 辅助属性

正式知识记录只用工作区已有的七类。定义以 `AGENTS.md` 为准，本文件不改那些名称，也不另起一套分类。

Brief 同时使用两个维度。维度 A 是这条陈述现在的知识类型。维度 B 是它在本次任务里怎么被使用。一条陈述先写入维度 A。只有确实被当作前提、缺口或偏好时，才在维度 B 再记一笔，并指回维度 A 的条目。

## 维度 A：知识类型

- Fact：来源已经打开，句子和来源对得上。
- Evidence：带有来源、能够支持或反驳某个判断的记录。索引了一条资料，只说明它被列入本次索引。它还不因此成为 Fact。要写成 Evidence，仍按 `Research_Hub/Evidence_Entry.md` 和 `research-primary-audit`：来源打开，句子对得上，等级允许。做不到时，索引行保留，局限写「来源未打开」或「引文未核对」，相关陈述不标成 Evidence 或 Fact。
- Hypothesis：可被否定的研究判断，并写明何种结果会否定它。说不出否定结果时，不使用这一类型。
- Inference：写明由哪几条已经列出的证据或事实推出。
- Speculation：尚未检验的设想。模型自己的推理，在核对到来源或实验结果之前，放在这里，或放在待核对的 Inference。
- Decision：用户或项目已经正式确认的取舍，写上限制和复审条件。对话里的建议、技能的推荐、Brief 草稿里的倾向，都还不是 Decision。
- Open Question：已经写成需要回答的问题。

资料互相矛盾时，并列双方和各自来源。不把其中一方收成 Fact。

## 维度 B：辅助属性

辅助属性不是第八、第九、第十种知识类型。

### Assumption

为了继续分析而暂时接受的前提。每条 Assumption 都要指回它现在的知识类型，通常是 Inference、Hypothesis 或 Speculation。

一条 Hypothesis 可以被本次分析暂时当作前提。Hypothesis 仍留在维度 A，Assumption 只表示「本次先按它推进」，并写明这个前提若不成立会影响什么。

说不出依据时，依据记为 Speculation。不要为了让前提看起来可检验，就改标成 Hypothesis。

### Unknown

还没有掌握的信息或知识缺口。它先记为缺口。

缺口被写成一句需要回答的问题时，那句问题同时是 Open Question，并在两处互相引用。缺文件、缺参数、缺一份尚未检索的文献，可以停留在 Unknown，不必都变成问题。

### Preference

用户的倾向、习惯，或点名的框架、模型、仿真器和工具。写上原话或文件位置。

Preference 保持为偏好。用户正式确认之后，另写一条 Decision，附上限制和复审条件。确认前不改写 Preference，也不把它放进硬约束。

## 同一次记录里怎么同时出现

维度 A 的条目使用稳定 ID。维度 B 引用这个 ID，不把同一句话改写成另一种知识类型。

例如：一条陈述是 Speculation。若本次分析暂时按它推进，Assumptions 里引用该 ID，知识类型仍写 Speculation。若它只是用户想用的工具，放进 Preference，不进入 Decision。
