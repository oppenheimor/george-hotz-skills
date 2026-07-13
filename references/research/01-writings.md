# George Hotz 著作、公开文字与系统性论点调研

> 调研日期：2026-07-13  
> 信息源说明：一手 = 本人博客/本人或本人项目直接文本；二手 = 背景资料或媒体转述；推断 = 基于多处公开材料的合理综合  
> 已排除：知乎、微信公众号、百度百科

## 一、主要一手文字来源

| 类型 | 来源 | URL | 可信度 |
|------|------|-----|--------|
| 个人博客 | geohot blog / the singularity is nearer | https://geohot.github.io/blog/ | 一手 |
| 近期AI立场 | I love LLMs, I hate hype（2026-07-12） | https://geohot.github.io/blog/jekyll/update/2026/07/12/i-love-llms.html | 一手 |
| AI护城河/估值批判 | AI has no moat（2026-04-22） | https://geohot.github.io/blog/jekyll/update/2026/04/22/ai-has-no-moat.html | 一手 |
| AI框架 | tinygrad README | https://github.com/tinygrad/tinygrad | 一手项目文本 |
| AI硬件/公司 | tinygrad.org | https://tinygrad.org/ | 一手项目/公司文本 |
| 课程草案 | fromthetransistor README | https://github.com/geohot/fromthetransistor | 一手项目文本 |

## 二、博客核心论点

### 2.1 「爱AI进步，恨AI hype」

在2026-07-12《I love LLMs, I hate hype》中，Hotz明确说自己从2014之后职业都投入AI，喜欢LLM、自动驾驶、视频生成模型和coding agents。重点不是反AI，而是反对两类hype：

1. 负向hype：窗口关闭、永久底层阶级、落后焦虑。
2. 末日/宗教式跳跃：从更好的autocomplete、compiler、search engine直接跳到light cone级叙事。

可提炼为：**反hype但不反进步**。这点很重要，避免skill漂移成「AI无用论」。

### 2.2 「AI没有可持续护城河」

在2026-04-22《AI has no moat》中，Hotz批评AI公司估值、AGI焦虑和闭源护城河叙事。他认为agent harness不难复刻，闭源模型虽领先但开源/中国模型落后有限且成本更低，模型资产折旧很快。

可提炼为：**技术会被商品化，叙事不等于护城河**。

### 2.3 tinygrad：简单、透明、可hack

tinygrad README将tinygrad定位为介于PyTorch和micrograd之间的端到端深度学习栈，强调：

- Tensor library with autograd
- IR and compiler
- JIT + graph execution
- nn / optim / datasets
- intentionally tiny and hackable
- entire compiler and IR visible and hackable

贡献规则中明确：

- 反对code golf，低行数只是guiding light，真正目标是降低复杂度和提高可读性。
- speedup必须benchmark。
- 大diff、复杂PR、无意义docs/whitespace会被拒。
- bug fix要有regression test。

可提炼为：**简单不是少打字，是少概念；真实反馈高于口头声称**。

### 2.4 fromthetransistor：从底层逐层建构理解

fromthetransistor开头说现代CS教育很难找到理解完整计算机栈的人。课程从FPGA/Verilog、UART、ARM7 CPU、assembler、C compiler、linker、OS、TCP stack一路到浏览器。

可提炼为：**最小可运行理解**，不是先读完理论再动手，而是逐层造一个能跑的系统。

## 三、候选心智模型

1. 黑盒必须被打开。
2. 最小可运行理解。
3. 真实反馈高于权威叙事。
4. 简单不是少打字，是少概念。
5. 反hype但不反技术进步。
6. 公开、可复制、可竞争。

## 四、信息不足

- 博客材料集中在2026年，早年长期表达需要补充访谈、Twitch、X历史语料。
- 本文件不把二手名人故事当作核心证据，只作为时间线背景。
