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
3. 运行 `git status` 和 `git log -10 --oneline`，检查未提交的改动和 wip 提交。不是 git 仓库时跳过，并提醒用户初始化。
4. 用不超过 10 行复述：当前状态、改到一半的内容、下一步第一项。
5. HANDOFF.md 的「当前占用」是其他工具时，动文件前先问用户。
6. 把「当前占用」改为 trae，然后从下一步第一项继续。不重新设计，不重启「已否决的方案」里的内容。

## 收工

1. 运行 AGENTS.md 中列出的验证命令，把结果如实写入 HANDOFF.md（通过、失败、没跑）。
2. git commit：提交信息以 [trae] 开头，未完成的改动用 wip。不要用 git stash。提交失败时如实说明，不要说成已提交。
3. 更新 HANDOFF.md 的「已完成」「当前状态」「下一步」「待确认问题」。
4. 把「当前占用」改为 空闲。

## 阶段完成时

会话中每完成一个阶段，不需要用户要求，执行「收工」的第 1 到 3 步，然后继续工作。

## HANDOFF.md 的写法

只写代码里看不出来的信息：

- 当前状态写具体到文件和步骤，例如“某文件的某函数改了一半，当前编译不过”
- 下一步拆成小任务，每项带可用命令验证的验收标准
- 已否决的方案写方案和原因，避免新会话重走
- 整体控制在 200 行以内，细节移到项目文档里再引用
