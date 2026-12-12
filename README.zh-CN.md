# Plainspoken（平实）

[English](README.md) | **简体中文**

Plainspoken 是给编程代理用的写作 skill，中文名“平实”。装上以后，代理用它起草和修改写给人看的中英文文字：报告、论文、文档、邮件、博客、网页和界面文字。起草时，它照你给的材料写，用平实的句子，先说结论。修改时，它去掉防御性写法和机器腔，事实、数字和范围一律不动。

skill 是一个带 `SKILL.md` 的文件夹，Claude Code、Codex、Antigravity 和 DeepSeek Harness 都能加载这种格式。当前版本 1.0，以 MIT 许可证发布。

## 安装

先把仓库克隆到本机，再把 `skills/plainspoken` 这个文件夹链接到代理读取 skill 的目录。

```sh
git clone https://github.com/Anna-Yanamii/plainspoken.git ~/tools/plainspoken
```

| 代理 | 所有项目都用 | 只在一个项目里用 |
|---|---|---|
| Claude Code | `~/.claude/skills/plainspoken` | `.claude/skills/plainspoken` |
| Codex | `~/.agents/skills/plainspoken` | `.agents/skills/plainspoken` |
| Antigravity | `~/.gemini/config/skills/plainspoken` | `.agents/skills/plainspoken` |
| DeepSeek Harness | `~/.agents/skills/plainspoken` 或 `~/.dsh/skills/plainspoken` | `.agents/skills/plainspoken` 或 `.dsh/skills/plainspoken` |

文件夹的名字保持 `plainspoken`，六个文件放在一起，因为 `SKILL.md` 会让代理去读旁边的文件。Codex 和 DeepSeek Harness 都读 `~/.agents/skills`，链接一次两边都能用。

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

只在一个项目里用时，把文件夹复制进项目并提交。项目里的 `.agents/skills`，Codex、Antigravity 和 DeepSeek Harness 都会读。

```sh
mkdir -p .agents/skills
cp -r ~/tools/plainspoken/skills/plainspoken .agents/skills/
```

在 Windows 上，或者链接之后代理列不出这个 skill，就照同样的办法复制文件夹，不用链接。

Claude Code、Codex 和 DeepSeek Harness 会监视各自的 skill 目录，新装的 skill 不用重启就能列出来。Antigravity CLI 里运行 `/skills reload`，或者新开一个对话。还是看不到就重启代理。

更新时拉取克隆。链接安装的跟着更新，复制安装的要重新复制一次。

```sh
git -C ~/tools/plainspoken pull
```

