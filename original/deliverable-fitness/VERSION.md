# Version registry

**Current:** `1.0.0`

只记录本技能的语义化版本，不记录其他技能。

| 版本 | 类型 | 摘要 |
| --- | --- | --- |
| `1.0.0` | major | 十五只蛋的区分、闸门与时机；同一技术步骤只留发明专利、技术秘密、防御性公开之一 |

## 如何升版本

1. 修改 `SKILL.md` 或闸门文件（`patent.md`、`paper.md`、`software.md`、`eggs.md`）。
2. 在上表最上方加一行，并在下方 Changelog 加一节。
3. 把 **Current** 和 `SKILL.md` frontmatter 的 `version` 改成同一版本。
4. 发布到 `nancliu/my-skills` 时，打 annotated tag `v<版本>-deliverable-fitness`，并同步 `original/INDEX.md`、`.claude-plugin/marketplace.json`。`description` 有变化时，同时改根目录 `README.md`。

### 版本类型

- **patch**（`1.0.x`）：澄清措辞、修正文件指针，不改变哪只蛋收下哪个点。
- **minor**（`1.x.0`）：新增一只蛋、一条时机，或一条不改变互斥关系的闸门。
- **major**（`x.0.0`）：改变蛋的互斥关系，或改变「一个点选定一只蛋」的规则。

## Changelog

### 1.0.0

- 区分十五只蛋：规则、论文、技术报告、标准方向、正式标准、技术指南、工法、发明专利、实用新型、外观设计、软件著作权、开源、技术秘密、数据知识产权登记、防御性公开。
- 发明与发明专利是同一只，不单列。科技成果登记和科技奖励不另立点。
- 发明专利、论文、软件著作权分别用 `patent.md`、`paper.md`、`software.md`。其余蛋用 `eggs.md`。
- 每个点给出时机。会公开尚在申请前的方案时，排在申请日之后。
- 同一个技术步骤只保留发明专利、技术秘密、防御性公开中的一只。开源不另立程序点。
