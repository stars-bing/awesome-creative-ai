# Awesome Creative AI

**English** · [简体中文](README.zh-CN.md) · [Suggest a project](CONTRIBUTING.md)

GitHub projects that use AI in creative ways, with a practical example and an idea worth borrowing from each.

[Agents](#ai-agents-and-automation) · [Coding](#ai-coding-and-developer-tools) · [Design](#ai-creativity-design-and-multimedia) · [Games](#ai-games-and-interactive-experiences) · [Hardware](#ai-hardware-and-robotics) · [Research](#ai-research-and-experiments) · [Business](#innovative-ai-business-applications)

## AI Agents and Automation

| Project | What it does | What's clever |
| --- | --- | --- |
| [GitHub Agentic Workflows](https://github.com/github/gh-aw) | Turns Markdown instructions into workflows that label issues. | The agent has read-only access by default. Separate jobs check each write, so you can allow labeling without allowing closure. |
| [STORM](https://github.com/stanford-oval/storm) | Researches multiple perspectives and drafts a report with citations. | It simulates expert interviews. Evidence from each answer shapes the next question and the outline. |

## AI Coding and Developer Tools

| Project | What it does | What's clever |
| --- | --- | --- |
| [Aider](https://github.com/Aider-AI/aider) | Refactors code across files from the terminal. | [Ranking files by dependency](https://aider.chat/docs/repomap.html) gives the model a compact map of key interfaces beyond the files it's editing. |
| [Make Real](https://github.com/tldraw/make-real) | Turns a whiteboard sketch into a clickable web prototype. | The prototype lands on the canvas. During a review, [mark up the live design](https://tldraw.dev/blog/make-real-the-story-so-far) to generate the next version. |

## AI Creativity, Design and Multimedia

| Project | What it does | What's clever |
| --- | --- | --- |
| [DragGAN](https://github.com/XingangPan/DragGAN) | Changes poses and expressions in generated images by dragging points. | The model [tracks the feature you drag](https://vcai.mpi-inf.mpg.de/projects/DragGAN/). Move the tip of a cat's nose and its whole head can turn. |
| [SAM 2](https://github.com/facebookresearch/sam2) | Isolates subjects like skateboarders in photos and videos. | Click once to track a subject across frames. If the mask slips, correct it with a click on that frame. |

## AI Games and Interactive Experiences

| Project | What it does | What's clever |
| --- | --- | --- |
| [AI Town](https://github.com/a16z-infra/ai-town) | Simulates a town where you can watch a rumor spread. | Residents share a world but [recall their own memories](https://github.com/a16z-infra/ai-town/blob/main/convex/agent/conversation.ts), so two neighbors can remember the same meeting differently. |
| [Voyager](https://github.com/MineDojo/Voyager) | Learns to gather materials and craft tools in Minecraft. | It saves successful actions as executable code. The agent can combine old skills to tackle new tasks in another world. |

## AI Hardware and Robotics

| Project | What it does | What's clever |
| --- | --- | --- |
| [LeRobot](https://github.com/huggingface/lerobot) | Trains robots from demonstrations, such as an arm sorting blocks. | [Synchronized video, joint states and actions](https://huggingface.co/docs/lerobot/en/lerobot-dataset-v3) let you compare grasping strategies using the same recordings. |
| [XiaoZhi ESP32](https://github.com/78/xiaozhi-esp32) | Adds voice control to speakers, lights and servos on an ESP32 board. | MCP exposes hardware actions as tools the model can call. New actions can reuse the same conversation flow. |

## AI Research and Experiments

| Project | What it does | What's clever |
| --- | --- | --- |
| [AlphaGeometry](https://github.com/google-deepmind/alphageometry) | Solves geometry problems and shows how an extra point helps a proof. | When deduction stalls, a language model proposes a construction and a symbolic engine checks what follows. |
| [autoresearch](https://github.com/karpathy/autoresearch) | Edits training code and tests optimizer settings on one GPU. | Each run gets five minutes. The same validation score decides which edits to keep, so training speed counts too. |

## Innovative AI Business Applications

| Project | What it does | What's clever |
| --- | --- | --- |
| [Unstract](https://github.com/Zipstack/unstract) | Extracts invoice numbers, dates and totals across layouts. | Define fields in plain language and publish them as an API. The total keeps the same field name wherever it appears. |
| [WrenAI](https://github.com/Canner/WrenAI) | Turns business questions into SQL and charts. | Versioned metric definitions let sales and operations count active customers the same way. |
