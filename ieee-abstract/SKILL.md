---
name: ieee-abstract
description: Draft, rewrite, translate, or evaluate IEEE Transactions abstracts and Index Terms from manuscripts, technical notes, or Chinese drafts. Use for IEEE 摘要撰写与润色, especially automatic control, filtering, distributionally robust optimization, games, and multiagent systems.
---

# IEEE Transactions abstract

Identify the target manuscript and journal. Treat example papers as style guides only. For a requested synthesis of several papers, frame a review, state its scope and organizing question, and attribute individual findings to their settings. Never merge independent results into a claimed new contribution.

Read the formulation, main results and assumptions, numerical comparisons, and conclusion where supplied. Privately map each claim to its source. If only a draft is supplied, preserve its technical scope and flag any consequential uncertainty separately.

Write one self-contained English paragraph beginning with **Abstract—**. Aim for 150–200 words by default, adapting to venue, user limits, and available evidence. Use these moves flexibly.

1. Open with the specific decision or inference problem, system class, and information available. Introduce motivation only where it explains the obstacle.
2. Identify what makes a conventional solution inadequate. Connect this directly to the main technical idea. Explain how the method works instead of listing algorithm names.
3. State the strongest supported result with decisive conditions. For theory papers allow the theorem to close the abstract. For applied work close with the test setting, baseline, metric, and verified effect if available.
4. For reviews, close with a comparative insight grounded in the selected studies. For editing, retain the author's contribution and avoid adding novelty claims.

Check the following before delivery.

- For DRO, identify what distribution is uncertain, how the ambiguity set is built, and whether robustness applies to a cost, constraints, or both. Distinguish a Wasserstein penalty from a ball constraint and exact reformulation from conservative approximation.
- Separate sampling confidence from constraint satisfaction probability, recursive feasibility from stability, and convergence of an algorithm from convergence of system states. Preserve the mode of convergence. Distinguish a bound on estimation error from optimality and equilibrium existence from uniqueness.
- Use simulations to report observed outcomes only. Preserve baseline, units, direction of change and test conditions. Omit unsupported numbers and generic claims of effectiveness.
- Use precise verbs, minimal acronyms defined on first use, varied syntax, and no citations, displayed equations, section references, or promotional adjectives. Check word count silently.
- Add **Index Terms—** with three to five alphabetized technical phrases unless the user requests only the abstract. Provide critique or alternative versions only when requested or when a material evidence gap requires a short note.
