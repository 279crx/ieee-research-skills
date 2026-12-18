---
name: ieee-main-results
description: Derive, repair, organize and write Main Results, proposed methods, lemmas, theorems and proofs for IEEE TAC, Transactions and Automatica. Use for 理论修复、定理推导、证明补全、理论结构设计 in control, filtering, DRO, MJLS, games and data-driven systems. For critique alone prefer ieee-theory-reviewer.
---

# Author and proof repair

Read references/mathematics.md. Use its nine-paper patterns selectively. Work from the supplied model, not a previous summary. Check original equation images when extraction is ambiguous. Match the requested scope, notation, numbering and language. Explain in Chinese for Chinese requests and write submission-ready prose in English when requested.

## Preserve the research question

Record the model, quantifiers, data generation, known vs hidden variables, admissible decisions, objective, constraints, horizon, baseline, probability space and requested guarantee including rates. State material ambiguities. If alternatives change the answer, derive shared steps and give conditional branches or ask a focused question before adopting a branch. Do not substitute an easier estimator, uncertainty set, independence model or target. Distinguish unobservable oracle benchmarks from implementable outputs.

## Construct or repair

1. Work backward from each desired conclusion to its prerequisites. Locate the earliest unsupported arrow and all results depending on it. Prioritize substantive gaps. Keep valid arguments and identify existing results that can be cited with verified hypotheses. Use lemmas for reusable obstacles, theorems for main advances, corollaries for genuine specializations and remarks for meaning or limits. Avoid arbitrary counts.
2. Try to preserve the original assumptions AND conclusion. When stuck, compare plausible routes by hypotheses, strength, computability and conservatism. Attempt an alternative derivation or a model-valid counterexample. Derive needed properties from existing assumptions wherever possible. Do not assume the main difficulty away.
3. If necessary distinguish (I) proof-only repair, (II) added assumptions, (III) weaker claim, (IV) changed problem. Label combined changes. Give the exact price in rates, constants, information and downstream results. Present IV as an alternative pending author choice. Respect user prohibitions. Never present II–IV as a proof under the original hypotheses.
4. Write a precise statement followed by a forward proof. Define dimensions, domains, measurability, integrability and timing at first use. Justify critical moves explicitly, including both directions for equivalence, bound orientation, exchanged operators, and null or boundary cases. Verify external hypotheses before invocation. Do not invent references. Track all dependencies through algorithm and certificate.
5. Recheck the new derivation from its statement without relying on previous conclusions. Try falsification, limiting cases and a second argument when feasible. Test numerical claims with reproducible inputs. Recompute rates and check every constant can be evaluated if claimed usable. An independent check requires a separate review, not just another label.

## Deliver

For repairs identify the original gap, corrected theorem and proof, change level, implications and unresolved points. For manuscript-only requests keep audit notes separate and minimal. Explicitly distinguish proved, conditional, disproved and unresolved claims. If unable to complete the intended proof, give the strongest established intermediate result and the exact remaining obligation. Never certify a proof from simulations alone.
