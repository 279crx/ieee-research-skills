# IEEE Research Skills

Six reusable Codex skills for writing and reviewing IEEE Transactions and related control-theory papers, with emphasis on automatic control, distributionally robust optimization (DRO), stochastic systems, and multi-agent systems.

## Skills

| Skill | Use |
| --- | --- |
| [ieee-abstract](ieee-abstract) | Draft and evaluate abstracts and Index Terms. |
| [ieee-introduction](ieee-introduction) | Build research motivation, literature positioning, and contribution statements. |
| [ieee-problem-formulation](ieee-problem-formulation) | Formulate and review mathematical models, assumptions, objectives, and constraints. |
| [ieee-main-results](ieee-main-results) | Derive, organize, and repair lemmas, theorems, and proofs. |
| [ieee-theory-reviewer](ieee-theory-reviewer) | Audit mathematical correctness, proof dependencies, and counterexamples. |
| [ieee-polish](ieee-polish) | Polish and translate manuscript text while preserving notation and mathematical meaning. |

## Installation

Clone or download this repository, then copy the desired skill directories into your Codex user skills directory (typically `~/.codex/skills/`). Keep the contents of each skill directory together, including its `SKILL.md`, agent metadata, and supporting references when present.

## Usage

Invoke a skill by name in Codex and provide your manuscript or technical notes. For example:

- `$ieee-abstract Draft an IEEE TAC abstract from my manuscript.`
- `$ieee-main-results Repair the proof of Theorem 2 under the existing assumptions.`
- `$ieee-theory-reviewer Audit the revised proof and identify any remaining mathematical gaps.`

Each skill's `SKILL.md` describes its scope and workflow.
