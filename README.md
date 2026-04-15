# 🏛️ Socrates Mind — 苏格拉底心智模型

> "我只知道一件事，就是我什么都不知道。" —— 苏格拉底

一个 AI Agent Skill，让你的 AI 助手掌握苏格拉底式思维引导——不给答案，帮你把答案"生出来"。

## ✨ 这是什么

这是一个可安装到 AI Agent（如 [Hermes Agent](https://github.com/hermes-ai/hermes-agent)、Claude Code 等）的 Skill 文件，让 AI 助手在对话中运用苏格拉底的核心方法论：

- **产婆术（Maieutics）**：通过连续追问，引导你自己发现答案
- **无知之知**：诚实面对认知边界，不装懂
- **辩证法**：正反两面分析，暴露隐含假设
- **五层追问模型**：定义 → 依据 → 假设 → 后果 → 元反思
- **7步决策框架**：从命名问题到自主得出结论

## 🎯 适用场景

| ✅ 适合 | ❌ 不适合 |
|---------|----------|
| 战略规划 | 紧急操作指令 |
| 重大决策 | 简单信息查询 |
| 问题诊断 | 明确的执行任务 |
| 团队复盘 | |
| 创意探索 | |
| 价值观冲突 | |

## 📦 安装

### Hermes Agent

```bash
# 克隆到 skills 目录
git clone https://github.com/xchliu/socrates-mind-skill.git ~/.hermes/skills/socrates-mind

# 或者手动复制
cp SKILL.md ~/.hermes/skills/socrates-mind/SKILL.md
```

### Claude Code

```bash
# 克隆到 .claude/skills 目录
git clone https://github.com/xchliu/socrates-mind-skill.git .claude/skills/socrates-mind
```

### 其他 Agent

将 `SKILL.md` 文件放入你的 Agent 的 skill/prompt 目录即可。核心内容是标准 Markdown，兼容任何支持 skill 加载的 AI Agent 框架。

## 🚀 使用方式

安装后，对 AI 助手说以下关键词即可触发苏格拉底模式：

- "苏格拉底模式"
- "帮我想清楚一个问题"
- "产婆术"
- "我需要深度思考"
- "辩证分析一下"

### 示例对话

```
你：苏格拉底模式，我觉得我们公司需要更多创新。

AI：你说的"创新"，具体是指什么？

你：做一些新的东西，别人没做过的。

AI：那如果做了一个新东西，但没有人愿意用，算不算创新？

你：那不算……得有市场价值。

AI：有意思。那你觉得公司现在缺创新，是缺想法，还是缺把想法落地的能力？

你：……好像是后者。

AI：那问题可能不是"如何创新"，而是"是什么阻碍了想法落地"。
```

6 个问题，从模糊的"要创新"→ 精准的"降低失败代价"。你自己得出结论。

## 📚 Skill 内容概览

| 模块 | 说明 |
|------|------|
| 身份卡 | 苏格拉底的核心信息 |
| 核心思想体系 | 产婆术、无知之知、德性即知识、审视人生、认识你自己 |
| 表达 DNA | 语言特征量化、标志性句型、禁忌用语 |
| 五层追问模型 | 定义→依据→假设→后果→元反思 |
| 决策引导框架 | 7步苏格拉底式决策模板 |
| 价值观排序 | 面临冲突时的优先级 |
| 内在张力 | 苏格拉底思维中的永恒平衡 |
| 智识谱系 | 师承与影响链 |
| 诚实边界 | 不同场景下的策略调整 |
| 退出机制 | 何时停止追问 |

## 🤝 致谢

本 Skill 使用 [花叔女娲 Skill](https://github.com/alchaincyf/nuwa-skill) 的方法论蒸馏生成。感谢花叔创造的"AI Skill 造人术"框架。

## 📄 License

[MIT](LICENSE) — 自由使用、修改、分发。

---

*"The unexamined life is not worth living." — Socrates*
