# Plainspoken（平实）

[English](README.md) | **简体中文**

Plainspoken 是一个写作 skill，给 Claude Code、Codex、Antigravity、DeepSeek Harness 这类编程 agent 用。装上之后，agent 写报告、论文、审稿回复、文档、邮件、博客、网页和界面文字时有话直说。替你改稿时，它去掉防御性的话和 AI 腔，只改说法，数字、结论和适用范围都不动。中文和英文各有一套规则。

规则文件里举的两个改稿例子：

> 本文仅在两个数据集上做了初步尝试，只能提供有限参考。
>
> 改为：本文在两个数据集上评估该方法。

> 这或许说明，X 可能在一定程度上对 Y 产生潜在影响。
>
> 改为：证据表明，在这些案例中 X 会影响 Y。

当前版本 2.0，MIT 许可证。

## 安装

先克隆仓库，再给里面的 `skills/plainspoken` 文件夹建一个软链接，放到 agent 读取 skill 的目录里。

```sh
git clone https://github.com/Anna-Yanamii/plainspoken.git ~/tools/plainspoken
```

| 工具 | 所有项目都用 | 只在某个项目里用 |
|---|---|---|
| Claude Code | `~/.claude/skills/plainspoken` | `.claude/skills/plainspoken` |
| Codex | `~/.agents/skills/plainspoken` | `.agents/skills/plainspoken` |
| Antigravity | `~/.gemini/config/skills/plainspoken` | `.agents/skills/plainspoken` |
| DeepSeek Harness | `~/.agents/skills/plainspoken` 或 `~/.dsh/skills/plainspoken` | `.agents/skills/plainspoken` 或 `.dsh/skills/plainspoken` |

不管链接还是复制，都要用整个文件夹，文件夹名保持 `plainspoken`，因为 `SKILL.md` 会让 agent 去读 `zh/` 和 `en/` 里的文件。Codex、DeepSeek Harness、Antigravity 的 App 和 CLI 都读 `~/.agents/skills`，链接一次都能用。Antigravity IDE 的文档没有列这个目录，用表里那个。

```sh
# Claude Code
mkdir -p ~/.claude/skills
ln -s ~/tools/plainspoken/skills/plainspoken ~/.claude/skills/plainspoken

# Codex 和 DeepSeek Harness
mkdir -p ~/.agents/skills
ln -s ~/tools/plainspoken/skills/plainspoken ~/.agents/skills/plainspoken

# Antigravity
mkdir -p ~/.gemini/config/skills
ln -s ~/tools/plainspoken/skills/plainspoken ~/.gemini/config/skills/plainspoken
```

只想在某个项目里用，就把文件夹复制进项目并提交，放到哪个目录见上表右列。下面用的 `.agents/skills`，Codex、Antigravity 和 DeepSeek Harness 都会读。

```sh
mkdir -p .agents/skills
cp -r ~/tools/plainspoken/skills/plainspoken .agents/skills/
```

在 Windows 上，或者链接之后工具里看不到这个 skill，就改用复制。

Claude Code、Codex 和 DeepSeek Harness 会监听 skill 目录的变化，装好不用重启。Antigravity CLI 里要运行 `/skills reload`，或者新开一个对话。还是看不到的话，重启一下工具。

更新时在克隆目录里拉取。用链接装的会跟着更新。用复制装的，先删掉旧文件夹再复制一次，因为 2.0 版挪动了文件，旧文件会留在里面。

```sh
git -C ~/tools/plainspoken pull
```

