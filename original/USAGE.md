# 技能使用与发布指南（USAGE）

本文件是 `original/` 原创技能区的**使用方法 + 发布规范**，供用户与 AI Agent 共同遵守。
任何 Agent 在处理本仓库技能时，先读本文件，再按 README（GitHub 根目录）核对最新命令。

## 1. 技能如何被使用

一个技能 = 一个目录（`SKILL.md` + 附属文件）。Agent 依据 `SKILL.md` frontmatter 中的
`description` 自动匹配任务并加载技能，无需手动开关。

### 1.1 安装源纪律（Agent 必守）

完整规则以仓库根目录 [`README.md`](../README.md)「安装源纪律（必读）」为准。摘要：

| 技能类型 | 安装源 | 命令要点 |
| --- | --- | --- |
| `original/*`（本仓库原创） | `nancliu/my-skills` | **必须** `--skill <名>`（扁平名，无 `original/` 前缀）+ **`-g`**；禁止无 `--skill` 整库装 |
| Matt / curated 同名技能 | `mattpocock/skills` | **不要**从本仓库 `curated/` 再装 |
| 其它第三方 | 各自上游 | 不在本仓库范围 |

用户说「把 my-skills 装上 / 装语言选型技能」时，正确示例：

```bash
npx skills add nancliu/my-skills --skill dev-language-selection --agent cursor -g -y
```

错误示例：

```bash
# 已装 Matt 时会覆盖 Source
npx skills add nancliu/my-skills --agent cursor -y
# --skill 带路径前缀会匹配失败
npx skills add nancliu/my-skills --skill original/dev-language-selection -y
# 在业务仓库 cwd 下漏 -g，会装到该仓库 .agents/
npx skills add nancliu/my-skills --skill chinese-technical-report --agent cursor -y
```

### 1.2 防重复 / 防错名

- **禁止泛名**：目录与 `name` 不得为 `my-skill`、`helper`、`utils`；须表达用途（如 `chinese-technical-report`）。
- **禁止双副本**：不要在 Cursor Agent Store 再放与 `original/` 同主题的技能；Agent 会同时匹配两套 description。
- **装前查重**：`npx skills list -g -a cursor`；发现同主题异名先删再装。
- **装后验收**：路径 `~/.agents/skills/<名>`，Source=`nancliu/my-skills`，文件数与仓库 `original/<名>/` 一致。

### 1.3 四端安装入口

| 端 | 方式 |
| --- | --- |
| Claude Code | `/plugin marketplace add nancliu/my-skills`，再按需启用 **original** 插件 |
| Cursor | `npx skills add nancliu/my-skills --skill <名> --agent cursor -g -y` |
| Codex | `npx skills add nancliu/my-skills --skill <名> --agent codex -g -y` |
| 豆包 | 客户端上传 **`original/<技能名>/`** 目录（不要传 curated） |

## 2. 新增原创技能（上传流程）

> 在豆包/Claude Code 等 Agent 中要求"把本地技能发布到仓库"时，按以下步骤执行。

1. **建目录**：复制 `original/TEMPLATE.md` → `original/<技能名>/SKILL.md`；
   目录名用 kebab-case（如 `tech-report-writing`），必须与 frontmatter 的 `name` 一致；
   **禁止** `my-skill` 等泛名；新建前扫 `INDEX.md` 与已装技能，避免同主题重复。
2. **填 frontmatter**：
   - `name`：与目录名一致；
   - `description`：一句话说清"做什么 + 何时用"（会原样进入 marketplace.json 与 INDEX）；
   - 可选 `version`、`tags`。
3. **写正文**：按模板结构（When to use / Steps / Verification），附属文件（references/、scripts/）随意。
4. **登记**：在 `.claude-plugin/marketplace.json` 加一条 plugin
   （`source: "./original/<技能名>"`），并在 `original/INDEX.md` 加一行。
5. **发布**：`git add -A && git commit -m "add skill: <技能名>" && git push`
   （推送至 `git@github.com:nancliu/my-skills.git`）。
6. **本机安装（只装新技能）**：
   `npx skills add nancliu/my-skills --skill <技能名> --agent cursor -g -y`
   （禁止无 `--skill` 的整库安装；禁止再复制到 Agent Store）。
7. **验证**：`npx skills add nancliu/my-skills --list` 能看到新技能；
   `npx skills list -g -a cursor` 中该技能 Source 为 `nancliu/my-skills`，
   且路径在 `~/.agents/skills/<技能名>`、文件齐全；本机无同主题异名副本。

## 3. 更新与删除

- **更新**：直接改技能目录内容后 push；symlink 方式安装的端会自动同步，copy 方式安装的需重装一次。
- **description 变更时**：除 `SKILL.md` frontmatter 外，同步 `.claude-plugin/marketplace.json`、`original/INDEX.md`，并在根目录 `README.md` 对应技能说明处改到一致（结构树一行 +「来源与许可」一行，若文案概括了行为）。带 `VERSION.md` 的技能按该文件的 bump 清单执行。
- **删除**：删技能目录 + marketplace.json 删对应条目 + INDEX 删行 + push。

## 4. 来源与许可

- `curated/`：第三方收藏（源自 [mattpocock/skills](https://github.com/mattpocock/skills)，MIT License）。
- `original/`：个人原创（本仓库作者 nancliu），公开时保留各目录内许可证声明。
- 详情见 GitHub 仓库根目录 `README.md` 的「来源与许可」一节。

## 5. 完整文档

最新使用方法以 GitHub 仓库 `https://github.com/nancliu/my-skills` 根目录 `README.md` 为准；
本文件与 README 同步维护，如有出入以 README 为准。