表里的路径取自各家 2026-12-12 的文档：[Claude Code](https://code.claude.com/docs/en/skills)、[Codex](https://developers.openai.com/codex/skills)、[Antigravity](https://antigravity.google/docs/skills)、[DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/subsystems/skills.zh.md)。

## 使用

像平常一样说要写什么。任务是起草或修改写给人看的文字时，代理会自己加载这个 skill。想点名调用，在 Claude Code、Antigravity 和 DeepSeek Harness 里输入 `/plainspoken`，在 Codex 里输入 `$plainspoken`。

### 起草

把材料交给代理，说明读者是谁、篇幅多长。

```text
/plainspoken 根据 notes/outage.md 给值班群写一份故障小结，200 字以内。
```

代理把材料当作笔记：事实和每句话的分量不能改，句子由它自己写。先说结论，只写材料里有的，每个事实和每条局限只说一处。交稿前它对照材料核对每个数字、名称和条件，再数一遍字数。

### 修改

不是本次会话里写的文字，还有你要求润色的文字，都走一遍删改。

```text
/plainspoken 润色 docs/design.md，读者是新加入的贡献者。
```

删改只动措辞。它去掉防御性写法（没有内容的免责句、叠在一起的保留词、和没人提出的反驳争辩），还有 26 种机器腔，例如“不是 X，而是 Y”、复述全段的收尾句、凑数的排比和套话词。在 Claude Code 里，一个用 Opus 的子代理读 `pass.md` 来改，改完主代理对照原文核对每个数字、标识符和主张。起不了这种子代理的代理自己读 `pass.md` 来做。

你拿到改好的文字和一份简短的汇报。汇报列出删改留给你的地方：要补一个它没有的事实才能改的句子，要挪到别的段落的内容，要你来定的范围。

### 你的规则和你的文风

项目自己的写作规则和 skill 不一致时，以项目的为准。项目有自己的删改流程的，照旧用项目的。给代理指一份你的样文，它会照样文的句长、开头、连接词和标点来写。

### 文件

| 文件 | 谁读 | 内容 |
|---|---|---|
| `SKILL.md` | 主代理，每次都读 | 起草要点，各类文字的写法，什么时候删改、怎样派 |
| `zh.md` | 主代理，写中文时 | 中文起草特有的写法 |
| `paper.md` | 主代理，写论文时 | 引用的论文、数目、LaTeX 源码的写法 |
| `pass.md` | 执行删改的代理 | 可改的范围，步骤，防御性句子的分类表，26 种机器腔，汇报 |
| `pass-zh.md` | 执行删改的代理，改中文时 | 中文的句式、词表和标点 |
| `NOTICE.md` | 你 | 来源与许可声明 |

## 优点

### 稿子写完就是成品

起草要点很短，说的都是该怎么做：开头说结论，只写材料里有的，每个主张只用一种分量，每个事实只说一处。这样写出的稿子对照材料核一遍就能交，不用再清理一轮。

1.0 和它取代的做法比过一次。原来的做法是代理不带规则先写，再依次用 `anti-defensive-writing` 和 `humanizer` 过一遍。12 道起草题各跑两遍，每组稿子由两位互不知情的评审盲评，48 票里 Plainspoken 得 34 票，原来的做法 13 票，平 1 票。另有审核员按事先冻结的清单，逐篇核对这 48 篇该写到的内容。Plainspoken 的 24 篇里 20 篇没有问题，有 4 处说法超出了材料，没有缺项。原来做法的 24 篇里 17 篇没有问题，有 6 处超出材料，2 项只写了一部分。有字数要求的 20 篇，Plainspoken 全部守住，原来的做法守住 19 篇。

### 删改不动你的事实

删改可以在段落内改写、合并、拆分句子，调整句子的顺序。数字、单位、日期、名称、标识符、引用、引文、代码和公式每次都原样留下，每个主张的范围和分量、作者自己写下的局限也一样。要补新事实才能改的句子，删改不动它，写进汇报。

4 段 LaTeX 论文段落各跑两遍，审核员按冻结的计分表核对。Plainspoken 的 8 份输出没有丢内容，没有把主张说宽，也没有添加说法。依次使用的那两个 skill 丢了 2 项必须保留的内容，添了 1 处说法。6 段混合文体上，那两个 skill 把 4 处主张说宽了，Plainspoken 是 1 处。Plainspoken 丢了 1 项（一个代词改完后指代不清），那两个 skill 没有丢。盲评的票数两边持平：10 段合计 Plainspoken 14 票，那两个 skill 11 票，平 15 票。

### 主代理只读 5.5k 字符

`SKILL.md` 有 5.5k 字符，写英文时主代理只加载这一个文件。删改规则（19.7k 字符，中文另加 2.9k）由执行删改的子代理读，不占主代理的上下文。起草要点里没有禁用词表，词表放在 `pass.md` 里，那是子代理要用的地方。Plainspoken 脱胎的那两个 skill 合计 57.5k 字符，要一个接一个加载。

### 中文有自己的规则

写中文时，代理起草读 `zh.md`，删改读 `pass-zh.md`。这两个文件用中文的条目替换英文词表：防御性句式和习惯性谦辞，赋能、抓手、闭环这类套话词，翻译腔，全角标点。对比用的 12 道起草题里有 5 道是中文。

### 论文和 LaTeX

`paper.md` 告诉代理引用的论文怎么写（让被引论文作主语，只说材料里有的），英文里哪些数目写成单词，LaTeX 源码怎样照论文自己的宏、label 和引用命令来写。对比里 Plainspoken 的 12 份 LaTeX 稿全部通过源码检查。原来的做法通过 4 份，其余 8 份的宏后面少了保住空格的 `{}`。删改时，LaTeX、HTML 和 JSX 的标记算代码，原样留着。

### 数字的来历，和没有赢的地方

- 起草、删改、投票和核对全部由 Claude 模型完成（主代理 Mythos 5.2，子代理 Opus）。没有人类读者参与，在 Codex、Antigravity 和 DeepSeek Harness 上也没有测过。
- 题目是前几轮开发用过的，1.0 又是在这批起草题上选出来的，这对它有利。每一方每道题跑两遍。
- 起草的弱项是报告。两道报告题，评审以 6 比 2 选了原来的做法，因为它的报告分了节，期限更容易找到。博客两边各 4 票。
- 删改出来的句子不如那两个 skill 的顺。混合文体的段落上问评审哪一版更像人写的，Plainspoken 得 2 票，对方 12 票，平 10 票。
- 有一段本来没有问题的 LaTeX 段落，删改两遍都改写了一句本身就是论点的对比句，还拆掉了应当保留的分号。
- 更早的一次测试里，24 篇稿子有 2 处写了材料里没有的原因。

## 来源与许可

Plainspoken 提炼自 [anti-defensive-writing](https://github.com/Kiterlin/anti-defensive-writing) 和 [humanizer](https://github.com/blader/humanizer)，两者都用 MIT 许可证，声明在 [NOTICE.md](skills/plainspoken/NOTICE.md)。Plainspoken 本身用 [MIT 许可证](LICENSE)，各版本的改动见 [CHANGELOG.md](CHANGELOG.md)。
