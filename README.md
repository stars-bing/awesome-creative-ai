# Awesome Creative AI

**English** · [简体中文](README.zh-CN.md) · [Suggest a project](CONTRIBUTING.md)

A curated list of GitHub projects that use AI in creative ways. Each entry answers three questions. What does it do? What's the clever part? Where could you use that idea?

How would you tell an image editor to turn a cat's head a little to the left? With [DragGAN](#draggan), you drag the tip of its nose. How should a game character remember how to make a tool? [Voyager](#voyager) saves the experience as code it can run again.

## Browse by category

| Category | A question to explore |
| --- | --- |
| [AI Agents and Automation](#ai-agents-and-automation) | How much freedom should an agent have to investigate and act? |
| [AI Coding and Developer Tools](#ai-coding-and-developer-tools) | How do you give a model the right context, from a sprawling codebase to a rough sketch? |
| [AI Creativity, Design and Multimedia](#ai-creativity-design-and-multimedia) | How much editing can a single click or drag replace? |
| [AI Games and Interactive Experiences](#ai-games-and-interactive-experiences) | How can characters remember encounters and learn skills? |
| [AI Hardware and Robotics](#ai-hardware-and-robotics) | How can a device follow a spoken request or learn from a demonstration? |
| [AI Research and Experiments](#ai-research-and-experiments) | When a model proposes an idea, what decides whether it works? |
| [Innovative AI Business Applications](#innovative-ai-business-applications) | How can teams get consistent data from varied documents and questions? |

## AI Agents and Automation

### [GitHub Agentic Workflows](https://github.com/github/gh-aw)

- **What it does** — Compiles repository maintenance tasks written in Markdown into GitHub Actions workflows.
- **What's clever** — The agent analyzes the repository with read-only access by default. Separate jobs validate and apply permitted changes, so maintainers can decide independently what the agent can read and what it can change.
- **Use case** — Let an agent read incoming issues and apply approved labels while maintainers decide which issues to close.

### [STORM](https://github.com/stanford-oval/storm)

- **What it does** — Researches a topic online and drafts a long-form article with citations.
- **What's clever** — It finds perspectives in related articles, then simulates interviews between a writer and an expert. Evidence from one answer shapes the next question and, eventually, the outline.
- **Use case** — Before writing about late-night transit, collect questions to fact-check from the perspectives of shift workers, residents and transit operators.

## AI Coding and Developer Tools

### [Aider](https://github.com/Aider-AI/aider)

- **What it does** — Helps you edit code across files from the terminal.
- **What's clever** — Aider [ranks files by their dependencies](https://aider.chat/docs/repomap.html) and fits key symbols into a compact repository map. The model gets a view of important interfaces outside the files you're editing.
- **Use case** — Find modules that could be affected by a change to a public method in an unfamiliar codebase.

### [Make Real](https://github.com/tldraw/make-real)

- **What it does** — Turns a selected whiteboard sketch into a working web prototype.
- **What's clever** — The prototype appears back on the canvas. You can [draw revisions directly over it](https://tldraw.dev/blog/make-real-the-story-so-far) and regenerate, so a quick circle can explain exactly where a change belongs.
- **Use case** — Sketch a date picker during a design review, try it on the spot and mark up the awkward parts.

## AI Creativity, Design and Multimedia

### [DragGAN](https://github.com/XingangPan/DragGAN)

- **What it does** — Lets you change pose, shape or expression by dragging points on a generated image.
- **What's clever** — You pick a start and an end point. The model [tracks the feature as it moves](https://vcai.mpi-inf.mpg.de/projects/DragGAN/), allowing the rest of a head to turn when you drag the nose.
- **Use case** — Try several head angles for the same generated animal while composing a portrait.

### [SAM 2](https://github.com/facebookresearch/sam2)

- **What it does** — Creates masks that isolate objects in images and video.
- **What's clever** — A click on one frame can guide the selection across later frames. If tracking drifts, you can correct it with another click where the error occurs.
- **Use case** — Extract a moving mask of a skateboarder, then adjust the background colors separately in a video editor.

## AI Games and Interactive Experiences

### [AI Town](https://github.com/a16z-infra/ai-town)

- **What it does** — Runs a virtual town where AI characters move around, meet and talk.
- **What's clever** — Characters share a simulated world but [retrieve their own memories](https://github.com/a16z-infra/ai-town/blob/main/convex/agent/conversation.ts) during conversations. Two residents can bring different recollections of the same encounter to their next chat.
- **Use case** — Give residents competing goals and watch how a rumor travels through the town.

### [Voyager](https://github.com/MineDojo/Voyager)

- **What it does** — Gives an agent in Minecraft the ability to explore, pick tasks and learn skills.
- **What's clever** — The agent revises code using feedback from the game and saves successful routines as callable skills. It can combine those skills to solve new tasks in a different world.
- **Use case** — Test whether an agent that learned to gather wood and craft tools can reuse both skills to build a shelter.

## AI Hardware and Robotics

### [LeRobot](https://github.com/huggingface/lerobot)

- **What it does** — Records demonstrations from remotely controlled robots, trains policies and evaluates them on hardware.
- **What's clever** — A [shared format](https://huggingface.co/docs/lerobot/en/lerobot-dataset-v3) keeps camera frames, joint states and control actions in sync. The same demonstration can support repeated training runs and comparisons between policies.
- **Use case** — Record a robot arm sorting blocks and compare two grasping strategies on the same demonstrations.

### [XiaoZhi ESP32](https://github.com/78/xiaozhi-esp32)

- **What it does** — Turns an ESP32 board into a voice assistant that can operate attached hardware.
- **What's clever** — The device exposes controls for LEDs, speakers and servos as tools through the Model Context Protocol (MCP). Developers can add physical actions while keeping the conversation flow intact.
- **Use case** — Build a desk assistant that lowers its volume and flashes a light when you ask it to quiet down.

## AI Research and Experiments

### [AlphaGeometry](https://github.com/google-deepmind/alphageometry)

- **What it does** — Solves plane geometry problems and shows the steps of a proof.
- **What's clever** — When deduction stalls, a language model suggests auxiliary constructions. A symbolic engine then applies geometric rules, showing which deductions a new point makes possible.
- **Use case** — Prepare a geometry lesson that compares the steps available before and after adding an auxiliary point.

### [autoresearch](https://github.com/karpathy/autoresearch)

- **What it does** — Lets an agent modify language model training code, run experiments on one GPU and log the results.
- **What's clever** — Each run gets five minutes of training and the same validation metric decides which changes survive. On the same machine, training speed becomes part of the comparison.
- **Use case** — Compare optimizer settings to see which delivers the best validation result in a fixed amount of training time.

## Innovative AI Business Applications

### [Unstract](https://github.com/Zipstack/unstract)

- **What it does** — Extracts structured data from PDFs, scans and images through an API or batch pipeline.
- **What's clever** — Describe the fields in natural language and deploy those definitions as an interface. Downstream systems can read one consistent total field even when each supplier prints it in a different place.
- **Use case** — Collect invoice numbers, dates and totals including tax from several suppliers into a reconciliation sheet for review.

### [WrenAI](https://github.com/Canner/WrenAI)

- **What it does** — Turns business questions into SQL queries, charts and dashboards.
- **What's clever** — Teams define metrics and table relationships in reviewable, version-controlled files. They can agree on what counts as an active customer before a model writes a query.
- **Use case** — Let sales and operations compare monthly active customers by region using the same definition.

## Suggest a project

We look for ideas that others can understand, verify and reuse. There's no minimum star count. See the [contribution guide and entry template](CONTRIBUTING.md) to suggest a project or correct an entry.
