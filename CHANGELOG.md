# Changelog

## 2.0 (2026-12-22)

Development version v8.0. The files under `en/` and `zh/` are unchanged, and `SKILL.md` differs only in the `license` and `metadata.version` lines of its front matter.

**If you installed by copying, delete the old folder before you copy the new one.** Files have moved, and the old ones would stay behind.

- The rules are split by language and by kind of text. `SKILL.md` now says which files to read: usually a general card and one for the kind of text, under `en/` or `zh/`. `zh.md` and `paper.md` are gone. `pass.md` and `pass-zh.md` are now in `zh/`, and English has its own `en/pass.md`.
- Drafting has cards for research papers, reports and emails in both languages, for rebuttals in English, and for READMEs, documentation, essays and interface copy in Chinese.
- The English pass has two new sections. One repairs overloaded sentences, unclear references and imprecise statistical wording in papers, reports and rebuttals. The other covers rebuttals: it cuts repeated thanks and pleas for a higher score, and keeps what is done apart from what is planned.
- The English pass also cuts an opening that only says how important a field is, and keeps an opening with a figure, a cited finding or the gap the text addresses.
- The Chinese pass is the one from 1.1, word for word. A rewritten one was tested and did no better.

## 1.1 (2026-12-19)

Development version v7.12a. The drafting rules are those of 1.0: `zh.md` and `paper.md` are unchanged, and `SKILL.md` differs only in its version number. The pass in `pass.md` and `pass-zh.md` has three changes.

- When the pass removes an objection nobody raised, the fact that answered it stays as that fact, and the objection's subject does not become a claim. "Some may doubt the labels; however, two annotators agreed on 94% of items" becomes "Two annotators agreed on 94% of items".
- In interface copy, a title or a button left with only a generic word (Get started, Learn more) is relabelled with what it does, in words the page already states. Every key stays, an emptied string included.
- When the pass cuts a sentence that carried a measurement condition or a word for a result's standing (estimated, preliminary, single run), the condition or the word goes into the sentence that gives the result or describes the measurement. It no longer stays behind as a sentence of its own that names no result.

## 1.0 (2026-12-12)

First public release. It is development version v7.4: `zh.md`, `paper.md`, `pass.md` and `pass-zh.md` are unchanged, and `SKILL.md` differs only in the `license` and `metadata.version` lines added to its front matter.

- Drafting rules for English and Chinese in `SKILL.md` and `zh.md`, with notes for reports, papers, documentation, emails, blog posts, web pages and interface copy.
- `paper.md` for research papers: cited work, numbers and LaTeX source.
- The pass in `pass.md` and `pass-zh.md`: a table for defensive sentences and 26 machine-writing habits, run by a subagent where the agent has one.
- Install paths for Claude Code, Codex, Antigravity and DeepSeek Harness in the README.
