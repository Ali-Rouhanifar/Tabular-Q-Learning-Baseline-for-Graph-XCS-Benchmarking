Learning Classifier Systems, and the eXtended Classifier System (XCS) in particular,
achieve generalization on discrete control tasks through an evolving population of condition–
action rules. Attributing their empirical performance to any single mechanism—rule representation, accuracy-based fitness, or the Genetic Algorithm—requires a controlled reference
point that shares the underlying temporal-difference value update while omitting the evolutionary machinery entirely. This work presents a rigorous tabular Q-learning baseline
constructed to serve precisely that role. The baseline operates on a deterministic 10 × 10
grid-world maze with 71 navigable states and a diameter of 18, using the same reward structure, discount factor, learning rate, and exploration rate as the XCS variants it is intended
to benchmark. The Tabular Q-Learning agent maintains an explicit Q ∈ R
|S|×|A| table,
updated via the standard Bellman optimality rule, and selects actions by ε-greedy exploration. Thirty independent runs of 10,000 episodes each are performed, with per-episode
logging of steps-to-goal, cumulative reward, success rate, and state coverage. The results
establish that tabular Q-learning converges reliably toward the theoretical floor of 18 steps
per episode, achieving a final steps-to-goal within a small residual margin attributable to the
fixed exploration rate. The narrow confidence bands across runs confirm the expected stability of a population-free method. Because every MDP parameter is held fixed, any deviation
in the XCS/Graph-XCS comparison is attributable to the rule representation and the GA
rather than to the value-update mechanism itself. The implementation is dependency-light
(NumPy, Matplotlib, SciPy) and fully deterministic under a fixed seed.
