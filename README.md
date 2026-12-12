# Plainspoken

**English** | [简体中文](README.zh-CN.md)

Plainspoken is a writing skill for coding agents. An agent that has it drafts and revises English and Chinese prose for human readers: reports, papers, documentation, emails, blog posts, web pages and interface copy. When it drafts, it writes from your material in plain sentences with the point first. When it revises, it takes out defensive writing and machine-writing habits and leaves every fact, number and scope as it was.

The skill is a folder with a `SKILL.md`, the format that Claude Code, Codex, Antigravity and DeepSeek Harness all load. This is version 1.0, released under the MIT License.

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

The folder keeps the name `plainspoken` and its six files stay together, because `SKILL.md` sends the agent to the files beside it. Codex and DeepSeek Harness both read `~/.agents/skills`, so one link serves the two of them.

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

To install it for one project, copy the folder into the project and commit it. A project's `.agents/skills` is read by Codex, Antigravity and DeepSeek Harness.

```sh
mkdir -p .agents/skills
cp -r ~/tools/plainspoken/skills/plainspoken .agents/skills/
```

On Windows, or when an agent does not list the skill after you link it, copy the folder the same way instead of linking it.

Claude Code, Codex and DeepSeek Harness watch their skill directories and list a new skill without a restart. In the Antigravity CLI, run `/skills reload` or start a new conversation. If the skill still does not show up, restart the agent.

To update, pull the clone. Linked installs follow it, and copied installs need the copy repeated.

```sh
git -C ~/tools/plainspoken pull
```

The paths are the ones each agent documented on 2026-12-12: [Claude Code](https://code.claude.com/docs/en/skills), [Codex](https://developers.openai.com/codex/skills), [Antigravity](https://antigravity.google/docs/skills), [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/subsystems/skills.md).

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

The pass changes wording only. It removes defensive writing (disclaimers that add nothing, stacked hedges, arguments with a critic nobody quoted) and 26 machine-writing habits such as "not X but Y", closing lines that restate the paragraph, forced triads and stock words. In Claude Code a subagent on Opus reads `pass.md` and does the editing, and the main agent then checks every number, identifier and claim against the original. An agent that cannot start such a subagent reads `pass.md` and runs the pass itself.

You get back the edited text and a short report. The report lists what the pass left for you: a sentence whose fix needs a fact it does not have, a move to another paragraph, or a decision on scope.

### Your rules and your voice

A project's own writing rules override the skill where the two differ, and a project that has its own wording pass keeps it. If you point the agent at a writing sample, it matches the sample's sentence length, openings, connectives and punctuation.

### Files

| File | Read by | Holds |
|---|---|---|
| `SKILL.md` | the main agent, every time | drafting rules, notes for each kind of text, when and how to run the pass |
| `zh.md` | the main agent, for Chinese | what is specific to drafting Chinese |
| `paper.md` | the main agent, for a research paper | cited work, numbers, LaTeX source |
| `pass.md` | whoever runs the pass | what may change, the steps, the table for defensive sentences, the 26 habits, the report |
| `pass-zh.md` | whoever runs the pass, for Chinese | Chinese patterns, word lists and punctuation |
| `NOTICE.md` | you | sources and licences |

## Why use it

### A draft is finished when it is written

The drafting rules are short and say what to do: open with the point, use only what the material holds, give each claim one strength and each fact one place. A draft written this way needs one check against the material and no clean-up round.

Version 1.0 was compared with the workflow it replaced, in which the agent drafts without rules and then runs `anti-defensive-writing` and `humanizer` over the draft. On 12 drafting tasks, each run twice and each pair of drafts read by two blind judges, Plainspoken's draft was preferred in 34 of 48 votes and the other in 13, with one tie. Separate reviewers checked all 48 drafts against a frozen list of what each had to say. Of Plainspoken's 24 drafts, 20 were clean, with four statements that went beyond the material and no required item cut short. Of the other 24, 17 were clean, with six such statements and two items cut short. All 20 Plainspoken drafts that had a word limit kept it, and 19 of the other 20 did.

### The pass keeps your facts

The pass may reword, merge, split and reorder sentences inside a paragraph. Numbers, units, dates, names, identifiers, citations, quoted text, code and mathematics survive every edit, and so do the scope and strength of each claim and the limitations the writer chose to state. A sentence the pass cannot fix without a new fact is left alone and reported.

On four LaTeX paper passages, two runs each, a reviewer working from a frozen rubric found no lost content, no widened claim and no added statement in Plainspoken's eight outputs. The two skills run in sequence lost two required items and added one statement. On six passages of mixed kinds, the two skills widened four claims and Plainspoken widened one, and Plainspoken lost one item (a pronoun whose referent became unclear) where the two skills lost none. Blind judges saw the two sides as level: over all ten passages Plainspoken took 14 votes, the two skills 11, and 15 were ties.

### The main agent reads 5.5k characters

`SKILL.md` is 5.5k characters, and it is all the main agent loads for English. The pass rules (19.7k characters, plus 2.9k for Chinese) are read by the subagent that runs the pass, so they stay out of the main context. The drafting rules contain no list of banned words. Those lists are in `pass.md`, where the subagent needs them. The two skills Plainspoken is distilled from come to 57.5k characters together and are loaded one after the other.

### Chinese has its own rules

For Chinese the agent reads `zh.md` when it drafts and `pass-zh.md` when it revises. These files replace the English word lists with Chinese ones: defensive sentence patterns and habitual modesty, stock words such as 赋能, 抓手 and 闭环, translationese, and full-width punctuation. Five of the 12 drafting tasks in the comparison were Chinese.

### Papers and LaTeX are covered

`paper.md` tells the agent how to write about cited work (the cited paper is the actor, and it is credited only with what your material says), which counts to spell out, and how to write LaTeX source with the paper's own macros, labels and citation commands. All 12 of Plainspoken's LaTeX drafts in the comparison passed every source check. Four of the other 12 did, and the remaining eight lacked the `{}` that keeps the space after a macro. In the pass, LaTeX, HTML and JSX markup counts as code and is left as it is.

### What the numbers rest on, and where it does not win

- Every draft, edit, vote and rubric check came from Claude models (Opus subagents under a Mythos 5.2 main agent). No human readers took part, and nothing has been measured in Codex, Antigravity or DeepSeek Harness.
- The tasks were reused from earlier rounds of development, and 1.0 was chosen on the drafting tasks, which favours it. Each side ran each task twice.
- Reports are the weak spot in drafting. On the two report tasks the judges preferred the other workflow by six votes to two, because its reports were divided into sections and the deadline was easier to find. Blog posts were level at four votes each.
- Sentences that come out of the pass read less smoothly than those of the two skills. On the passages of mixed kinds the judges were asked which version read more like a person wrote it, and Plainspoken took two votes to twelve, with ten ties.
- In one clean LaTeX paragraph the pass rewrote a contrast that was itself the argument and split semicolons that should have stayed, in both runs.
- An earlier test of 24 drafts had two places where a draft gave a reason that the material did not contain.

## Sources and licence

Plainspoken is distilled from [anti-defensive-writing](https://github.com/Kiterlin/anti-defensive-writing) and [humanizer](https://github.com/blader/humanizer), both under the MIT License. Their notices are in [NOTICE.md](skills/plainspoken/NOTICE.md). Plainspoken itself is under the [MIT License](LICENSE), and the changes in each version are in [CHANGELOG.md](CHANGELOG.md).
