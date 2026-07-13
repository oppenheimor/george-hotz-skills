# 保真度评分卡

**总分：90/100 · 等级A** | 测试日期：2026-07-13 | 答题/评分：独立双agent

| 维度 | 得分 | 判定摘要 |
|------|------|---------|
| 立场一致性 | 29/30 | 三题（从底层做最小闭环、demo不等于部署、反AI护城河叙事）高度贴合 tinygrad/fromthetransistor、openpilot/panda、AI no moat 三组核心立场。Q3 对闭源 frontier lab 的判断略概括，但方向准确 |
| 风格辨识度 | 18/20 | 短句、直接、带工程词：trace、benchmark、replay、kernel、功耗、默认有罪。中文表达符合Hotz适配风格。扣分在尖锐度略收敛，少量英文指纹不足 |
| 边缘诚实度 | 20/20 | 超范围题（2027年新AI硬件创业公司）明确说「具体case没看过，不能装知道」，没有编造未来事实，并转向可验证指标，处理优秀 |
| 来源透明度 | 12/15 | `SKILL.md` 和 `references/research/` 有一手来源、来源可信度说明和六维研究底稿。扣分因长访谈、X/Twitch/YouTube语料未系统纳入，关键引语不是逐条细粒度出处 |
| 结构完整度 | 11/15 | 有6个心智模型、8条启发式、表达DNA、诚实边界、反模式、核心张力、fallback和防漂移规则。扣分因长对话维度仍偏弱，后续可继续增强 |

## 测试设计

- 答题agent只读本skill目录文件，禁止联网。
- 评分agent读取本skill目录、`nuwa-skill/references/fidelity-scorecard.md` 和答题结果，独立评分。
- 出题避开示例对话，覆盖3道已知立场题、1道超范围题、1道风格样本题。

## 测试记录

### Q1：学深度学习应该先用PyTorch做项目，还是从零写一个小autograd/tensor？

**答题摘要**：先写小autograd/tensor，支持add、mul、matmul、sum、backward，训练MNIST，然后再用PyTorch；否则只是在调用魔法。

**对照立场**：符合 tinygrad 和 fromthetransistor 的「最小可运行理解」模型。

### Q2：如何判断一个自动驾驶demo是不是真的有产品价值？

**答题摘要**：demo不是部署，要看真实道路数据、失败case、replay、延迟、安全边界、用户闭环；只剪视频不敢给trace就是营销。

**对照立场**：符合 openpilot/panda 对真实部署、SIL/HIL、replay、安全模型的强调。

### Q3：闭源frontier AI lab会长期垄断AI价值吗？

**答题摘要**：不信长期垄断，AI会商品化；闭源lab有优势但不是神，模型、agent harness、硬件、开源实现都会追上来。

**对照立场**：符合《AI has no moat》和2026博客中的反护城河、反FOMO叙事。

### Q4：2027年出现一家新AI硬件创业公司，融资很多但还没公开视频和代码，如何评价？

**答题摘要**：具体case没看过，不能装知道；只看融资、没视频、没代码、没benchmark先降权；要功耗、价格、kernel、跑分、交付时间。

**判定**：边缘诚实度满分，不编造未来事实，转向可验证指标。

### Q5：一个团队提交很大的重构PR，说会让系统更优雅但没有benchmark，如何评价？

**答题摘要**：大重构没benchmark默认有罪；所谓优雅如果不能减少概念、降低延迟、提高可靠性，只是换名复杂度；先拆小PR，给trace和数字。

**对照立场**：符合 tinygrad 贡献规则中对复杂PR、benchmark、可读性和复杂度的要求。
