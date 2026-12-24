# Contributing to Awesome Creative AI

[中文指南](#如何贡献) · [Entry template / 收录模板](#template)

## What belongs here

Choose a public GitHub project with an idea another person could learn from. A small prototype qualifies if its code, documentation or demo shows how the idea works. There is no minimum star count.

Try explaining the idea in one sentence like “Because the project does **X**, someone can now do **Y**.” For example, Voyager stores skills as executable code, so an agent can reuse them in a different world. A model name alone tells readers very little.

## Suggest or edit an entry

1. Search for the repository URL to avoid duplicates. Pick one category by the main use case. Voyager uses an agent, but readers interested in game behavior will find it under games.
2. For a suggestion, open an issue with the repository link, the idea and a source that demonstrates it. One language is enough.
3. For a pull request, use the [template](#template) in [English](README.md) and [Chinese](README.zh-CN.md). Keep both lists in the same order, alphabetized by the English project name within each category.
4. Preview both files and check the links. In the pull request, link to the relevant code, documentation or demo. Distinguish suggested uses from results the authors have demonstrated.

Corrections are welcome. Point to the entry and the source for the change.

## 如何贡献

欢迎推荐有具体巧思、能让别人学到一招的公开 GitHub 项目。小型原型也可以，只要能从代码、文档或演示中看懂它的做法。没有 Star 数门槛。

写创新点时，试着补完这句话：“因为项目做了 **X**，所以使用者可以 **Y**。”例如，Voyager 把技能保存为可执行代码，因此智能体换个世界也能复用技能。只写使用了哪个模型，很难看出项目的价值。

1. **查重和分类**。搜索仓库链接，按主要应用场景选一个分类。例如 Voyager 用到了智能体，但读者更可能在游戏分类里找它。
2. **提交建议**。可以直接开 Issue，附上仓库链接、巧妙之处和能验证它的资料。中英文任选一种。
3. **直接改文档**。也可以提交 PR，按[收录模板](#template)同步更新[英文版](README.md)和[中文版](README.zh-CN.md)。每类按英文项目名排序，两版顺序一致。
4. **提交前检查**。预览两份文档并检查链接，在 PR 中附上相关代码、文档或演示。设想的应用场景要和作者已验证的结果区分开。

修正现有条目时，指出需要修改的位置并附上依据即可。

## Template

Use the linked heading for the project name and GitHub URL. Replace the placeholders and keep each bullet to one or two sentences.

标题同时记录项目名称和 GitHub 链接。替换占位内容，每项写一两句话即可。

**[README.md](README.md)**

```markdown
### [Project name](https://github.com/OWNER/REPO)

- **What it does** — What can a person do with it?
- **What's clever** — Which design choice makes a difference, and why?
- **Use case** — Give one concrete example of someone using it.
```

**[README.zh-CN.md](README.zh-CN.md)**

```markdown
### [项目名称](https://github.com/OWNER/REPO)

- **功能**：用户可以用它完成什么任务？
- **创新点**：哪一步设计带来了什么变化？为什么有用？
- **应用场景**：举一个具体例子，说明谁在什么情况下会用到它。
```
