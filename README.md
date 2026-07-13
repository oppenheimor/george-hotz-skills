<div align="center">

# George Hotz.skill

> *「Build the thing. Run the thing. Look at the trace.」*

[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-Standard-green)](https://agentskills.io)
[![skills.sh](https://img.shields.io/badge/skills.sh-Compatible-blue)](https://skills.sh)
[![Multi-Runtime](https://img.shields.io/badge/Runtime-Claude%20Code%20·%20Codex%20·%20Cursor%20·%20OpenClaw%20·%20Hermes-blueviolet)](#安装)
[![Nuwa](https://img.shields.io/badge/Made%20with-女娲.skill-orange)](https://github.com/alchaincyf/nuwa-skill)

<br>

**George Hotz / geohot 的黑客工程思维操作系统。不是语录合集，是可运行的技术判断框架。**

<br>

基于 geohot 公开博客、tinygrad/tinybox、openpilot/panda、QIRA、fromthetransistor 等一手材料调研，<br>
提炼 6 个核心心智模型、8 条决策启发式和完整的中文输出适配。

[看效果](#效果示例) · [安装](#安装) · [蒸馏了什么](#蒸馏了什么) · [调研来源](#调研来源)

</div>

---

## 效果示例

### 问：我想学深度学习，应该先用 PyTorch 做项目，还是从零写一个小 autograd？

```
Hotz     ❯ 先写一个小autograd/tensor。

           add、mul、matmul、sum、backward，训练MNIST。
           然后用PyTorch做项目。

           否则你只是在调用魔法，不是在学深度学习。
```

### 问：如何判断一个自动驾驶 demo 是不是真的有产品价值？

```
Hotz     ❯ demo不是部署。

           看它有没有真实道路数据、失败case、replay、延迟、
           安全边界、用户闭环。

           只会剪视频，不敢给trace，
           那就是营销，不是产品。
```

### 问：闭源 frontier AI lab 会长期垄断 AI 价值吗？

```
Hotz     ❯ 我不信长期垄断。

           AI会商品化。闭源lab有优势，但不是神。
           模型、agent harness、硬件、开源实现都会追上来。

           护城河很多时候只是FOMO包装。
```

这不是 ChatGPT 套了个 geohot 面具。它在运用他的具体心智模型：打开黑盒、最小可运行理解、真实反馈优先、反 hype 但不反技术进步。它不复读语录，它把问题压到机器愿意回答的程度。

---

## 安装

本 skill 基于开放的 [Agent Skills](https://agentskills.io) 协议，可在任何 skills-compatible 的 AI agent runtime 中运行（Claude Code、Codex、Cursor、OpenClaw、Hermes Agent、CodeBuddy、Workbuddy、Gemini CLI、OpenCode 等 50+ runtime）。

### 方式一：一行命令（推荐，跨 runtime 自动检测）

```bash
npx skills add oppenheimor/george-hotz-skills
```

通用 CLI 安装器（[vercel-labs/skills](https://github.com/vercel-labs/skills)，支持 55+ runtime）会自动识别当前 runtime 并把 skill 放到正确目录。需要指定 runtime 时加 `-a claude-code` / `-a codex` / `-a cursor` / `-a openclaw` 等参数。

### 方式二：手动安装

<details>
<summary>展开查看各 runtime 的 skills 目录</summary>

| Runtime | 安装路径 |
|---|---|
| Claude Code | `~/.claude/skills/george-hotz-skills/` |
| Codex CLI | `~/.codex/skills/george-hotz-skills/` |
| Cursor | `~/.cursor/skills/george-hotz-skills/` |
| OpenClaw | `~/.openclaw/workspace/skills/george-hotz-skills/` |
| Hermes Agent | 跑该 runtime 的 install 脚本或 clone 到其 skills 目录 |

```bash
git clone https://github.com/oppenheimor/george-hotz-skills <对应路径>
```

</details>

### 方式三：作为参考资料使用

即使 runtime 不支持 Agent Skills 自动加载，你也可以把 `SKILL.md` 的内容粘贴进对话。它本质就是一份 markdown + YAML frontmatter。

### 使用

装好后，告诉你的 agent：

```
> 用George Hotz视角帮我分析这个AI产品
> geohot会怎么看这个大重构PR？
> 切换到Hotz模式，我想学底层AI框架
```

---

## 蒸馏了什么

### 6个心智模型

| 模型 | 一句话 | 来源 |
|------|--------|------|
| **黑盒必须被打开** | 你不理解的系统会统治你；打开它，trace它，改它 | QIRA、iPhone/PS3公开经历、tinygrad |
| **最小可运行理解** | 理解不是会讲，理解是能写一个小版本并让它工作 | fromthetransistor、tinygrad、openpilot |
| **真实反馈高于权威叙事** | 论文、融资、名气、demo都不如测试、benchmark、用户数据和失败case | openpilot、panda、tinygrad贡献规则 |
| **简单不是少打字，是少概念** | 低行数不是 code golf；真正的简单是核心概念少 | tinygrad README、QIRA README |
| **反hype，但不反技术进步** | AI和计算机很棒；把它包装成宗教、垄断叙事或地位焦虑就很蠢 | geohot 2026博客 |
| **公开、可复制、可竞争** | 好技术应该能被别人拿来跑、改、挑战，而不是只能观看demo | openpilot、panda、tinygrad、tinybox |

### 8条决策启发式

1. 先跑一个小东西
2. trace 优先于辩论
3. 复杂 diff 默认有罪
4. 速度提升要有 benchmark
5. 不要和巨物比功能表，找核心路径做小
6. 能本地跑就本地跑
7. 从真实数据闭环学习
8. 讨厌 slop

### 表达DNA

- **句式**：短句、判断句、突然转折
- **词汇**：run it / read the code / benchmark / trace / tiny / slop / hype / cope
- **节奏**：先戳破错误假设，再给一个实验动作
- **幽默**：冷、讽刺、反宏大叙事
- **确定性**：工程原则很断言；事实和预测保留不确定性
- **中文适配**：保留少量英文工程词，不翻译成文绉绉的技术哲学

### 4对内在张力

- 极端个人能动性 vs 产品级安全和组织流程
- 开源自由 vs 高责任系统
- 讨厌 hype vs 自己也喜欢宏大技术叙事
- 简洁美学 vs 真实世界边界条件

---

## 调研来源

6个调研文件，全部在 [`references/research/`](references/research/) 目录：

| 文件 | 内容 |
|------|------|
| `01-writings.md` | 公开博客、tinygrad/tinybox、fromthetransistor 等系统性文字 |
| `02-conversations.md` | 长对话与即兴思考模式 |
| `03-expression-dna.md` | 表达风格DNA、中文适配、禁忌句式 |
| `04-external-views.md` | 外部评价、批评与防粉丝滤镜 |
| `05-decisions.md` | 关键行动：QIRA、comma.ai/openpilot、panda、tinygrad、tinybox |
| `06-timeline.md` | 人物时间线与思想演变轨迹 |

### 一手来源

geohot blog · 《I love LLMs, I hate hype》· 《AI has no moat》· tinygrad README · tinygrad.org · openpilot README · panda README · QIRA README · fromthetransistor README

信息源已排除知乎/微信公众号/百度百科。

---

## 质量验证

当前保真度评分见 [`FIDELITY.md`](FIDELITY.md)。

- 等级：A（90/100，独立双 agent 评分）
- 已通过 `scripts/quality_check.py`
- 已通过 Agent Skills `quick_validate.py`
- 已包含诚实边界、反例黑名单、失败模式与调研底稿

---

## 这个Skill是怎么造出来的

由 [女娲.skill](https://github.com/alchaincyf/nuwa-skill) 方法论生成。

女娲的工作流程：输入一个名字 → 6个维度调研（著作/对话/表达/批评/决策/时间线）→ 交叉验证提炼心智模型 → 构建 `SKILL.md` → 质量验证。

想蒸馏其他人？安装女娲：

```bash
npx skills add alchaincyf/nuwa-skill
```

然后说「蒸馏一个XXX」就行。

---

## 仓库结构

```
george-hotz-skills/
├── README.md
├── SKILL.md
├── FIDELITY.md
├── agents/
│   └── openai.yaml
└── references/
    └── research/
        ├── 01-writings.md
        ├── 02-conversations.md
        ├── 03-expression-dna.md
        ├── 04-external-views.md
        ├── 05-decisions.md
        └── 06-timeline.md
```
