# Plainspoken: notes for agents

This repository ships one skill, `skills/plainspoken/`. It makes an agent draft and revise English and Chinese prose for human readers. What you do here depends on what the user asked for.

## Asked to install it

Link or copy the whole folder `skills/plainspoken` into the skill directory of the agent the user names. The directories for Claude Code, Codex, Antigravity and DeepSeek Harness are in `README.md` under "Install". Keep the folder name `plainspoken` and everything in it, because `SKILL.md` sends the agent to the files under `en/` and `zh/`. If an older copy is there, replace the whole folder instead of copying over it, because version 2.0 moved files. Ask whether the user wants it for all projects or for one before you choose a directory.

## Asked to write or revise prose

Read `skills/plainspoken/SKILL.md` and follow it. It tells you which other file to read and when:

- Drafting: `SKILL.md`, then the one or two cards it names under `en/` or `zh/` for the language and the kind of text.
- Text you did not write in this session, and text the user asks you to polish: the pass. Start a subagent that reads `en/pass.md`, or `zh/pass.md` and `zh/pass-zh.md` for Chinese. If you cannot start one, read those files and run the pass yourself.

Leave the pass files unread while you draft. Their word lists belong in the context of whoever runs the pass.

After a pass, compare the result with the original: every number, identifier and claim is still there, and nothing new is claimed. Give the user the open items from the pass's report.

The user's project rules come first. Where a project has its own writing rules, they override this skill.

## Asked to change this repository

- `SKILL.md` and the files under `en/` and `zh/` are released as tested. Propose a change to them in an issue and leave the files as they are.
- `README.md` and `README.zh-CN.md` say the same things in two languages. Change them together.
- The version is in two places: `metadata.version` in the front matter of `SKILL.md`, and `CHANGELOG.md`.
