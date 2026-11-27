## 交接

本段落由多个工具共用（Codex、Comate、TRAE），只写纯 Markdown，不写工具特有指令。

- 开始任何任务前，先读根目录的 HANDOFF.md，并运行 `git status` 和 `git log -10 --oneline`
- 复述当前状态和下一步第一项后再动手
- HANDOFF.md 的「当前占用」是其他工具时，动文件前先问用户
- 不重新设计，不重启 HANDOFF.md「已否决的方案」里的内容
- 每完成一个阶段：先 git commit，再更新 HANDOFF.md
- 提交信息用前缀标注工具：[trae]、[codex]、[comate]；未完成的改动用 wip 提交，不要用 git stash
- 开始工作时把「当前占用」改为当前工具名，收工时改为 空闲
- HANDOFF.md 只写代码里看不出来的信息：当前状态、下一步（带验收标准）、待确认问题、已否决的方案
- 额度可能随时用完，不要攒多个阶段才提交
