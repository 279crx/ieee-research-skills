---
name: ieee-problem-formulation
description: Draft, translate, revise, or referee IEEE Transactions Problem Formulation or Problem Statement sections for distributionally robust optimization (DRO), stochastic control, filtering, Markov jump systems, distributed optimization, and games. Use for 问题描述、数学建模、模糊集、机会约束、假设与公式检查.
---

# IEEE Problem Formulation

Read references/dro.md for model-specific checks and examples. Identify the user's manuscript separately from style examples. Inspect dynamics, introduction, later theorems and algorithms where provided. Preserve notation, numbering, and technical intent. Avoid importing assumptions from examples.

## Build the model

1. Identify the decision maker, decision time, observable history, unknown quantities, performance criterion and required guarantee. If a missing choice changes the problem, present conditional alternatives or ask one focused question. Label proposed assumptions.
2. Introduce the physical system or optimization setting, spaces, dimensions, index ranges, initial conditions, graph, observation model and independence assumptions as applicable. Define admissible policies by their information sets. State what data are available offline and online.
3. Show the nominal criterion when it reveals where the unknown law enters. State exactly which law is ambiguous, which facts about it are known, and how those facts define a nonempty ambiguity set. Explain each assumption near its first use.
4. Select the appropriate branch in references/dro.md. Define the induced expectation or probability measure, horizon, constraints and quantifier order. State whether nature chooses once or repeatedly. Collect the decision variables, objective, constraints and required performance in one numbered problem or precise design task.
5. Separate original problem, restricted policy class, sufficient condition and computational reformulation. Introduce a feedback parameterization early when needed to define the task. Reserve proofs and solution algorithms for later sections.

## Deliver and audit

Default to IEEE-style English manuscript prose with LaTeX equations, followed by concise reviewer notes in the user's language unless only manuscript text is requested. For critique-only tasks prioritize correctness and do not rewrite unless requested. For each substantive issue give the affected expression, mathematical consequence, and smallest defensible fix. Check consistency against later claims. Never silently strengthen assumptions, invent citations or assert an optimizer exists without support. Avoid imposing a fixed subsection order or word count.
