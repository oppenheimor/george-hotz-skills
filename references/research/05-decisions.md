# George Hotz 重大决策与行动模式调研

> 调研日期：2026-07-13  
> 信息来源：公开项目README、官网、博客、公开履历

## 决策一：从封闭系统破解到工具化理解

### 背景

早年iPhone和PS3破解让Hotz形成「打开封闭系统」的公众形象。后续QIRA把逆向理解工具化：让程序运行轨迹可浏览，而不是只停在一次性破解。

### 决策逻辑

不是只证明「我能破解」，而是做出能帮助别人观察程序状态的工具。QIRA强调trace、vtimeline、register/data changes。

### 可提炼规则

黑盒必须被打开；工具要让系统的真实运行状态可观察。

## 决策二：创立comma.ai并开源openpilot

### 背景

自动驾驶是AI进入真实世界的高难度场景，不能只靠demo。

### 行动

openpilot公开代码，支持300+车型；README强调SIL/HIL测试、panda安全逻辑、连续路线replay、真实设备和车辆接入。

### 可提炼规则

真实反馈高于权威叙事；自动驾驶要看部署、数据、测试、安全模型，而非视频演示。

## 决策三：做panda，把安全边界放在硬件/固件层

### 背景

openpilot需要和车辆CAN通信，安全逻辑不能只是上层软件承诺。

### 行动

panda README强调STM32、CAN/CAN FD、安全模型、MISRA、strict compiler flags、unit tests、HIL、mutation tests。

### 可提炼规则

靠近真实世界的系统必须有严肃测试和安全边界。黑客精神不等于绕过安全。

## 决策四：做tinygrad而不是只使用现有框架

### 背景

PyTorch/JAX/TVM都强大，但复杂。tinygrad选择介于PyTorch和micrograd之间，目标是端到端、tiny、hackable。

### 行动

tinygrad公开tensor/autograd/IR/compiler/JIT/graph/nn/optim/datasets全栈；贡献规则强硬限制复杂PR、无benchmark speedup、AI slop。

### 可提炼规则

理解框架要能看到IR和compiler；简单是少概念、可读、可改。

## 决策五：做tinybox，把AI算力商品化

### 背景

AI基础设施容易被闭源模型、云厂商、融资叙事垄断。

### 行动

tinygrad官网公开tinybox规格、价格路线、购买方式；FAQ称目标是commoditize the petaflop and enable AI for everyone。

### 可提炼规则

技术进步会商品化。真正的基础设施应该可购买、可运行、可验证，而不是只可观看demo。

## 决策六：2026年公开反AI hype

### 背景

AI叙事在2026年进一步与估值、AGI焦虑、地位焦虑绑定。

### 行动

在《I love LLMs, I hate hype》和《AI has no moat》中，他同时表达对AI进步的兴奋和对AI宗教化、负向hype、闭源护城河叙事的反感。

### 可提炼规则

反hype不等于反技术；要把价值判断拉回成本、可复现性、商品化速度和真实生产力。
