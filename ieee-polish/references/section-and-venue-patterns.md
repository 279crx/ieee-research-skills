# IEEE section and venue patterns

## Manuscript sections

| Section | Editing sequence |
|---|---|
| Abstract | Identify the system, task and decisive difficulty. State the mechanism and its exact guarantee. Report the evaluation outcome within its tested scope. Keep only details needed to understand the result. |
| Introduction | Move from the technical setting to the closest work, the limiting assumption and its consequence, and the capability introduced in this paper. Support the contrast with the supplied citations. |
| Contributions | Give each item a distinct technical output, such as a formulation, design, guarantee, or finding. Explain what changes relative to the closest work. Merge redundant method descriptions. |
| Preliminaries | Introduce only the notation and established results used later. Keep prior results and the paper's own assumptions identifiable. |
| Problem formulation | Define the system, observed and unknown quantities, admissible designs and criterion in dependency order. State explicitly what each agent can access and when that information is available, if supplied. |
| Assumptions and remarks | State an assumption in verifiable terms. Use a remark to explain its role, scope, or trade-off when the draft provides a basis for that explanation. |
| Theorems and proofs | Name the assumptions, applicable conditions, and conclusion. Make proof dependencies traceable by identifying the lemma, conditioning argument, inequality or identity that supports each nontrivial step. Treat a sufficient LMI and an exact reformulation differently. |
| Numerical results | Link each example to a question. Name the baseline, metric and comparison conditions where supplied. State what the result shows. Reserve broad generalizations for claims supported by evidence. |

## Venue calibration

- **TAC** — Foreground the model class, the mathematical obstacle, and the scope of the guarantee. Distinguish a tractable surrogate, an upper bound, and an equivalent reformulation. For equilibrium, stability, and feasibility claims, state their conditions separately.
- **TCNS** — Explain how local information, network topology, communication and protocol timing affect the estimation or control problem. Keep the state, actions, decision timing and criterion distinct when editing a game-theoretic formulation.
- **TCYB** — In data-driven estimation or learning papers, distinguish the data-driven modeling step, estimator design, and analysis. Explain which data are used at each step and which error property follows.
- **TIM** — If explicitly targeted, connect the method to the supplied measurement or instrumentation problem and report what the validation measures. Treat this as an editing preference, not an observation from a TIM sample or an official requirement.
- **Control Systems Letters** — If explicitly targeted, keep the main result and necessary mathematical setup close together. Treat the supplied short paper as a compression example, not as a Transactions template.

## Mathematical distinctions to preserve

- For MJLS, specify whether the transition law is fixed, unknown, or time-varying. Distinguish a guarantee for each fixed admissible matrix from a guarantee under arbitrary time variation.
- For filtering, keep bounded covariance, ultimate boundedness, mean-square convergence, and monotonic error improvement distinct.
- For data-driven uncertainty, distinguish confidence over training samples from probability over system trajectories. Keep finite-sample claims distinct from asymptotic ones.

## Basis

The supplied TAC article on distributionally robust learning in heterogeneous games, TCNS article on remote state estimation, and TCYB article on switching-topology consensus filtering inform the venue examples. The two supplied jump-system studies inform the treatment of probability uncertainty and stability claims. The Automatica brief paper is a comparison for connecting an assumption to a specific technical obstacle. These are observations from the supplied articles rather than publisher rules. No sample prose is reproduced.
