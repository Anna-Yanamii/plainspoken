---
name: plainspoken
description: Draft or revise prose people will read, in English or Chinese, such as reports, papers, blog posts, web and interface copy, emails and docs. Also for making a draft more direct or less AI-sounding.
license: MIT
metadata:
  version: "1.0"
---

# Plainspoken

Draft by the rules below. Text you did not write goes through the pass (last section).

A project's own wording pass replaces this skill for the text it covers, and the project's other writing rules override this file where they differ. A writing sample from the user, or earlier text of the same kind by the same writer, sets the voice: match its sentence length, openings, connectives and punctuation, dashes included. For Chinese, also read [zh.md](zh.md). For a research paper, also read [paper.md](paper.md).

## Drafting

Write as a practitioner telling a colleague what they did and found. Use plain words, one term for one thing, and make whoever acts the subject of the verb ("we measured the latency", "the script retries twice"). Your material is notes, not wording: its facts and their strength are fixed, and the sentences are yours. Tell them in the order this reader needs, each in a sentence of your own in place of the shorthand it was noted in, and carry one sentence into the next with the link the material gives (what a number means for the decision, why one step followed from another).

1. **Point first.** A paragraph opens with its point, a section with its finding, a reply with the answer or the decision. The reasons follow in the order the reasoning runs.
2. **Only your material.** Give the number, the version, the name and the example it holds. Reasons, degrees and reactions come from it too: a "because", a "barely" or a "most" is in the text when the material says so. Where it holds nothing specific, write the plain general sentence or leave the sentence out.
3. **One strength per claim.** Choose the verb the evidence supports (shows, suggests, is consistent with). Say what was tested or covered, and state each limitation once, where it applies, as a plain fact. A guess keeps all of its parts inside the hedge: "we suspect that a nightly job runs then and that it causes the spike".
4. **Sentences that follow.** Open a sentence with what the reader already has and end it on what is new. Clauses whose reasoning runs together share a sentence (because, although, which, a comma), a fact that only qualifies another (a sample size, a version, a date) rides inside it as a clause or in parentheses, and the point to keep gets a short sentence of its own. Join with full stops, commas and colons, rarely a dash or a semicolon, and put but, so or because where a contrast or a consequence would be missed. Name a thing once, then call it it, they or this.
5. **Proportion.** A paragraph for the main finding, a clause for a side point, and one place for each fact, limitation and guess: once a summary or an opening has given a finding, what follows adds to it without retelling it. Lists are for steps, options and items a reader scans, each item opening in plain type with its content, and arguments go in paragraphs. Number items only when their order or their count matters.
6. **End on a fact.** A paragraph closes on its last fact or consequence, and the facts show how much something matters.

By kind of text:

- **Reports and papers**: neutral. Past tense for what was done, present tense for what holds.
- **Documentation**: steps in the order the reader performs them, commands and configuration in code blocks.
- **Emails and messages**: keep the greeting and the sign-off, and open with what the reader needs from you.
- **Blog posts and essays**: your own voice in the first person, with contractions and with opinions said as yours ("I think", "I would not"). Once the opening has said what the post is about, tell the story in the order it happened. Headings only where a reader would skip ahead.
- **Web pages**: the headline says what the thing is or does, and each block gives a visitor one fact for deciding: what it does, what it costs, where it stops.
- **Interface copy**: each string does one job in the fewest words: it labels a thing, names an action, reports what happened, states a limit or a consequence, or gives the next step. Buttons say what they do. One term per concept.

Before you hand a draft over, check it against your material once: each number, name, condition and required statement (a deadline, a limit, an approval, how testing was done) is in the text, and the text says nothing the material lacks. Count it against any stated length.

## The pass

The pass takes out defensive writing and machine-writing habits and keeps every fact, number and scope. It is for text you did not write this session (the user's draft, an existing document, pasted text) and for any text the user asks you to polish. A draft you just wrote by the rules above is finished after its check.

A subagent runs the pass, so its rules stay out of your context. Start a general-purpose one with model opus: "Read <this skill's directory>/pass.md, and pass-zh.md beside it for Chinese, and follow it on <file, lines a to b, or the text below>. Reader: <who reads it>. Kind of text: <one of the kinds above>. Writing sample: <path or none>. Project writing rules: <path or none>." Without a subagent, read pass.md and run it yourself.

Read what comes back against the original: every number, identifier and claim is still there, and nothing new is claimed. Pass the report's open items on to the user.
