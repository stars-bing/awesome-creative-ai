# Awesome Creative AI

**English** · [简体中文](README.zh-CN.md) · [Suggest a project](CONTRIBUTING.md)

GitHub projects that use AI in creative ways, with a practical example and an idea worth borrowing from each.

[Agents](#ai-agents-and-automation) · [Coding](#ai-coding-and-developer-tools) · [Design](#ai-creativity-design-and-multimedia) · [Games](#ai-games-and-interactive-experiences) · [Hardware](#ai-hardware-and-robotics) · [Research](#ai-research-and-experiments) · [Business](#innovative-ai-business-applications) · [Finance](#finance-and-investing)

## AI Agents and Automation

| Project | What it does | What's clever |
| --- | --- | --- |
| [GitHub Agentic Workflows](https://github.com/github/gh-aw) | Turns Markdown instructions into workflows that label issues. | The agent has read-only access by default. Separate jobs check each write, so you can allow labeling without allowing closure. |
| [LLM Council](https://github.com/karpathy/llm-council) | Compares answers to the same question from several models. | Models rank anonymous answers before a chair model synthesizes them. The author shares this as an experimental prototype. |
| [STORM](https://github.com/stanford-oval/storm) | Researches multiple perspectives and drafts a report with citations. | It simulates expert interviews. Evidence from each answer shapes the next question and the outline. |
| [Workflow Use](https://github.com/browser-use/workflow-use) | Records a browser task and replays it with new inputs. | Fixed steps handle routine work. A browser agent steps in if a step fails. Still in early development. |

## AI Coding and Developer Tools

| Project | What it does | What's clever |
| --- | --- | --- |
| [Aider](https://github.com/Aider-AI/aider) | Refactors code across files from the terminal. | [Ranking files by dependency](https://aider.chat/docs/repomap.html) gives the model a compact map of key interfaces beyond the files it's editing. |
| [Debug Gym](https://github.com/microsoft/debug-gym) | Tests how AI agents investigate Python bugs. | Agents can inspect variables at breakpoints, patch code and run tests. Breakpoints can persist across runs. |
| [Make Real](https://github.com/tldraw/make-real) | Turns a whiteboard sketch into a clickable web prototype. | The prototype lands on the canvas. During a review, [mark up the live design](https://tldraw.dev/blog/make-real-the-story-so-far) to generate the next version. |

## AI Creativity, Design and Multimedia

| Project | What it does | What's clever |
| --- | --- | --- |
| [Basic Pitch](https://github.com/spotify/basic-pitch) | Turns an instrumental recording into editable MIDI. | It captures simultaneous notes and pitch bends, such as a guitarist bending a string. It works best with one instrument at a time. |
| [DragGAN](https://github.com/XingangPan/DragGAN) | Changes poses and expressions in generated images by dragging points. | The model [tracks the feature you drag](https://vcai.mpi-inf.mpg.de/projects/DragGAN/). Move the tip of a cat's nose and its whole head can turn. |
| [SAM 2](https://github.com/facebookresearch/sam2) | Isolates subjects like skateboarders in photos and videos. | Click once to track a subject across frames. If the mask slips, correct it with a click on that frame. |
| [Visual Anagrams](https://github.com/dangeng/visual_anagrams) | Creates posters that reveal a different picture when turned upside down. | Each diffusion step [aligns and averages noise estimates](https://dangeng.github.io/visual_anagrams/) from both orientations so the same pixels serve two images. |

## AI Games and Interactive Experiences

| Project | What it does | What's clever |
| --- | --- | --- |
| [AI Town](https://github.com/a16z-infra/ai-town) | Simulates a town where you can watch a rumor spread. | Residents share a world but [recall their own memories](https://github.com/a16z-infra/ai-town/blob/main/convex/agent/conversation.ts), so two neighbors can remember the same meeting differently. |
| [HelixWorld](https://github.com/NoizAI/HelixWorld) | Turns an image and a prompt into a scene you can walk through. | The model generates sound and video together. As you turn, the apparent direction of a sound shifts with your view. |
| [Piano Genie](https://github.com/chrisdonahue/piano-genie) | Lets you improvise across 88 piano keys with eight buttons. | You control timing and how many notes sound at once. The model [maps each press to a pitch](https://magenta.tensorflow.org/pianogenie) based on what came before. |
| [Voyager](https://github.com/MineDojo/Voyager) | Learns to gather materials and craft tools in Minecraft. | It saves successful actions as executable code. The agent can combine old skills to tackle new tasks in another world. |

## AI Hardware and Robotics

| Project | What it does | What's clever |
| --- | --- | --- |
| [BirdNET-Go](https://github.com/tphakala/birdnet-go) | Turns a Raspberry Pi into a bird monitor for your window. | It identifies calls locally and saves clips and spectrograms, so you can check an unusual detection by ear. |
| [FRIDA](https://github.com/cmubig/Frida) | Paints alongside a person using a robotic arm and a real brush. | A simulator learns from real strokes. The robot [replans as it observes the canvas](https://pschaldenbrand.github.io/frida/), adapting to how the paint spreads. |
| [LeRobot](https://github.com/huggingface/lerobot) | Trains robots from demonstrations, such as an arm sorting blocks. | [Synchronized video, joint states and actions](https://huggingface.co/docs/lerobot/en/lerobot-dataset-v3) let you compare grasping strategies using the same recordings. |
| [Poetry Camera](https://github.com/bokito-studio/poetry-camera-rpi) | Prints a poem about the scene when you press the shutter. | The camera turns a photo into a caption, then a poem. A thermal printer gives you a paper keepsake. |
| [XiaoZhi ESP32](https://github.com/78/xiaozhi-esp32) | Adds voice control to speakers, lights and servos on an ESP32 board. | MCP exposes hardware actions as tools the model can call. New actions can reuse the same conversation flow. |

## AI Research and Experiments

| Project | What it does | What's clever |
| --- | --- | --- |
| [AlphaGeometry](https://github.com/google-deepmind/alphageometry) | Solves geometry problems and shows how an extra point helps a proof. | When deduction stalls, a language model proposes a construction and a symbolic engine checks what follows. |
| [autoresearch](https://github.com/karpathy/autoresearch) | Edits training code and tests optimizer settings on one GPU. | Each run gets five minutes. The same validation score decides which edits to keep, so training speed counts too. |
| [DeepLabCut](https://github.com/DeepLabCut/DeepLabCut) | Tracks animal movements in video, such as a mouse lifting a paw. | Researchers label the body parts they care about in sample frames. The model learns to track those points without physical markers. |

## Innovative AI Business Applications

| Project | What it does | What's clever |
| --- | --- | --- |
| [PageIndex](https://github.com/VectifyAI/PageIndex) | Finds answers in long technical manuals and points back to the source. | The model navigates a tree of section titles, summaries and page ranges, so readers can check the relevant pages. |
| [Unstract](https://github.com/Zipstack/unstract) | Extracts invoice numbers, dates and totals across layouts. | Define fields in plain language and publish them as an API. The total keeps the same field name wherever it appears. |
| [WrenAI](https://github.com/Canner/WrenAI) | Turns business questions into SQL and charts. | Versioned metric definitions let sales and operations count active customers the same way. |

## Finance and Investing

For education and research only. Simulated results do not guarantee real returns.

| Project | What it does | What's clever |
| --- | --- | --- |
| [AI Hedge Fund](https://github.com/virattt/ai-hedge-fund) | Simulates an AI-managed portfolio with virtual funds. | A running ledger records each session so you can trace how decisions change holdings over time. It places no real trades. |
| [FinQA](https://github.com/czyssrs/FinQA) | Tests whether a model can calculate revenue growth from financial reports. | Annotated examples pair source evidence with executable calculations, helping distinguish a retrieval error from a math error. |
| [Kronos](https://github.com/shiyu-coder/Kronos) | Generates possible continuations of historical candlestick charts. | It encodes open, high, low, close and volume as tokens, letting a model continue a market sequence much like a sentence. |
| [RD-Agent](https://github.com/microsoft/RD-Agent) | Turns a quantitative research hypothesis into code for a testable factor. | It [backtests with Qlib](https://github.com/microsoft/RD-Agent/blob/main/docs/scens/data_agent_fin.rst) to compare results with and without the new factor, then uses that feedback to refine it. |
