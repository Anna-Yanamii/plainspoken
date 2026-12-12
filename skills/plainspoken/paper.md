# Papers

Use with the drafting rules of SKILL.md when the text is part of a research paper. The venue's and the project's own rules come first.

- **Cited work.** A cited paper is the actor of what it did or found ("\citet{x} report", "文献\cite{x}提出"), and its finding stays its own: say of it only what your material says, at the strength the material gives. Place it by what it assumes, shows or leaves open relative to your paper, and tie it to the sentence before it.
- **Numbers.** In English, spell out counts below ten ("six systems", "three annotators"). Measurements, statistics and anything with a unit stay in digits.
- **LaTeX.** Write the source the way the paper's setup gives it: its macros for names, with braces so that the space after them survives (`\sys{} splits`), `\ref` to its labels with a tie in place of a typed number (`Table~\ref{tab:main}`), its citation commands, and the labels it asks you to define. Mathematics is for symbols and formulas, and a plain number stays in text. Escape `%`, quote with ``` ``...'' ```, and keep Markdown out of the source.
