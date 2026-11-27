# project-handoff

跨会话、跨工具（Codex / Comate / TRAE）的项目交接 Skill。解决「换账号、换工具、额度用完、明天再继续」时上下文丢失的问题。

## 触发词

`继续`、`开工`、`收工`、`交接`、`换账号`，或在切换账号/工具前要求保存进度时生效。普通编码任务不会触发。

## 工作方式

- **开工（默认）**：读取 `AGENTS.md` 与 `HANDOFF.md`，运行 `git status` / `git log -10 --oneline`，用不超过 10 行复述当前状态、改到一半的内容和下一步第一项，然后从下一步继续。
- **收工**：跑验证命令并如实记录结果 → 提交（提交信息带 `[trae]` 前缀，未完成的用 wip） → 更新 `HANDOFF.md` → 把「当前占用」置为空闲。
- **阶段完成**：每个阶段结束自动执行收工的第 1–3 步，避免攒多个阶段才提交。

## 目录结构

```
project-handoff/
├── SKILL.md                    # 流程主体
├── README.md
└── assets/
    ├── agents-handoff.md        # 追加到项目 AGENTS.md 的「## 交接」段落
    └── handoff-template.md      # HANDOFF.md 模板
```

## 安装

放到工具的 skills 目录，例如 TRAE：

```bash
git clone <this-repo> ~/.trae-cn/skills/project-handoff
```

其他工具把 `assets/agents-handoff.md` 的内容放到项目 `AGENTS.md` 末尾即可，流程一致。

## 首次在某项目中使用

1. 在项目根目录创建 `AGENTS.md`（或追加「## 交接」段落）。
2. 用 `assets/handoff-template.md` 创建 `HANDOFF.md`，按 git log 和代码现状填写。
3. 之后任何工具直接读 `AGENTS.md` 就能接上流程。

## HANDOFF.md 的写法

只写代码里看不出来的信息：当前状态具体到文件和步骤、下一步带可验证的验收标准、已否决的方案写清原因，整体控制在 200 行以内。
