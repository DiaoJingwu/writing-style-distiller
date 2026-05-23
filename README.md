# 公众号写作风格蒸馏器

> *"把你的文章喂给 AI，让它用你的经历、观点、语感帮你写。"*

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-Skill-blueviolet)](https://claude.ai/code)
[![AgentSkills](https://img.shields.io/badge/AgentSkills-Standard-green)](https://agentskills.io)

AI 写文章最大的问题不是"写不好"，而是**写得不像你**。

这个 Skill 让你把 10-15 篇存量文章交给 AI，AI 通读、提取、归纳，直接生成一个专属写作助手——不只是模仿句式，而是还原你的经历、观点、语感和表达节奏。**你提供文章，AI 干活，你审核结果。**

[安装](#安装) · [使用](#使用) · [效果示例](#效果示例) · [推荐配置](#推荐配置) · [项目结构](#项目结构)

---

## 安装

> Claude Code 从 git 仓库根目录的 `.claude/skills/` 查找 skill。

```bash
# 安装到当前项目
mkdir -p .claude/skills
git clone https://github.com/DiaoJingwu/writing-style-distiller .claude/skills/writing-style-distiller
```

---

## 使用

在 Claude Code 中输入：

```
/writing-style-distiller
```

按提示完成 4 个阶段：采样 → AI 提取归纳 → 生成 Skill → 测试迭代。

蒸馏完成后，用 `/{你的代号}` 即可调用你的专属写作助手。

---

## 推荐配置

### 模型选择

蒸馏过程涉及一次性阅读 10-15 篇文章并归纳特征，建议使用**大上下文窗口模型**：

| 模型 | 上下文窗口 | 推荐场景 |
|------|----------|---------|
| **Claude Opus 4.7** | 1M tokens | 蒸馏 + 日常写作 |
| **DeepSeek** | 1M tokens | 蒸馏（性价比高） |
| **OpenAI Codex** | 1M tokens | 蒸馏 + 日常写作 |

1M 上下文窗口可以一次性加载全部样本文章 + 模板 + 参考文档，避免分批处理导致归纳不准确。

### 搜索工具

生成的写作助手在涉及电影、书籍、新闻等公开资料（尤其是近期内容）时，建议配置高级搜索工具获取准确信息：

| 工具 | 用途 | 安装命令 |
|------|------|---------|
| **Tavily** | AI 原生搜索，适合研究型写作 | `claude mcp add -s user -t http tavily-remote-mcp "https://mcp.tavily.com/mcp/?tavilyApiKey=你的Key"` |
| **Exa** | 语义搜索，适合查找特定内容 | `claude mcp add -s user -t http exa "https://mcp.exa.ai/mcp?exaApiKey=你的Key"` |

> 这些工具让写作助手能查到最新的电影票房、书籍评分、热点事件等公开数据，而不是依赖训练数据中的过时信息。

---

## 效果示例

### 输入

虚构作者 **小明** — 28 岁北漂程序员转行自由职业，INTJ，嘴硬心软型。

提供 12 篇公众号文章，主题涵盖：离职日记、自由职业生存报告、读书笔记、城市观察。

### 输出

蒸馏后，小明的写作助手能写出这样的文章：

> **标题**：裸辞第 100 天，我后悔了吗？
>
> **正文节选**：
>
> 自由职业的第 100 天。没有想象中那么自由，也没有想象中那么穷。
>
> 上个月接了一个项目，甲方改了 7 版需求。第 7 版和第 1 版一模一样。我盯着屏幕看了五分钟，没有说话。
>
> 不是因为愤怒。只是想起上班时也是这样，只是那时候不用自己催款。
>
> 很多人问我：后悔吗？
>
> 说不后悔是假的。每个月总有那么两三天，特别怀念固定工资打到卡上的感觉。但你要问我要不要回去上班——
>
> 不了。不是因为上班不好，是因为我终于知道自己想要什么样的生活了。
>
> 这种"知道"，只有出来了才能知道。

> *以上文章由小明的 AI 写作助手根据其素材库和风格规则生成。*

完整的 Example 文件见 [`Example/`](Example/)，包含虚拟作者"小明"蒸馏后的 `self.md`、`persona.md`、`SKILL.md`、`meta.yaml`。

---

## 核心设计

### 双层架构

| 层 | 问题 | 类比 |
|----|------|------|
| Part A 素材库 | 写什么（经历、故事、观点） | 食材 |
| Part B 风格规则 | 怎么写（语感、节奏、结构） | 菜谱 |

### Part B 的规则分层

| 层 | 名称 | 内容 | 优先级 |
|----|------|------|--------|
| Layer 0 | 硬规则层 | 写作红线 | 最高 |
| Layer 1 | 身份层 | 人设锚点 | |
| Layer 2 | 表达风格层 | 句式、节奏、词汇 | |
| Layer 3 | 情感模式层 | 基调、情绪曲线 | |
| Layer 4 | 内容选择层 | 标题、开头、骨架 | |
| Layer 5 | 纠正层 | 作者反馈修正 | 最高 |

冲突时上层覆盖下层。Layer 5 > Layer 0 > Layer 4 > Layer 3 > Layer 2 > Layer 1。

### 进化机制

| 模式 | 触发 | 行为 |
|------|------|------|
| 新文章追加 | 作者发来新文章 | 提取增量 → 追加不覆盖 → 报告变更摘要 |
| 对话纠正 | "这里不像我" | 写入纠正规则 → 立即生效 |
| 版本回滚 | "回滚到上一版" | 展示版本列表 → 恢复 → 自动存档 |

---

## 工作流（4 阶段）

1. **采样** — 作者提供 10-15 篇代表性文章。不需要问任何问题
2. **AI 提取归纳** — AI 通读所有文章，静默提取 Part A 素材库 + Part B 风格规则，交叉验证后归纳
3. **生成 Skill** — AI 汇编为完整的 SKILL.md（含素材库 + 风格规则 + 写作工作流）
4. **测试迭代** — 出测试稿 → 收集反馈 → 纠正 → 再测

---

## 项目结构

```
writing-style-distiller/
├── SKILL.md                    # Skill 入口
├── assets/
│   └── skill-template/         # 生成 Skill 的模板
│       ├── SKILL.md.template   #   完整写作助手模板
│       ├── self.md.template    #   Part A 素材库模板
│       ├── persona.md.template #   Part B 风格规则模板
│       └── meta.yaml.template  #   元数据模板
├── references/                 # 参考文档
│   ├── extraction-worksheet.md #   AI 内部分析框架（12 个提取维度）
│   ├── layered-persona.md      #   规则分层详解
│   └── evolution-mechanism.md  #   进化机制详解
├── Example/                    # 脱敏示例（虚拟作者"小明"）
│   ├── SKILL.md               #   生成的完整写作助手
│   ├── self.md                #   素材库
│   ├── persona.md             #   风格规则
│   └── meta.yaml              #   元数据
├── LICENSE
└── README.md
```

---

## 适用场景

- 公众号写作者想有一个"像自己"的 AI 写作搭档
- 需要日更或高频产出，在累/不想写时用 AI 辅助出稿
- 想把自己多年积累的文章"结构化"成一个可调用的写作系统
- 任何有大量个人文章、想让 AI 用自己的风格辅助写作的创作者

---

## 注意事项

- **文章质量决定还原度**：10-15 篇覆盖多种类型的文章 > 5 篇同质化文章
- 建议优先提供：
  1. **高互动文章** — 最能代表读者认可的"你"
  2. **个人经历型** — 素材库的主要来源
  3. **观点输出型** — 暴露价值观和决策模式
  4. **不同时期的文章** — 捕捉风格演变
- 这是一个写作辅助工具，不是替你写作的工具——最终判断权永远在你手里
- 你的风格会变，这个 Skill 会跟着你的新文章一起进化

---

## 致敬

本项目双层架构的灵感来源于：

- **[自己.skill](https://github.com/notdog1998/yourself-skill)** （by notdog1998）— 首创"自我记忆 + 人格模型"的双层结构，将人蒸馏为 AI Skill
- **[同事.skill](https://github.com/titanwings/colleague-skill)** （by titanwings）— 首创"把人蒸馏成 AI Skill"的双层架构

写作风格蒸馏器将双层架构从"人格蒸馏"迁移到"写作风格蒸馏"场景：Part A 素材库对应写作者的自我记忆，Part B 风格规则对应写作风格的结构化解构。

本项目遵循 [AgentSkills](https://agentskills.io) 开放标准，兼容 Claude Code。

---

> "你并非一个固定的人设，而是一连串正在发生的写作选择。"
>
> 这个 Skill 不会替你写作。它只是把你从大脑导出到 Markdown，完成一次格式转换。
>
> 你可以不同意它，可以纠正它，可以在下一个版本覆盖它。
>
> **你的文章，你的风格，你的 AI 写作搭档。**

MIT License © [DiaoJingwu](https://github.com/DiaoJingwu)
