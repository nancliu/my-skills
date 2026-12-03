# Version registry

**Current:** `1.1.0`

只记录本技能的语义化版本。

| 版本 | 类型 | 摘要 |
| --- | --- | --- |
| `1.1.0` | minor | 合并 Grill 时对齐正文；点名词条并列定义；移交时只改冲突命名句；词义问题先于范围问题；批准时说明下一轮 Grill 的条件；四份文件版本和状态保持同一句 |
| `1.0.0` | initial | 可选 Design Brief：三类 Brief、七类知识类型、三个辅助属性、科研技能路由、第一轮 Grill 交接 |

## 如何升版本

1. 修改 `SKILL.md` 或 `references/`、`templates/` 中会改变执行结果的文件。
2. 在上表最上方加一行，并在下方 Changelog 加一节。
3. 把 **Current** 和 `SKILL.md` frontmatter 的 `version` 改成同一版本。
4. 发布到 `nancliu/my-skills` 时，同步 `original/INDEX.md`、`.claude-plugin/marketplace.json`。`description` 有变化时，同时改根目录 `README.md`。
5. 打 annotated tag `v<版本>-design-brief-builder`。

### 版本类型

- **patch**（`1.0.x`）：澄清措辞、修正文件指针。不改变何时写 Brief、何时调用科研技能、何时标 Approved。
- **minor**（`1.x.0`）：新增可选章节、交接字段，或一条不改变「Brief 可选」的路由条件。
- **major**（`x.0.0`）：把 Brief 改成强制环节，改掉工作区七类知识类型的用法，或开始在本技能里写技术方案。

## Changelog

### 1.1.0

- 合并 Grill 结论时，改写会被下一步执行的句子，使它们与最新 Decision 一致。旧句改掉，或标明「Grill 前的句子」。
- 问题句里的词若出现在已点名的术语表或命名真源，只读这些词条。两句定义并列，并作为 Grill 的第一问。
- 用户要求移交外部仓库时，先列出命名真源、术语表和表征包的冲突。只改冲突的命名句。
- 交接里，词义冲突先于使用该词的范围问题。
- 批准时说明：第一轮 Grill 在共同理解被确认时结束；下一轮只在对照结果可能推翻已确认 Decision 时再开。
- 四份产物的版本号和状态写成同一句。

### 1.0.0

- 可选的 Design Brief。用户未要求且未接受时不写文件。普通局部开发、明确跳过、已有充分设计输入时不生成第二份 Brief。
- 三种类型：Research、Engineering、Hybrid。Hybrid 单独写科学问题与工程问题如何互相约束。
- 知识记录沿用 Fact、Evidence、Hypothesis、Inference、Speculation、Decision、Open Question。Assumption、Unknown、Preference 只作辅助属性。
- 按需调用 `scientific-brainstorming`、`literature-review`、`hypothesis-generation`。调用前读该技能自己的 `SKILL.md`。纯工程不调用。
- 产出 Brief、证据索引、开放问题和第一轮 `grill-with-docs` 交接。不自动开始拷问，不写技术方案。
- 状态为 Draft、Ready for Grill、Reviewed、Approved。Approved 只在用户明确批准后使用。