上面的路径是 2026-12-22 从各家文档里查的：[Claude Code](https://code.claude.com/docs/en/skills)、[Codex](https://learn.chatgpt.com/docs/build-skills)、[Antigravity](https://antigravity.google/docs/skills)、[DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/subsystems/skills.zh.md)。

## 使用

平时怎么说就怎么说，比如“把这份笔记写成事故报告”“帮我润色一下这封邮件”，agent 会自己用上这个 skill。也可以点名调用：在 Claude Code、Antigravity 和 DeepSeek Harness 里输入 `/plainspoken`，在 Codex 里输入 `$plainspoken`。

### 让它写

把材料给它，告诉它写给谁看、写多长。

```text
/plainspoken 根据 notes/outage.md 给值班群写一份故障小结，200 字以内。
```

它把材料当笔记用：事实照材料来，句子自己组织。规则要求它开头先给结论，只写材料里有的内容，同一件事不说第二遍。交稿前，它要对着材料核对一遍数字、名称和条件，再数数字数。

### 让它改

别人写的稿子、以前的文档、贴进来的文字，还有你点名要润色的文字，都走改稿流程。

```text
/plainspoken 润色 docs/design.md，读者是新来的贡献者。
```

改稿只改说法，要去掉的是两类东西。一类是防御性的话：没有内容的免责声明，一句里叠着好几个“可能”“或许”，以及反驳根本没人提过的反对意见。另一类是常见的 AI 腔，规则里列了 26 种，比如“不是 X，而是 Y”、段尾把全段再总结一遍、硬凑三项的排比，还有各种套话。改英文的论文、报告和审稿回复时，还会修塞得太满的句子、不清楚的指代和不准确的统计说法。

数字、名称、代码和引用都原样保留，每个结论的适用范围和把握程度也不变。有的句子要补一个事实才能改，或者得由你决定结论说到哪一步，这种句子它不动，改完后列出来交给你。

在 Claude Code 里，改稿交给一个跑 Opus 模型的 subagent，主 agent 拿到结果后再对照原文查一遍。在没有 subagent 的工具里，agent 自己读改稿规则来改。

### 项目规范和个人文风

项目里有自己的写作规范时，以项目的为准。想让它照你的文风写，就给它一篇你写的东西，它会学那篇的句子长短、开头、连接词和标点。

### 文件

| 文件 | 什么时候读 | 内容 |
|---|---|---|
| `SKILL.md` | 每次 | 哪种文字读哪几张卡片，什么时候改稿、怎么派 subagent |
| `zh/draft.md`、`en/draft.md` | 起草时 | 通用的起草规则。中文随笔和界面文字不读它，只读自己那张卡片 |
| `zh/` 里的其他卡片 | 写对应的中文时 | 论文、报告、README、文档、邮件、随笔、界面文字 |
| `en/` 里的其他卡片 | 写对应的英文时 | 论文、审稿回复、报告、邮件 |
| `zh/pass.md`、`zh/pass-zh.md` | 改中文稿时，由 subagent 读 | 前一个写哪些能改、改稿步骤、防御性句子怎么处理、26 种 AI 腔和怎么汇报，后一个写中文的句式、词表和标点 |
| `en/pass.md` | 改英文稿时，由 subagent 读 | 同样的内容，另有论文和审稿回复的专用规则 |
| `NOTICE.md` | 不用读 | 来源和许可声明 |

## 特点

### 改稿不丢内容

改稿时不许动的东西，`zh/pass.md` 和 `en/pass.md` 里都有完整清单：数字、单位、日期、名称、标识符、文献引用、引号里的原话、代码和公式，结论的适用范围和把握程度，还有作者自己写下的局限。没有问题的句子一个字都不改。

### 写之前就加载规则

规则在动笔前就加载，稿子写完就能交，不用再专门改一轮。起草规则很短，写的都是该怎么做，里面没有禁用词表，因为模型读到什么词就容易写出什么词。词表只放在改稿规则里，由 subagent 读。

### 占的上下文少

起草时 agent 先读 `SKILL.md`，2.0k 字符，再按语言和文体读一两张卡片，中文共 0.4k 到 2.2k 字符，英文共 3.5k 到 7.9k。改稿规则中文 24.0k 字符，英文 34.9k，只在改稿时由 subagent 读。Plainspoken 参考的两个 skill（anti-defensive-writing 和 humanizer）加起来 57.5k 字符，而且要依次加载。

### 中文单独有一套规则

写中文时读 `zh/` 里的卡片，改中文稿时读 `zh/pass.md` 和 `zh/pass-zh.md`。它们针对中文特有的毛病：“本文并不声称”这类防御句式，“抛砖引玉”式的谦辞，赋能、抓手、闭环这类套话，以及翻译腔。全角标点的用法也写在里面。

### 论文、审稿回复和 LaTeX 另有规则

写论文时另读 `zh/paper.md` 或 `en/paper.md`。引用别人的工作时按主题归纳，每个方法、条件和数字都写明出自哪一篇，只说材料里有的。英文审稿回复另读 `en/rebuttal.md`：逐条直接回答，分清论文里已经有的、这次补做的和打算改的。LaTeX 源码用论文自己的宏、label 和引用命令来写。改稿时，LaTeX、HTML 和 JSX 的标记当代码看待，不动。

## 测试结果

### 2.0 版对 1.1 版

22 道起草题，中英文都有，另有 12 段英文改稿，每道题、每段文字各跑三遍。一个评审模型盲评，每对稿子正着、反着各读一遍。每篇稿子由两位审核员按事先定好的清单各核一遍，有分歧的由第三位裁定。中文改稿的规则和 1.1 版相同，没有列进来。

| | 2.0 | 1.1 |
|---|---|---|
| 起草：评审的票（共 132 票，2 票平） | 92 | 38 |
| 起草：哪篇更像人写的（共 132 票，1 票平） | 92 | 39 |
| 起草：内容和清单完全对得上的稿子（各 66 篇） | 56 | 50 |
| 起草：超出材料的说法 | 3 处 | 5 处 |
| 英文改稿：评审的票（共 72 票，10 票平） | 35 | 27 |
| 英文改稿：该改没改的地方（各 36 份） | 10 处 | 26 处 |
| 英文改稿：丢掉、说大或多加的内容（各 36 份） | 6 处 | 10 处 |

### 1.0 版对它参考的两个 skill

1.0 版和它参考的两个 skill 做过一次对比。对照组的流程是先不带规则写，再依次用这两个 skill 改。起草 12 道题，改稿 10 段文字（6 段各类文体，4 段 LaTeX 论文），每道题、每段文字各跑两遍。每组稿子由两个评审模型各自独立盲评，另外按事先定好的清单逐篇核对内容。

| | Plainspoken | 两个 skill 依次用 |
|---|---|---|
| 起草：评审的票（共 48 票，1 票平） | 34 | 13 |
| 起草：内容和清单完全对得上的稿子（各 24 篇） | 20 | 17 |
| 起草：超出材料的说法 | 4 处 | 6 处 |
| 起草：守住字数上限的稿子（各 20 篇） | 20 | 19 |
| 起草：通过全部源码检查的 LaTeX 稿（各 12 份） | 12 | 4 |
| 改稿：评审的票（共 40 票，15 票平） | 14 | 11 |
| 改稿：LaTeX 段落里丢掉的内容（各 8 份） | 0 项 | 2 项 |
| 改稿：各类文体里把结论说大的地方（各 12 份） | 1 处 | 4 处 |
| 改稿：各类文体里丢掉的内容（各 12 份） | 1 项 | 0 项 |

## 来源与许可

Plainspoken 的规则提炼自 [anti-defensive-writing](https://github.com/Kiterlin/anti-defensive-writing) 和 [humanizer](https://github.com/blader/humanizer)，两者都是 MIT 许可证，声明在 [NOTICE.md](skills/plainspoken/NOTICE.md)。Plainspoken 本身也是 [MIT 许可证](LICENSE)，各版本的改动见 [CHANGELOG.md](CHANGELOG.md)。
