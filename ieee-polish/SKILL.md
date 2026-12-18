---
name: ieee-polish
description: >-
  Polish or translate existing English or Chinese drafts for IEEE journals,
  especially Transactions papers in control, estimation, networked systems,
  DRO, stochastic control, filtering, games and instrumentation. Use for IEEE论文润色、学术翻译、审稿人视角改稿,
  including abstracts, introductions, contributions, problem formulations,
  assumptions, theorems, proofs, and numerical results.
---

# IEEE Polish

## Choose the scope

- For a sentence or paragraph, edit within its role and return copy-ready English. For a section, check the order of its technical claims before editing. For reviewer-style feedback, diagnose the major issues before providing a rewrite.
- Use the named journal and the manuscript's existing template. If the user says only IEEE, default to the concise TAC style of the supplied control papers. Follow current official instructions when a request depends on an exact formatting or submission requirement.
- For Chinese drafts, preserve the argument and technical terminology in idiomatic English. Give revision notes in the user's language. Keep response length and structure proportional to the passage.
- Load [section and venue patterns](references/section-and-venue-patterns.md) for the applicable section and target, particularly for structural edits.

- For manuscript polishing, consult [nine-paper style guide](references/nine-paper-style.md). Use the closest rhetorical situation. The examples are editorial guidance, not required templates.

## Preserve the author’s argument

- Default to a faithful edit. For language-only requests, keep paragraph order and technical claims. For structural revision, repair transitions and move definitions before use where possible. Preserve references with the statements they support.
- Keep all equations, math spans, macros, labels, numbering, citation keys and cross-references unchanged unless explicitly asked to correct them. Check the original and revision side by side before returning. Report an apparent mathematical error separately with its location and consequence. Do not silently introduce independence, stationarity, observability, compactness, uniqueness or a different estimator.
- When a term, assumption or condition is unclear, state exactly which inference depends on it. Separate model ambiguity, missing justification and demonstrable error. If one choice changes the problem, offer conditional wording. Do not turn a proof gap into a stronger statement through more confident prose.
- For full-paper edits, track symbols, acronyms, tense, method names, baseline and claim strength across abstract, introduction, results and conclusion. Flag conflicting numbers or mismatched theorem references. Use the author’s target template. Keep a proof audit separate from copyediting.

## Edit for technical meaning

1. Identify the system, information pattern, design goal, and claim scope from the supplied text. Keep author-defined terminology, notation, LaTeX commands, equation labels and citation keys consistent.
2. Put the technical object first. Use concrete subjects and verbs. Name what a method estimates, enforces or computes. Delete throat-clearing and redundant roadmap sentences. Vary the syntax with the technical function of the sentence.
3. Preserve modal strength and mathematical semantics. Track known, observed, estimated, fixed unknown and time-varying quantities. Preserve quantifiers, conditioning, inequality directions, time indices, and the order of expectations and optimization operators. Distinguish sufficiency from equivalence and feasibility from optimality.
4. Tie each technical claim to its evidence. Use the theorem for proved guarantees and the experiment for observed results within the tested conditions. Avoid superlatives, unsupported novelty and invented references, lemmas, assumptions or numerical gains.
5. Compare the revision against the original. If the wording cannot be improved safely without resolving an ambiguity, preserve the mathematically defensible reading and flag the exact ambiguity. Suggest a technical correction separately if warranted.

## Return the result

Return the edited passage first unless the user requests critique first. For a single passage, add revision notes only for substantive changes or unresolved issues. For multi-paragraph or structural revision, briefly explain what moved and why. Preserve raw LaTeX syntax when the user needs a paste-ready LaTeX passage. Compare versions side by side only when asked.
