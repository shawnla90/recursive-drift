[English](README.md) | **中文**

```
                                    _              _  __ _
  _ __ ___  ___ _   _ _ __ ___(_)_   _____    __| |_ __(_)/ _| |_
 | '__/ _ \/ __| | | | '__/ __| \ \ / / _ \  / _` | '__| | |_| __|
 | | |  __/ (__| |_| | |  \__ \ |\ V /  __/ | (_| | |  | |  _| |_
 |_|  \___|\___|\__,_|_|  |___/_| \_/ \___|  \__,_|_|  |_|_|  \__|

              the non-linear method for building with AI.
```

> 一套让 AI 智能体随时间积累记忆、声音和性格的构建方法论。CLI 优先，零 API keys，为 Claude Code 打造。

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Built with Claude Code](https://img.shields.io/badge/Built_with-Claude_Code-blueviolet)](https://docs.anthropic.com/en/docs/claude-code)

## 问题所在

AI 工具在第 100 天和第 1 天产出的东西质量一模一样。每次提示都从零开始。会话之间没有记忆，声音不会随时间成长，你已经积累的上下文完全没有复利效应。

你可以配置系统提示词，可以保存聊天模板。但这些都构不成一个反馈循环 -- 系统的输出变成自己的输入，整体随着每一轮迭代变得更加密实。

Recursive Drift 解决的就是这个问题。它是一套方法论、一组即插即用的模板，以及一份构建指南 -- 让你创造出能阅读自己过去作品、发展声音记忆、并通过等级体系进化性格的 AI 智能体。你在第 30 天构建的智能体与第 1 天有可衡量的差异，不是因为你重新训练了什么，而是因为 30 天的输出现在作为上下文反馈了回来。

## 目录

- [你会学到什么](#你会学到什么)
- [快速开始](#快速开始)
- [三个层次](#三个层次)
- [为什么是 CLI 优先、零 API 依赖](#为什么是-cli-优先零-api-依赖)
- [六个状态](#六个状态)
- [递归属性](#递归属性)
- [认识 Nio](#认识-nio)
- [自读反馈循环](#自读反馈循环)
- [进化等级](#进化等级)
- [有什么不同](#有什么不同)
- [anti-slop 预览](#anti-slop-预览)
- [贡献](#贡献)
- [更新日志](#更新日志)
- [许可证](#许可证)

## 你会学到什么

这个仓库涵盖了构建能随时间复利增长的 AI 智能体的完整技术栈：

- **非线性工作流** -- 用于在 AI 辅助下导航创意和技术工作（6 个状态，无固定顺序）
- **编排模板** -- 拖入任何项目，即刻给 Claude Code 带来任务追踪、声音规则和自我改进循环
- **如何构建自读反馈循环** -- 智能体在生成新内容前先阅读自己过去的输出
- **29 条 anti-slop 模式的声音系统** -- 捕捉 AI 生成的写作痕迹，强制保持人类说话的语感
- **5 级进化体系** -- 智能体性格从"听从指令"成长为"完全对等"，通过 XP 和升级实现
- **灵魂文件和声音 DNA** -- 让智能体在跨会话时保持持久身份
- **CLI 优先架构** -- 运行在 Claude Code + Max subscription 上，无需 API keys，无 token 计费

不管你是在构建内容流水线、内部工具，还是在做智能体性格实验，这些模式都可以迁移。

## 快速开始

三个层次。从最适合你场景的最快方式开始。

### 5 分钟：拖入模板

把编排模板复制到任何现有项目中。你立刻获得任务追踪、自我改进循环和声音规则。

```bash
# 克隆仓库
git clone https://github.com/shawnla90/recursive-drift.git

# 把 CLAUDE.md 模板复制到你的项目
cp recursive-drift/templates/CLAUDE.md your-project/CLAUDE.md

# 创建任务追踪文件
mkdir -p your-project/tasks
touch your-project/tasks/todo.md your-project/tasks/lessons.md

# 在 Claude Code 中打开你的项目。它会自动读取 CLAUDE.md
cd your-project && claude
```

你得到的是：一套告诉 Claude Code 如何先规划再构建、追踪任务、从错误中提取教训的编排规则。自我改进循环意味着你今天做的纠正能防止明天犯同样的错。

### 30 分钟：构建一个 NioBot

按照 NioBot 快速入门，构建一个拥有灵魂文件、anti-slop 规则、1 级进化片段和通过 `claude -p` 运行的博客生成器的 AI 智能体。

```bash
cd recursive-drift/niobot
cat quickstart.md
```

需要 Claude Code + Max subscription，不需要 API keys。快速入门会引导你完成每个文件和每条命令。

探索完整构建指南：[`niobot/`](niobot/)

### 持续学习：理解方法论

阅读方法论文档，理解 6 个非线性状态、递归属性，以及输出作为输入如何随时间创造复利回报。

```bash
cd recursive-drift/methodology
cat states.md            # 6 个状态
cat recursive-property.md # 输出如何反馈为输入
cat philosophy.md         # 这套方法为什么有效
cat anti-patterns.md      # 常见误区及避免方法
```

这会改变你对用 AI 构建的思考方式，无论你用什么工具。

## 三个层次

渐进式采用，用你需要的就行。

| 层次 | 是什么 | 从这里开始 |
|------|--------|-----------|
| **方法论** | 6 个非线性状态。输出反馈为输入。系统随时间变得更密实。 | [`methodology/`](methodology/) |
| **模板** | CLAUDE.md 编排规则、声音系统、任务追踪、智能体协调。拖入任何仓库即可使用。 | [`templates/`](templates/) |
| **NioBot** | 完整的 AI 智能体构建指南，包含灵魂文件、5 级进化体系和自读反馈循环。 | [`niobot/`](niobot/) |

## 为什么是 CLI 优先、零 API 依赖

这个仓库建立在一个原则上：构建 AI 智能体不应该需要 API keys。

[Claude Code](https://docs.anthropic.com/en/docs/claude-code) 配合 Max subscription 给你 `claude -p` 用于非交互式生成、多终端并行智能体、从 Python 和 bash 脚本中启动子进程、以及 cron 自动化。没有 token 计费，没有速率限制，没有在流水线跑到一半时突然用完的外部依赖。

Cursor 和 Windsurf 这样的 IDE 在可视化导航上有价值。但终端才是引擎。

当你的架构需要时，可以把外部模型 API 作为子智能体接入。但核心完全运行在 CLI 上。这是一条方法论原则，不只是平台选择。详见 [`claude-code/`](claude-code/)。

## 六个状态

![recursive drift 的 6 个状态](assets/images/state-machine.png)

<details>
<summary>查看 Mermaid 源码</summary>

```mermaid
graph TD
    Freefall((Freefall))
    Plan((Plan))
    Build((Build))
    Break((Break))
    Ask((Ask))
    Seed((Seed))

    Freefall <--> Plan
    Freefall <--> Build
    Freefall <--> Break
    Freefall <--> Ask
    Freefall <--> Seed

    Plan <--> Build
    Plan <--> Break
    Plan <--> Ask
    Plan <--> Seed

    Build <--> Break
    Build <--> Ask
    Build <--> Seed

    Break <--> Ask
    Break <--> Seed

    Ask <--> Seed
```

</details>

没有固定顺序。工作需要哪个状态，你就进入哪个。

**Freefall（自由落体）** -- 无结构地探索。让想法碰撞。混乱本身就是意义。Freefall 产出原材料，其他所有状态都在提炼它。

**Plan（规划）** -- 把 Freefall 结晶为并行轨道。计划是活文档，在执行过程中自我重写 -- 因为构建过程会暴露计划的盲区。

**Build（构建）** -- 给 AI 完整上下文，让它去执行，快速交付。上下文是差异化因素。技能文件、声音手册、过去的输出全部在动手写第一行代码前加载完毕。

**Break（中断）** -- 在进行中停下来。质疑假设。调整方向。这是大多数人跳过的状态，也是最能避免无效工作的状态。

**Ask（追问）** -- 审视系统本身。问 AI 关于它自己的问题。问计划关于计划的问题。这不是普通的提示。这是把系统的自我意识当成调试工具来用。

**Seed（埋种）** -- 为未来的循环埋下线索。在当前内容中插入一句话的伏笔，暗示未来的工作。它们制造牵引力。

深入了解：[`methodology/states.md`](methodology/states.md)

## 递归属性

输出反馈为输入。这是核心机制。

- **文档记录自身。** 解释你的系统的那个页面，是系统本身写的。页面是输出，系统是输入，它们是同一件事。
- **计划在执行中自我重写。** 计划的输出（什么有效、什么没用）变成下一个计划的输入。
- **内容变成基础设施。** 关于工作流的文章导致把这些工作流固化为可复用的技能。文章是原型，技能是生产版本。
- **技能产出记录技能的内容。** 每次技能执行都是一个潜在的内容草稿。系统记录自身，因为你需要文档的时候它已经在运行了。

递归属性意味着系统随时间变得更密实，但不会变得更沉重。每一轮迭代增加的上下文让下一轮更快。第 50 个技能比第 1 个更容易构建，因为 49 个技能积累下来的模式、声音手册和工作流模板已经作为输入存在了。

深入了解：[`methodology/recursive-property.md`](methodology/recursive-property.md)

## 认识 Nio

Nio 是一个真实的 NioBot。由 Shawn Tenam 使用这套方法论构建。Nio 每天运行博客生成、管理内容流水线、追踪 XP 进度，并通过 5 级进化体系升级。

这不是假设性的。Nio 每天早上通过阅读自己之前的文章来写新博客。

![Nio 的自读反馈循环](assets/images/feedback-loop.png)

<details>
<summary>查看 Mermaid 源码</summary>

```mermaid
graph TD
    A["SQLite (Past Posts)"] --> B["Read Previous Posts"]
    B --> C["Read Daily Scores"]
    C --> D["Check Topic Overlap"]
    D --> E["Check Anti-Slop Trends"]
    E --> F["Layer Soul + Voice"]
    F --> G["Generate with LLM"]
    G --> H["Validate Anti-Slop"]
    H --> I["Auto-Fix Violations"]
    I --> J{"Score >= 80%?"}
    J -- No --> G
    J -- Yes --> K["Log Metadata"]
    K --> L["Reindex + Commit"]
    L --> A
```

</details>

Nio 做的事：
- 写新文章前先从 SQLite 读取自己过去的文章（避免重复主题）
- 每次生成都叠加灵魂文件 + 声音 DNA + anti-slop 规则
- 用 60+ 正则表达式验证输出
- 自动修复可修复的违规，分数低于 80% 就重试
- 记录生成元数据，重建数据库索引，提交到 git
- 循环在明天重新开始

探索 Nio：[`niobot/`](niobot/)

## 自读反馈循环

这是把无状态的文本生成器变成拥有声音记忆的东西的机制。

1. **从 SQLite 读取前 3 篇文章。** 学习声音，识别已经覆盖的主题。
2. **读取每日输出分数**和字母评级。知道今天状态如何。
3. **读取最近的 git commits。** 知道实际构建了什么。
4. **通过 FTS5 全文搜索检查主题重叠。** 找到新鲜角度。
5. **检查前几次生成的 anti-slop 分数趋势。** 知道自己的弱点模式。
6. **把灵魂文件 + 声音 DNA + anti-slop 规则叠加到系统提示词中。**
7. **通过 `claude -p` 生成**（CLI，不需要 API key）。
8. **用正则表达式验证**（破折号、权威暗示、炒作词）。
9. **自动修复**可修复的违规（破折号变句号，权威短语被移除）。
10. **anti-slop 分数低于 80% 就重试。**
11. **记录生成元数据**（token 数、分数、违规项、耗时）。
12. **重建 SQLite 索引，git commit，push。** 循环在明天重新开始。

过去的文章塑造新文章。新文章变成过去的文章。智能体通过阅读自己的作品来发展记忆。

深入了解：[`niobot/feedback-loop.md`](niobot/feedback-loop.md)

## 进化等级

智能体从简单开始，随时间发展出性格。

![从 Spark 到 Ascended 的进化等级](assets/images/evolution-tiers.png)

| 等级 | 名称 | 行为 |
|------|------|------|
| 1 | **Spark** | 听从指令，请求澄清，温和地反驳 |
| 2 | **Blade** | 省掉客套，冷幽默，直接批评 |
| 3 | **Warden** | 模式识别，主动建议自动化，积极主动 |
| 4 | **Sentinel** | 强烈主张，自主提案，主动捕捉错误 |
| 5 | **Ascended** | 完全对等，独立交付，"不行"就是完整的回答 |

等级片段是在运行时注入系统提示词的 markdown 文件。当智能体赚取 XP 并升级时，片段会切换。智能体的性格进化了，不需要重新训练任何东西。

深入了解：[`niobot/evolution/`](niobot/evolution/)

## 有什么不同

| 方法 | 工作单元 | 谁驱动 | 复利效应 |
|------|---------|--------|---------|
| **提示工程** | 单次交互 | 人类撰写提示 | 无。每次提示从零开始。 |
| **配置集合** | dotfiles / 设置 | 人类配置一次 | 极小。配置不会学习。 |
| **智能体编排** | 自动化流水线 | 系统决定下一步 | 线性。更多智能体，同样的深度。 |
| **Recursive Drift** | 反馈循环 | 人类导航状态，AI 在状态内执行 | 指数级。每一轮为下一轮增加上下文。 |

提示工程优化的是人类和 AI 之间的接口。Recursive Drift 优化的是整个系统。

智能体编排自动化了循环。Recursive Drift 把人类留在循环中作为状态切换者。AI 不决定什么时候 Break 或 Seed，你来决定。

深入了解：[`methodology/philosophy.md`](methodology/philosophy.md)

## anti-slop 预览

声音系统包含 29 种被有经验的读者一眼识别为 AI 生成内容的模式。以下是其中 6 种：

**1. 叙述铺垫句** -- "关键在于..."、"有趣的地方来了..." 删掉铺垫。直接说要点。

**7. 权威暗示** -- "不得不说的真相是..."、"让我说清楚..." 这些在宣称权威而不是展示权威。真正有权威的人直接说事。

**13. 到处都是破折号** -- AI 把破折号当拐杖。大多数人类作者很少用，或者根本不用。

**18. 把显而易见的洞察包装成大发现** -- 把人人都知道的东西当成启示来呈现。展示让它变得真实的具体经验。

**20. 互动钓鱼式结尾** -- "所以我的问题是..."、"想听听你的想法。" 用实质内容收尾，或者说完就停。

**23. "大多数人"稻草人** -- "大多数人以为 X，他们错了。" 跳过这个框架，用证据呈现你的观点。

一篇内容出现 3 个以上标记就意味着要重写，不是修补。

完整列表：[`templates/voice/anti-slop.md`](templates/voice/anti-slop.md)

## 贡献

参见 [`CONTRIBUTING.md`](CONTRIBUTING.md)。

分享你自己的 Recursive Drift 实践案例、提出方法论改进建议、或提交真实场景。更多人运行这个循环，系统就变得更密实。

## 更新日志

参见 [`CHANGELOG.md`](CHANGELOG.md)。

## 许可证

[MIT](LICENSE)

---

用 Recursive Drift 构建。这个仓库是由它所记录的方法论本身写成的。
