# Awesome Creative AI

[English](README.md) · **简体中文** · [推荐项目](CONTRIBUTING.md#如何贡献)

精选 GitHub 上把 AI 用出新意的项目，看看它们解决了什么问题，哪一步值得借鉴。

[自动化](#ai-agent-与自动化) · [编程](#ai-编程与开发工具) · [创意设计](#ai-创意设计与多媒体) · [游戏](#ai-游戏与交互体验) · [硬件](#ai-硬件与机器人) · [科研](#ai-科研与实验性项目) · [商业应用](#创新的-ai-商业应用)

## AI Agent 与自动化

| 项目 | 能做什么 | 创新点 |
| --- | --- | --- |
| [GitHub Agentic Workflows](https://github.com/github/gh-aw) | 用 Markdown 写工作流，自动给新 Issue 打标签 | 智能体默认只读，写入由独立任务校验。可以允许它打标签，把是否关闭 Issue 留给人决定。 |
| [STORM](https://github.com/stanford-oval/storm) | 搜集不同观点，写出带引用的专题报告 | 模拟作者采访专家，根据上一轮查到的证据继续追问，逐步形成提纲。 |

## AI 编程与开发工具

| 项目 | 能做什么 | 创新点 |
| --- | --- | --- |
| [Aider](https://github.com/Aider-AI/aider) | 在终端里跨文件重构代码 | [按文件依赖关系排序](https://aider.chat/docs/repomap.html)，让模型在有限的上下文里也能看到其他文件的关键接口。 |
| [Make Real](https://github.com/tldraw/make-real) | 把白板草图变成可点击的网页原型 | 原型就在画布上，评审时可以[直接圈出要改的地方](https://tldraw.dev/blog/make-real-the-story-so-far)，再生成下一版。 |

## AI 创意、设计与多媒体

| 项目 | 能做什么 | 创新点 |
| --- | --- | --- |
| [DragGAN](https://github.com/XingangPan/DragGAN) | 拖动生成图像上的点，调整姿态或表情 | 模型[持续追踪被拖动的特征](https://vcai.mpi-inf.mpg.de/projects/DragGAN/)。拖动猫的鼻尖，整张脸也能跟着转向。 |
| [SAM 2](https://github.com/facebookresearch/sam2) | 从照片或视频中抠出主体，如滑板上的人 | 在一帧点选，选区就会跟着目标移动。跟丢时可在出错的那一帧补点纠正。 |

## AI 游戏与交互体验

| 项目 | 能做什么 | 创新点 |
| --- | --- | --- |
| [AI Town](https://github.com/a16z-infra/ai-town) | 模拟小镇居民的社交，观察传闻如何传播 | 角色交谈时会[检索各自的记忆](https://github.com/a16z-infra/ai-town/blob/main/convex/agent/conversation.ts)。同一次相遇，两位邻居可能记住了不同的细节。 |
| [Voyager](https://github.com/MineDojo/Voyager) | 让智能体在 Minecraft 里自学采集和制作工具 | 把成功的操作存成可执行代码。换个世界，智能体也能组合旧技能完成新任务。 |

## AI 硬件与机器人

| 项目 | 能做什么 | 创新点 |
| --- | --- | --- |
| [LeRobot](https://github.com/huggingface/lerobot) | 录制操作示范，教机械臂分拣积木 | [同步记录画面、关节状态和动作](https://huggingface.co/docs/lerobot/en/lerobot-dataset-v3)，同一批示范就能用来比较不同的抓取策略。 |
| [小智 ESP32](https://github.com/78/xiaozhi-esp32) | 用语音控制桌面设备的音量、灯光和舵机 | 通过 MCP 把硬件动作变成模型可调用的工具。加新动作时可以沿用原有对话流程。 |

## AI 科研与实验性项目

| 项目 | 能做什么 | 创新点 |
| --- | --- | --- |
| [AlphaGeometry](https://github.com/google-deepmind/alphageometry) | 解几何证明题，展示添加辅助点后的推导 | 推理卡住时，语言模型提出辅助构造，再由符号引擎按几何规则验证。 |
| [autoresearch](https://github.com/karpathy/autoresearch) | 在单张 GPU 上自动改训练代码、比较优化器设置 | 每轮只训练五分钟，按同一验证指标决定是否保留改动，训练速度也会影响结果。 |

## 创新的 AI 商业应用

| 项目 | 能做什么 | 创新点 |
| --- | --- | --- |
| [Unstract](https://github.com/Zipstack/unstract) | 从不同版式的发票中提取号码、日期和金额 | 用自然语言定义字段并发布为 API。金额印在不同位置，下游系统仍能读取同一字段。 |
| [WrenAI](https://github.com/Canner/WrenAI) | 用日常语言查询业务数据，生成 SQL 和图表 | 把指标定义写进可追踪版本的文件，让销售和运营按同一口径统计活跃客户。 |
