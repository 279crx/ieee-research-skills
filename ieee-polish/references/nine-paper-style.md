# Writing patterns from nine supplied DRO papers

Use these observations to revise existing text. Preserve the author’s technical voice and match the passage's role. Never borrow sentences, cite these examples automatically, or imply that their mathematics has been validated.

## Choose the closest passage

| Paper | Transferable editing choice |
|---|---|
| Cherukuri and Cortés, TAC 2020, cooperative DRO | Describe what each agent knows before explaining the distributed reformulation. Introduce a lemma by naming the obstacle it removes. After the lemma state which variable or operation becomes accessible. |
| Yang, TAC 2021, Wasserstein control | Open with the assumption behind the conventional solution, show why finite data matter, then identify who selects the law and when. Separate the policy guarantee from the sampling confidence. |
| Li et al., TAC 2022, stochastic MPC | Treat the cost and chance constraints in separate paragraphs. Explain why a second representation is useful and identify what is equivalent before comparing computational cost. |
| Wang, TSP 2022, nonlinear state estimation | Locate mismatch in the prior, likelihood or both. Track which distribution generates particles and which determines their weights. Name the quantity optimized when introducing a surrogate. |
| Li et al., TAC 2024, output feedback | Connect the unavailable state to the observer and the resulting error terms. Keep the conditioning event close to the probability statement. |
| Zhang et al., TVT 2024, vehicle platooning | Connect the physical disturbance to the affected signal and constraint. Identify where a probabilistic bound introduces conservatism. |
| Gao et al., TITS 2024, mixed traffic | Connect historical measurements to the features in the ambiguity set. Report the metric, comparator, test setting and magnitude together only if verified. |
| Li et al., TSMC Systems 2026, self-triggered MPC | Identify what the new sampling rule changes in the proof. Distinguish a cost comparison at update instants from behavior between updates. |
| Lan et al., TIFS 2026, robust games | Specify whose decision changes and which strategies remain fixed. Keep equilibrium existence, best response computation and convergence distinct. |

## Edit the reasoning at sentence level

- Use the technical object as subject when describing a property. Use “we” for a deliberate construction or proof step. Passive voice fits a defined operation when the actor adds nothing. Avoid mechanically alternating voices.
- Carry a concrete noun from the previous sentence into the next. Replace ambiguous “this”, “it”, “which” or “the above” when several antecedents compete. Prefer one inference per sentence, but retain linked qualifications.
- Delete empty framing such as “It is worth noting that” unless the sentence introduces a meaningful qualification. Avoid routine “first, second, finally” sequences, repeated “To address this issue” and inflated adjectives. Keep numbering when order is mathematically relevant.
- Use present tense for models, identities and theorem statements. Use past tense for completed tests when natural. Describe what a figure shows in the present. Follow a consistent manuscript convention.
- Use “derive” for an expression, “establish” for a proved property, “illustrate” for an example and “observe” for an empirical result. Preserve may, can, must, for every, there exists, almost surely and in probability.
- Introduce each display with its mathematical purpose. Attach “where” to the symbols it defines. In proofs connect expressions by naming the actual operation or hypothesis. Avoid “obviously” or “it can easily be shown” at nontrivial steps. Put essential hypotheses in the statement if supplied and restructuring is authorized. Use remarks for interpretation, comparison or limits.
- Keep conclusions within the scope of the results. Flag singular/plural inconsistencies between unknown switching probabilities and a transition matrix. Distinguish discrete Dirac masses from a Dirichlet law, fixed unknown from time-varying, conditional covariance from uncentered second moment, and measured signals from mode labels.

## Original sentence examples

Use only if supported by the manuscript.

- Motivation. “The measurements contain no mode labels. Consequently, the switching probabilities cannot be estimated by counting mode occurrences.”
- Transition. “The reformulation still requires access to all samples. We therefore introduce local copies of the decision variable and impose consensus constraints.”
- Proof. “Since the shifted sequence is feasible at the next sampling instant, its cost bounds the new optimal value from above.”
- Scope. “The bound holds with probability at least $1-\beta$ over the training data.” Keep the source symbol exactly as written.
- Numerical result. “The filter attained a lower mean-square error than the nominal filter in the three scenarios tested.” Do not add scenarios or a comparison absent from the source.
