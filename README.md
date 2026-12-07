# skills

个人研发流程技能（Agent Skills）合集。这里的文档是**唯一权威源**，各机器 / 各项目只安装、不回改。

技能按 [Agent Skills](https://skills.sh) 开放格式组织：每个技能一个目录，内含 `SKILL.md`（frontmatter 里的 `name` / `description` 决定何时触发）与 `使用说明.md`（面向人的使用说明）。

## 技能清单

| 技能 | 定位 | 阶段 |
| --- | --- | --- |
| `dev-req-author` | 把模糊想法引导澄清为持久化需求文档，评审循环至冻结 | 需求（作者侧） |
| `dev-req-reviewer` | 需求文档评审，产出评审结果文件 | 需求（评审侧） |
| `dev-plan-author` | 编写开发计划，评审循环至定稿 | 计划（作者侧） |
| `dev-plan-reviewer` | 开发计划评审，产出评审结果文件 | 计划（评审侧） |
| `dev-code-reviewer` | 交付后代码实况审查，多轮「报告 → 回复 → 核验」循环 | 实现（审查侧） |
| `dev-code-replier` | 收到代码审查报告后的修改、核验与回复 | 实现（开发侧） |
| `dev-impl-deviation` | 实现偏差台账：登记越界改动并收口回计划基线 | 实现（偏差管理） |

## 全链全景

```
dev-req-author ⇄ dev-req-reviewer      需求：引导、评审、冻结
        └─ 冻结交接 ─►
dev-plan-author ⇄ dev-plan-reviewer    计划：编写、评审、定稿
        └─ 定稿交接 ─►
dev-code-reviewer ⇄ dev-code-replier   实现：审查、修改、核验
        ▲
dev-impl-deviation                     实现期偏差登记与收口
```

每对技能都是「作者侧 / 评审侧」配对，纪律写入 `SKILL.md`，换会话不丢。

## 安装与更新

**统一只装到 `~/.agents/skills/`**。其他 AI 工具（cc-switch、Claude Code 等）从这个目录做软链或复制，由各自工具管理，本仓库不直接往它们的目录写。

### 常用命令

| 场景 | 命令 |
| --- | --- |
| 装 / 更新单个技能 | `npx skills add https://github.com/lvtable1985/skills --skill dev-req-author -g -a codex --copy -y` |
| 装 / 刷新全部技能 | `npx skills add https://github.com/lvtable1985/skills --skill '*' -g -a codex --copy -y` |
| 仓库新增技能后安装 | 同上，把 `'*'` 换成新技能名，或直接跑全体那条 |
| 只看仓库里有哪些技能（不安装） | `npx skills add https://github.com/lvtable1985/skills --list` |
| 装到当前项目（仅本项目可用） | 去掉 `-g`，其余参数不变 |

`--skill '*'` 是"重新拉取并覆盖"语义：仓库里改了内容、新增了技能，跑一次就同步，不会删除仓库里已移除的本地技能。

### 参数含义

| 参数 | 作用 |
| --- | --- |
| `-g` | 装到用户目录（`~/.agents/skills/`）而非当前项目 |
| `-a codex` | 显式指定目标 agent；`codex` 的全局目录就是 `~/.agents/skills/`。**必须带**，见下方"为什么不用 update" |
| `--copy` | 装成真实文件副本；不加则是指向缓存的软链。需要被其他工具复制走，所以用 `--copy` |
| `-y` | 跳过交互确认 |

### 为什么不用 `npx skills update`

`skills update` 没有 `-a` 参数，装到哪些目录靠**环境自动探测**。隔离 HOME 实测（2026-12-07）：

```
npx skills update -g -y   →  写入 ~/.agents/skills/dev-req-author
                             并写入 ~/.claude/skills/dev-req-author   ← 不该碰的目录
```

因此本仓库只用 `add -a codex --copy`，让落点唯一。另外三点别踩：

1. **`update -g` 不带 `--source`** 会把台账里其他来源（anthropics/skills、vercel-labs/skills 等）的技能一起升级。
2. **`update -g --discover`** 会把其他来源里未安装的新技能也装进来（实测会拉 anthropics 的 6 个、mattpocock 的 35 个）。
3. **`add` 不带 `-a`** 会弹出 agent 多选，默认勾选历史选过的十几个 agent，等于又散装到各处。

### 前置条件

- 新技能必须按 `skills/<技能名>/SKILL.md` 放好，并**已 push 到远端 `main`**——安装命令读的是 GitHub 上的内容，不是本地工作副本。
- 技能名、目录名、`SKILL.md` frontmatter 的 `name` 三者一致。

## 维护约定

1. **只在本仓库编辑** `skills/<技能名>/` 下的文档，其他位置的副本一律视为可再生。
2. 改完提交推送后，在各使用地重跑 `npx skills add https://github.com/lvtable1985/skills --skill <技能名> -g -a codex --copy -y` 刷新。
3. 不要手工把本地副本拷回本仓库——版本以本仓库为准。
4. 技能名、目录名、`SKILL.md` frontmatter 的 `name` 三者保持一致。

## 许可

见 [LICENSE](LICENSE)。
