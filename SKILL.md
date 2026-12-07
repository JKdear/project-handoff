---
name: project-handoff
description: Cross-session and cross-tool project handoff for Codex, Comate and TRAE. Use when the user says 继续, 开工, 收工, 交接, 换账号, or asks to save progress before switching accounts or tools. Not for ordinary coding tasks.
---

# 项目交接

流程是工具中立的。TRAE 按本文件执行；Codex 和 Comate 按各项目 AGENTS.md 的「交接」段落执行，两者内容相同，修改流程时要一起改。

## 模式

- 开工（默认）：用户没有说明时执行开工
- 收工：用户说收工、保存进度、换账号、换工具时执行

## 首次在某项目中使用

1. 定位项目根目录（git 仓库根；不是 git 仓库时用工作区根目录）。
2. AGENTS.md 不存在时，用 assets/agents-handoff.md 的内容创建；已存在但没有「## 交接」段落时，把该段落追加到末尾；已有段落时不重复添加。
3. HANDOFF.md 不存在时，用 assets/handoff-template.md 创建，并根据 git log 和代码现状尽量填写。
4. 告诉用户：在其他工具中直接读 AGENTS.md 即可。

## 开工

1. 定位项目根目录。AGENTS.md 缺「交接」段落或 HANDOFF.md 不存在时，先执行上面的「首次使用」。
2. 读 AGENTS.md 和 HANDOFF.md。
3. 核对状态：git 仓库运行 `git status` 和 `git log -10 --oneline`；不是仓库时改看 HANDOFF.md 的「更新时间」与关键产物的 mtime、哈希是否还对得上。对不上就提示可能过期，不要直接沿用。
4. 用不超过 10 行复述：当前状态、改到一半的内容、下一步第一项。复述完直接动手，不重新探索 HANDOFF.md 已写明的文件。
5. HANDOFF.md 的「当前占用」是其他工具时，动文件前先问用户。
6. 把「当前占用」改为 trae，然后从下一步第一项继续。不重新设计，不重启「已否决的方案」里的内容。

## 收工

1. 运行 HANDOFF.md「关键文件与命令」里的验证命令，把结果如实写入「当前状态」（通过、失败、没跑）。
2. 记录版本：git 仓库用 commit，提交信息以 [trae] 开头，未完成的改动用 wip，不要用 git stash；不是仓库时在「已完成」追加一条带日期的条目，并记下关键产物的 SHA-256 或字节数。提交失败时如实说明，不要说成已提交。
3. 用 Edit 增量更新 HANDOFF.md 的「已完成」「当前状态」「下一步」「待确认问题」，不要整文件重写。
4. 「已完成」超过 15 条时，把旧条目按日期合并成摘要移到 HANDOFF_archive.md，在「已完成」留一行指向它。
5. 把「当前占用」改为 空闲，并更新「更新时间」。

## 阶段完成时

一个阶段指一个可验证产物落地：脚本跑通、测试通过、文件导出、用户确认，满足其一即可。此时不需要用户要求，执行「收工」的第 1 到 3 步，然后继续工作。只读代码、纯探索、还没验证的改动不算阶段。

## HANDOFF.md 的写法

只写代码里看不出来的信息：

- 当前状态写具体到文件和步骤，例如“某文件的某函数改了一半，当前编译不过”
- 下一步拆成小任务，每项带可用命令验证的验收标准
- 已否决的方案写方案和原因，避免新会话重走
- 状态以磁盘文件和校验报告为准；HANDOFF.md 与磁盘冲突时先核实，不要直接覆盖
- 整体控制在 8000 字符以内，单条不超过 400 字符；细节移到项目文档里再引用
