# Cross-agent handoff

把 Chat 中已经讨论清楚的任务交给 Codex 或其他 agent，再把交付和验收证据送回原处。适合需要跨对话保留用户决定、原文版本和执行依据的项目。

Chat 把讨论中的取舍写成验收条件。Codex 在项目里读原文、改文件、运行检查。Chat 接回结果后对照原始目标，说明能据此做什么决定，发现差异时给出具体修正要求。

## 在自己的项目使用

1. 下载仓库，将 [cross-agent-handoff 文件夹](skills/cross-agent-handoff/) 整个复制到目标项目的 `.agents/skills/` 下。其他支持 Agent Skills 的工具可使用各自的技能目录。也可以把 [SKILL.md](skills/cross-agent-handoff/SKILL.md) 直接交给能读 Markdown 的 agent。[Codex 技能目录说明](https://learn.chatgpt.com/docs/build-skills)
2. 在 Chat 里试一句：“用 cross-agent-handoff 把刚确认的 v2 清单交给文档项目。请附原文位置，允许编辑预览页并本地验收，回执交回本对话。” 如果 Chat 无法加载技能，就同时附上 SKILL.md。
3. 在已经启动的 Codex 中说：“用 cross-agent-handoff 领取这份派单，核读原文，完成交付并按约定回传。”提供来源对话和消息位置，或双方都能读取的派单文件。
4. 收到回执后，让发起方打开交付并核对最影响用户决定的一条要求。可参考[完整派单与回执](skills/cross-agent-handoff/references/example.md)。

使用原生对话通道需要宿主提供相应的读取、定向发送和读回能力。只有共享目录时，双方可以用项目文件完成相同步骤。没有共同入口时，skill 会生成可手动转交的内容。

## 验证范围

四个隔离场景覆盖了需求取舍、可复跑分析、限定范围的编辑、错误回执退修和重复派单。测试通过独立 Codex CLI 会话模拟规划与审阅角色。跨产品的实际消息可达性取决于各自宿主。[试运行记录](试运行记录.md)
