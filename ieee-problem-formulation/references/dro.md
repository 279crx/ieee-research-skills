# DRO modeling choices from nine IEEE papers

Use these as precedents for structure. Do not cite them for claims beyond the described settings.

- Li et al., TAC 2022, Sec. II, and Li et al., TAC 2024, Sec. II. State and input chance constraints, feedback or observer, objective and terminal conditions, then optimization. Under output feedback include initial estimation error and both noise sources. Check if the criterion depends only on fixed moments before adding a worst-case objective.
- Li et al., TSMC Systems 2026, Sec. II, and Zhang et al., TVT 2024, Sec. II. Connect sampling decisions or physical limits to the actual constraints. Distinguish state-only limits from state and input limits. Label conservative approximations.
- Gao et al., TITS 2024, Secs. II–III. Derive the stochastic traffic model before the historical-data and generalized-moment construction. Specify what the feature transformation preserves.
- Cherukuri and Cortés, TAC 2020, Secs. II–III. Separate pooled empirical optimization from implementability with local samples, neighbor communication, and restrictions on sharing raw observations.
- Yang, TAC 2021, Sec. II. Distinguish empirical control from a dynamic game where nature observes the current control before choosing a law. A stationary adversarial policy can still induce different laws at different states.
- Wang, TSP 2022, Sec. II. Model ambiguity in conditional priors and likelihoods. Maximum entropy within a neighborhood need not maximize mean-square error.
- Lan et al., TIFS 2026, Secs. III–IV. Define each player's feasible actions, uncertain payoff, and worst-case expected utility given opponents, followed by unilateral equilibrium inequalities.

## Mathematical audit

- For cost use inf over decisions and sup over laws. Reverse these for robust utility maximization. For a robust event require inf_Q Q(event) >= 1-epsilon. Separate joint events from individual requirements. Distinguish sampling confidence from violation probability. Do not require robustness in both cost and constraints by default.
- For moment sets check support, feasible moments, covariance versus raw second moment, cross-correlation and temporal dependence. For Wasserstein sets define samples, empirical weights, order, ground metric, finite moments, radius units and calibration. Distinguish W_p from W_p^p and a hard ball from a penalty. Verify loss growth and finiteness. At radius zero recover the center if compatible with all restrictions.
- For a fixed unknown i.i.d. law Q, use Q^{⊗T} for T disturbances. For adaptive kernels define conditional laws and information explicitly. Do not interchange an outer supremum and stagewise optimization without proof. For persistent parameters check temporal coupling separately from row independence.
- For Markov chains define P_ij=Pr(next=j | current=i), initial law, mode observability and transition counts including unvisited rows. Use a meaningful metric on mode pairs. Enforce row sums and nonnegativity. Add column sums only with justification. Shared budgets, column constraints or a prescribed invariant distribution can couple rows. For reversible chains check detailed balance if assumed. Distinguish a Wasserstein ball on discrete rows from one on matrices or trajectories.
- For filtering identify conditional versus unnormalized second moments, admissible gains, and a scalar risk such as trace. A common matrix upper bound is a separate design criterion. Distinguish noise-free mean-square stability from bounded error under persistent noise.
- Test the nominal limit, one-step case, implementability, feasibility and finite value. Check whether larger nested ambiguity sets increase worst-case cost or tighten constraints. Do not claim equivalence, recursive feasibility, stability, equilibrium uniqueness or out-of-sample coverage from the formulation alone.
