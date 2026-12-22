# Plainspoken

**English** | [简体中文](README.zh-CN.md)

Plainspoken is a writing skill for coding agents. An agent that has it drafts and revises English and Chinese prose for human readers: reports, papers, rebuttals, documentation, emails, blog posts, web pages and interface copy. When it drafts, it writes from your material in plain sentences with the point first. When it revises, it takes out defensive writing and machine-writing habits and leaves every fact, number and scope as it was.

Two examples of a revision, from the rule files:

> We do not claim that these three corpora represent all clinical text.
>
> becomes: The three corpora cover discharge summaries, radiology reports and nursing notes.

> This may potentially indicate that the patch could reduce memory use.
>
> becomes: The patch reduces peak memory in both workloads we ran.

The skill is a folder with a `SKILL.md`, the format that Claude Code, Codex, Antigravity and DeepSeek Harness all load. This is version 2.0, released under the MIT License.

## Install

Clone the repository once, then link the folder `skills/plainspoken` into the directory your agent reads skills from.

```sh
git clone https://github.com/Anna-Yanamii/plainspoken.git ~/tools/plainspoken
```

| Agent | For all your projects | For one project |
|---|---|---|
| Claude Code | `~/.claude/skills/plainspoken` | `.claude/skills/plainspoken` |
| Codex | `~/.agents/skills/plainspoken` | `.agents/skills/plainspoken` |
| Antigravity | `~/.gemini/config/skills/plainspoken` | `.agents/skills/plainspoken` |
| DeepSeek Harness | `~/.agents/skills/plainspoken` or `~/.dsh/skills/plainspoken` | `.agents/skills/plainspoken` or `.dsh/skills/plainspoken` |

The folder keeps the name `plainspoken` and everything in it stays together, because `SKILL.md` sends the agent to the files under `en/` and `zh/`. Codex, DeepSeek Harness, and the Antigravity App and CLI all read `~/.agents/skills`, so one link serves them all. The Antigravity IDE does not list that directory, so use the one in the table there.

```sh
# Claude Code
mkdir -p ~/.claude/skills
ln -s ~/tools/plainspoken/skills/plainspoken ~/.claude/skills/plainspoken

# Codex and DeepSeek Harness
mkdir -p ~/.agents/skills
ln -s ~/tools/plainspoken/skills/plainspoken ~/.agents/skills/plainspoken

# Antigravity
mkdir -p ~/.gemini/config/skills
ln -s ~/tools/plainspoken/skills/plainspoken ~/.gemini/config/skills/plainspoken
```

To install it for one project, copy the folder into the project and commit it. The right-hand column of the table gives the directory. The one used below, `.agents/skills`, is read by Codex, Antigravity and DeepSeek Harness.

```sh
mkdir -p .agents/skills
cp -r ~/tools/plainspoken/skills/plainspoken .agents/skills/
```

On Windows, or when an agent does not list the skill after you link it, copy the folder the same way instead of linking it.

Claude Code, Codex and DeepSeek Harness watch their skill directories and list a new skill without a restart. In the Antigravity CLI, run `/skills reload` or start a new conversation. If the skill still does not show up, restart the agent.

To update, pull the clone. Linked installs follow it. For a copied install, delete the old folder and copy again: version 2.0 moved files, and the old ones would stay behind.

```sh
git -C ~/tools/plainspoken pull
```

