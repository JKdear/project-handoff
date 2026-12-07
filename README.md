# project-handoff

跨会话、跨工具（Codex / Comate / TRAE）的项目交接 Skill。解决「换账号、换工具、额度用完、明天再继续」时上下文丢失的问题。

## 触发词

`继续`、`开工`、`收工`、`交接`、`换账号`，或在切换账号/工具前要求保存进度时生效。普通编码任务不会触发。

## 工作方式

- **开工（默认）**：读取 `AGENTS.md` 与 `HANDOFF.md`，git 仓库再运行 `git status` / `git log -10 --oneline`（不是仓库时核对「更新时间」与关键产物的 mtime、哈希），用不超过 10 行复述当前状态、改到一半的内容和下一步第一项，然后从下一步继续，不重新探索已写明的文件。
- **收工**：跑 `HANDOFF.md`「关键文件与命令」里的验证命令并如实记录结果 → 记录版本（git 仓库用 commit，前缀 `[trae]`，未完成的用 wip；不是仓库时在「已完成」追加带日期的条目和关键产物 SHA-256）→ 用 Edit 增量更新 `HANDOFF.md` → 「已完成」超过 15 条时归档到 `HANDOFF_archive.md` → 把「当前占用」置为空闲并更新「更新时间」。
- **阶段完成**：一个可验证产物落地（脚本跑通、测试通过、文件导出、用户确认）即算一个阶段，自动执行收工的第 1–3 步，避免攒多个阶段才提交。只读探索和未验证的改动不算阶段。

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

只写代码里看不出来的信息：当前状态具体到文件和步骤、下一步带可验证的验收标准、已否决的方案写清原因。状态以磁盘文件和校验报告为准，与磁盘冲突时先核实。整体控制在 8000 字符以内，单条不超过 400 字符，细节移到项目文档里再引用。
