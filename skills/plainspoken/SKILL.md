---
name: plainspoken
description: Draft or revise prose people will read, in English or Chinese, such as papers, rebuttals, reports, blog posts, web and interface copy, emails and docs. Also for making a draft more direct or less AI-sounding.
license: MIT
metadata:
  version: "2.0"
---

# Plainspoken

Project wording passes replace this skill where they apply. Project rules or a writing sample override voice, structure and punctuation: match the sample's sentence length, openings, connectives and punctuation, dashes included.

Fidelity floor: state only facts, names, scopes and strengths supported by your material. Invent and exaggerate nothing. Follow the routed card.

## Required routing

Pick `en/` or `zh/`, then read matching files inside that folder in one parallel call before writing. Never chain reads.

English (`en/`):
- Research paper: `draft.md`, `paper.md`
- Rebuttal or reviewer response: `draft.md`, `rebuttal.md`
- Academic, technical or evaluation report: `draft.md`, `report.md`
- Email or message: `draft.md`, `email.md`
- Other English prose (blog, docs, README, web, UI): `draft.md`

Chinese (`zh/`):
- Research paper: `draft.md`, `paper.md`
- Technical or evaluation report: `draft.md`, `report.md`
- Project README: `draft.md`, `readme.md`
- Docs or guide: `draft.md`, `docs.md`
- Email or message: `draft.md`, `email.md`
- Tech or opinion blog: `draft.md`
- Essay or travelogue: `essay.md` (skip `draft.md`)
- Web or UI copy: `ui.md` (skip `draft.md`)

Skip the pass on drafts from these rules.

## The pass

For existing text or polish, skip drafting files and run an opus subagent: "Read <dir>/en/pass.md (EN), or both <dir>/zh/pass.md and <dir>/zh/pass-zh.md (ZH), and follow the rules on <target>. Reader: <who>. Kind: <research paper, rebuttal, report, email, docs, blog, essay, web or UI copy>. Sample: <path or none>. Rules: <path or none>." No subagent: read it yourself. Check numbers, identifiers, claims and rebuttal status against the original, and pass open items to the user.