The paths are the ones each agent documented on 2026-12-22: [Claude Code](https://code.claude.com/docs/en/skills), [Codex](https://learn.chatgpt.com/docs/build-skills), [Antigravity](https://antigravity.google/docs/skills), [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/subsystems/skills.md).

## Use

Ask for the writing in ordinary words, and the agent loads the skill when the task is drafting or revising prose people will read. To load it by name, type `/plainspoken` in Claude Code, Antigravity and DeepSeek Harness, or `$plainspoken` in Codex.

### Drafting

Give the agent the material and say who reads the text and how long it may be.

```text
/plainspoken Write the incident summary for the on-call channel from notes/outage.md. Under 200 words.
```

The agent treats the material as notes. The facts and their strength are fixed, and the sentences are its own: the point first, only what the material holds, one place for each fact and each limitation. Before it hands the draft over it checks every number, name and condition against the material and counts the length.

### Revising

Text the agent did not write in this session, and any text you ask it to polish, goes through the pass.

```text
/plainspoken Polish docs/design.md. The readers are new contributors.
```

The pass changes wording only. It removes defensive writing (disclaimers that add nothing, stacked hedges, arguments with a critic nobody quoted) and 26 machine-writing habits such as "not X but Y", closing lines that restate the paragraph, forced triads and stock phrases. In English papers, reports and rebuttals it also repairs overloaded sentences, unclear references and imprecise statistical wording. In Claude Code a subagent on Opus reads the pass rules and does the editing, and the main agent then checks every number, identifier and claim against the original. An agent that cannot start such a subagent reads the rules and runs the pass itself.

You get back the edited text and a short report. The report lists what the pass left for you: a sentence whose fix needs a fact it does not have, a move to another paragraph, or a decision on scope.

### Your rules and your voice

A project's own writing rules override the skill where the two differ, and a project that has its own wording pass keeps it. If you point the agent at a writing sample, it matches the sample's sentence length, openings, connectives and punctuation.

### Files

| File | Read by | Holds |
|---|---|---|
| `SKILL.md` | the main agent, every time | which cards to read for which text, when and how to run the pass |
| `en/draft.md`, `zh/draft.md` | the main agent, to draft | the general drafting rules. Chinese essays and interface copy skip them and use their own card |
| the other cards in `en/` | the main agent, for that kind of text | papers, rebuttals, reports, emails |
| the other cards in `zh/` | the main agent, for that kind of text | papers, reports, READMEs, documentation, emails, essays, interface copy |
| `en/pass.md` | whoever revises English | what may change, the steps, the table for defensive sentences, the 26 habits, rules for papers and rebuttals, the report |
| `zh/pass.md`, `zh/pass-zh.md` | whoever revises Chinese | the first holds the scope, the steps, the table, the 26 habits and the report, the second the Chinese patterns, word lists and punctuation |
| `NOTICE.md` | you | sources and licences |

## Why use it

### The pass keeps what you wrote

`en/pass.md` and `zh/pass.md` list what no edit may touch: numbers, units, dates, names, identifiers, citations, quoted text, code and mathematics, the scope and strength of each claim, and the limitations the writer chose to state. A sentence with nothing wrong in it stays word for word.

### The rules are loaded before the first sentence

The agent drafts with the rules already in context, so a finished draft needs no second round of edits. The drafting rules are short and say what to do. They hold no list of banned words, because a model tends to write the words it has just read. Those lists are in the pass rules, which the subagent reads.

### It takes little context

To draft, the agent loads `SKILL.md`, which is 2.0k characters, and one or two cards for the language and the kind of text: 3.5k to 7.9k characters in English, 0.4k to 2.2k in Chinese. The pass rules are 34.9k characters for English and 24.0k for Chinese, and only the subagent that runs the pass reads them. The two skills Plainspoken draws on, `anti-defensive-writing` and `humanizer`, come to 57.5k characters together and are loaded one after the other.

### Chinese has its own rules

For Chinese the agent reads the cards in `zh/` when it drafts, and `zh/pass.md` with `zh/pass-zh.md` when it revises. They cover what goes wrong in Chinese: defensive sentence patterns, habitual modesty, stock words such as 赋能, 抓手 and 闭环, translationese, and full-width punctuation.

### Papers, rebuttals and LaTeX are covered

For a research paper the agent also reads `en/paper.md` or `zh/paper.md`. Related work is grouped by topic, each method, condition and figure stays with the paper it came from, and no paper is credited with more than your material says. For a rebuttal in English it reads `en/rebuttal.md`: each point gets a direct answer, and what the paper already has, what you have since done and what you plan to change stay apart. LaTeX source is written with the paper's own macros, labels and citation commands. In the pass, LaTeX, HTML and JSX markup counts as code and is left alone.

## Test results

### Version 2.0 against 1.1

There were 22 drafting tasks in English and Chinese and 12 English passages to revise, each run three times. One judge model read every pair blind, twice, in opposite orders. Two auditors checked every output against a list fixed in advance, and a third settled the points where they differed. The rules for revising Chinese are those of 1.1, so they are not in the table.

| | 2.0 | 1.1 |
|---|---|---|
| Drafting: judge's votes (132, two ties) | 92 | 38 |
| Drafting: which reads more like a person wrote it (132, one tie) | 92 | 39 |
| Drafting: drafts that matched the list in full (66 each) | 56 | 50 |
| Drafting: statements beyond the material | 3 | 5 |
| Revising English: judge's votes (72, ten ties) | 35 | 27 |
| Revising English: problems left in (36 outputs each) | 10 | 26 |
| Revising English: content lost, widened or added (36 outputs each) | 6 | 10 |

### Version 1.0 against the two skills it draws on

Version 1.0 was compared once with the two skills it draws on. In that workflow the agent drafts without rules and then runs the two skills over the draft in turn. There were 12 drafting tasks and 10 passages to revise (six of mixed kinds, four from LaTeX papers), each run twice. Two judge models read each pair of outputs blind and independently, and every output was checked against a list of required content fixed in advance.

| | Plainspoken | The two skills in sequence |
|---|---|---|
| Drafting: judges' votes (48, one tie) | 34 | 13 |
| Drafting: drafts that matched the list in full (24 each) | 20 | 17 |
| Drafting: statements beyond the material | 4 | 6 |
| Drafting: drafts that kept their word limit (20 each) | 20 | 19 |
| Drafting: LaTeX drafts that passed every source check (12 each) | 12 | 4 |
| Revising: judges' votes (40, 15 ties) | 14 | 11 |
| Revising: required content lost in LaTeX passages (8 outputs each) | 0 | 2 |
| Revising: claims widened in mixed passages (12 outputs each) | 1 | 4 |
| Revising: required content lost in mixed passages (12 outputs each) | 1 | 0 |

## Sources and licence

Plainspoken's rules are distilled from [anti-defensive-writing](https://github.com/Kiterlin/anti-defensive-writing) and [humanizer](https://github.com/blader/humanizer), both under the MIT License. Their notices are in [NOTICE.md](skills/plainspoken/NOTICE.md). Plainspoken itself is under the [MIT License](LICENSE), and the changes in each version are in [CHANGELOG.md](CHANGELOG.md).
