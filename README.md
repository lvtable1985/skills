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

只装本仓库自己的技能，不碰其他来源、不写其他工具目录。三条命令，任意目录执行：

```bash
# 1. 装一个新技能（dev-新技能名 换成实际名字）
npx skills add https://github.com/lvtable1985/skills --skill dev-新技能名 -g -a codex --copy -y

# 2. 更新一个技能
npx skills add https://github.com/lvtable1985/skills --skill dev-req-author -g -a codex --copy -y

# 3. 更新所有技能
npx skills add https://github.com/lvtable1985/skills --skill '*' -g -a codex --copy -y
```

不要用 `npx skills update`：它会写其他工具目录，还会升级别的来源的技能。

## 维护约定

1. **只在本仓库编辑** `skills/<技能名>/` 下的文档，其他位置的副本一律视为可再生。
2. 改完提交推送后，在各使用地重跑 `npx skills add https://github.com/lvtable1985/skills --skill <技能名> -g -a codex --copy -y` 刷新。
3. 不要手工把本地副本拷回本仓库——版本以本仓库为准。
4. 技能名、目录名、`SKILL.md` frontmatter 的 `name` 三者保持一致。

## 许可

见 [LICENSE](LICENSE)。
