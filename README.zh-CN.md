# Awesome Creative AI

[English](README.md) · **简体中文** · [推荐项目](CONTRIBUTING.md#如何贡献)

精选 GitHub 上把 AI 用出新意的项目，看看它们解决了什么问题，哪一步值得借鉴。

[自动化](#ai-agent-与自动化) · [编程](#ai-编程与开发工具) · [创意设计](#ai-创意设计与多媒体) · [游戏](#ai-游戏与交互体验) · [硬件](#ai-硬件与机器人) · [科研](#ai-科研与实验性项目) · [商业应用](#创新的-ai-商业应用) · [金融投资](#金融投资)

## AI Agent 与自动化

| 项目 | 能做什么 | 创新点 |
| --- | --- | --- |
| [GitHub Agentic Workflows](https://github.com/github/gh-aw) | 用 Markdown 写工作流，自动给新 Issue 打标签 | 智能体默认只读，写入由独立任务校验。可以允许它打标签，把是否关闭 Issue 留给人决定。 |
| [LLM Council](https://github.com/karpathy/llm-council) | 让多个模型回答同一问题并互评 | 先隐去模型名称，让它们给答案排名，再由一个模型综合各方意见。作者将它作为实验原型公开。 |
| [STORM](https://github.com/stanford-oval/storm) | 搜集不同观点，写出带引用的专题报告 | 模拟作者采访专家，根据上一轮查到的证据继续追问，逐步形成提纲。 |
| [Workflow Use](https://github.com/browser-use/workflow-use) | 录制一次网页操作，换一批数据重复执行 | 先按固定步骤回放，某一步失败时再让浏览器智能体接手。项目尚在早期开发中。 |

## AI 编程与开发工具

| 项目 | 能做什么 | 创新点 |
| --- | --- | --- |
| [Aider](https://github.com/Aider-AI/aider) | 在终端里跨文件重构代码 | [按文件依赖关系排序](https://aider.chat/docs/repomap.html)，让模型在有限的上下文里也能看到其他文件的关键接口。 |
| [Debug Gym](https://github.com/microsoft/debug-gym) | 测试 AI 排查 Python 错误的能力 | 智能体能设断点、查看变量，再用测试验证补丁。重新运行时还能保留断点。 |
| [Make Real](https://github.com/tldraw/make-real) | 把白板草图变成可点击的网页原型 | 原型就在画布上，评审时可以[直接圈出要改的地方](https://tldraw.dev/blog/make-real-the-story-so-far)，再生成下一版。 |

## AI 创意、设计与多媒体

| 项目 | 能做什么 | 创新点 |
| --- | --- | --- |
| [Basic Pitch](https://github.com/spotify/basic-pitch) | 把吉他等乐器的录音转成可编辑的 MIDI | 既能识别同时响起的多个音，也能记录推弦时的音高变化。单件乐器的录音效果更好。 |
| [DragGAN](https://github.com/XingangPan/DragGAN) | 拖动生成图像上的点，调整姿态或表情 | 模型[持续追踪被拖动的特征](https://vcai.mpi-inf.mpg.de/projects/DragGAN/)。拖动猫的鼻尖，整张脸也能跟着转向。 |
| [SAM 2](https://github.com/facebookresearch/sam2) | 从照片或视频中抠出主体，如滑板上的人 | 在一帧点选，选区就会跟着目标移动。跟丢时可在出错的那一帧补点纠正。 |
| [Visual Anagrams](https://github.com/dangeng/visual_anagrams) | 制作旋转 180 度就能看到另一幅画的海报 | 每一步都把不同角度的[噪声估计对齐后取平均](https://dangeng.github.io/visual_anagrams/)，让同一组像素兼顾两幅画。 |

## AI 游戏与交互体验

| 项目 | 能做什么 | 创新点 |
| --- | --- | --- |
| [AI Town](https://github.com/a16z-infra/ai-town) | 模拟小镇居民的社交，观察传闻如何传播 | 角色交谈时会[检索各自的记忆](https://github.com/a16z-infra/ai-town/blob/main/convex/agent/conversation.ts)。同一次相遇，两位邻居可能记住了不同的细节。 |
| [HelixWorld](https://github.com/NoizAI/HelixWorld) | 从一张图和一段描述生成可以走动探索的有声场景 | 画面和声音随视角一起变化。转身时，原本从左侧传来的声音也会跟着改变方向。 |
| [Piano Genie](https://github.com/chrisdonahue/piano-genie) | 用 8 个按钮在 88 键钢琴的音域内即兴演奏 | 人掌握节奏与同时按下的键数，模型[根据前面的演奏选择音高](https://magenta.tensorflow.org/pianogenie)。同一个按钮可以弹出不同的音。 |
| [Voyager](https://github.com/MineDojo/Voyager) | 让智能体在 Minecraft 里自学采集和制作工具 | 把成功的操作存成可执行代码。换个世界，智能体也能组合旧技能完成新任务。 |

## AI 硬件与机器人

| 项目 | 能做什么 | 创新点 |
| --- | --- | --- |
| [BirdNET-Go](https://github.com/tphakala/birdnet-go) | 用树莓派记录每天有哪些鸟来过窗外 | 在本地识别鸟鸣，保留音频片段和声谱图。发现罕见的访客时，可以回听核对。 |
| [FRIDA](https://github.com/cmubig/Frida) | 让机械臂拿起画笔，和人一起在画布上作画 | 用真实笔触训练模拟器，再[根据画布现状调整落笔计划](https://pschaldenbrand.github.io/frida/)。颜料铺开的形状也会影响下一笔。 |
| [LeRobot](https://github.com/huggingface/lerobot) | 录制操作示范，教机械臂分拣积木 | [同步记录画面、关节状态和动作](https://huggingface.co/docs/lerobot/en/lerobot-dataset-v3)，同一批示范就能用来比较不同的抓取策略。 |
| [Poetry Camera](https://github.com/bokito-studio/poetry-camera-rpi) | 按下快门，现场打印一首描写眼前景物的诗 | 相机先把照片转成文字描述，再据此写诗，用热敏打印机把这次观察变成一张纸质纪念品。 |
| [小智 ESP32](https://github.com/78/xiaozhi-esp32) | 用语音控制桌面设备的音量、灯光和舵机 | 通过 MCP 把硬件动作变成模型可调用的工具。加新动作时可以沿用原有对话流程。 |

## AI 科研与实验性项目

| 项目 | 能做什么 | 创新点 |
| --- | --- | --- |
| [AlphaGeometry](https://github.com/google-deepmind/alphageometry) | 解几何证明题，展示添加辅助点后的推导 | 推理卡住时，语言模型提出辅助构造，再由符号引擎按几何规则验证。 |
| [autoresearch](https://github.com/karpathy/autoresearch) | 在单张 GPU 上自动改训练代码、比较优化器设置 | 每轮只训练五分钟，按同一验证指标决定是否保留改动，训练速度也会影响结果。 |
| [DeepLabCut](https://github.com/DeepLabCut/DeepLabCut) | 从实验视频中追踪动物的动作，如小鼠抬爪 | 研究者在样本帧上标出要跟踪的部位，模型就能学习定位这些点，无需给动物贴标记。 |

## 创新的 AI 商业应用

| 项目 | 能做什么 | 创新点 |
| --- | --- | --- |
| [PageIndex](https://github.com/VectifyAI/PageIndex) | 在长篇技术手册中查找答案并定位原文 | 把章节、摘要和页码组织成树状目录。模型逐层选择要读的章节，读者可以回到对应页面核对。 |
| [Unstract](https://github.com/Zipstack/unstract) | 从不同版式的发票中提取号码、日期和金额 | 用自然语言定义字段并发布为 API。金额印在不同位置，下游系统仍能读取同一字段。 |
| [WrenAI](https://github.com/Canner/WrenAI) | 用日常语言查询业务数据，生成 SQL 和图表 | 把指标定义写进可追踪版本的文件，让销售和运营按同一口径统计活跃客户。 |

## 金融投资

仅供学习与研究，模拟结果不代表实际收益。

| 项目 | 能做什么 | 创新点 |
| --- | --- | --- |
| [AI Hedge Fund](https://github.com/virattt/ai-hedge-fund) | 用虚拟资金模拟 AI 管理投资组合的过程 | 同一份账本持续记录每轮决策，方便追溯持仓变化。项目不会执行真实交易。 |
| [FinQA](https://github.com/czyssrs/FinQA) | 测试模型能否根据财报正文和表格算出营收增幅 | 样本同时标注数据出处和计算步骤，方便区分模型是找错了数字，还是用错了算式。 |
| [Kronos](https://github.com/shiyu-coder/Kronos) | 根据历史 K 线生成可能的后续走势 | 把开盘价、最高价、最低价、收盘价和成交量编码成离散符号，让模型像续写文本一样续写行情。 |
| [RD-Agent](https://github.com/microsoft/RD-Agent) | 把量化研究假设写成可回测的因子代码 | 用 [Qlib 做对照回测](https://github.com/microsoft/RD-Agent/blob/main/docs/scens/data_agent_fin.rst)，比较加入新因子前后的表现，再用结果指导下一轮修改。 |
