# Todo: translation status

The models of the StatisticalRethinkingCmdStanPluto notebooks (`notebooks/SR2`) are translated to Turing.jl, starting from the DynamicHMC.jl translations in StatisticalRethinkingDHMCPluto. Every translated notebook ends with the Stan version of its models and a `compare_posteriors` table; a translation counts as done when the posterior means agree with Stan's within about 0.1 posterior sd. `julia --project=. test/check_notebook.jl <notebook>` prints those tables.

| Chapter | Status |
|:--|:--|
| 00 Preface | [x] m0.0 |
| 02 Small worlds and large world | [x] m2.1; quadratic approximation with `turing_quap` (sd 0.16 as in the book) |
| 03 Sampling the imaginary | [x] no Stan models; the chapter 2 posterior sampled with Turing (NUTS draws vs grid samples) |
| 04.1 Why normal distributions are normal | [x] no models; ported unchanged |
| 04.2 A language for describing models | [x] m1.1; rewritten as the introduction to writing a Turing `@model` |
| 04.3 Gaussian model of height | [x] m4.1, m4.1_1, m4.2; quadratic approximation with `turing_quap`; Stan's bounds on mu as truncated priors |
| 04.4 Linear prediction | [x] m4.3a/b/c (priors), m4.3, m4.3log_b; quadratic approximation with `turing_quap` (init at the data) |
| 04.5 Curves from lines | [x] m4.5 (linear, quadratic, cubic), m4.7, m4.7alt; quadratic approximation with `turing_quap` |
| 05.1 Spurious associations | [x] m5.0, m5.1.1, m5.1 - m5.5, m5.5a, m5.5b with `Regression`; m5.3_A as a `@model` |
| 05.2 Masked relationships | [x] m5.5_draft, m5.5.1, m5.5.2, m5.5 - m5.7 with `Regression`; m5.7_A as a `@model` |
| 05.3 Categorical variables | [x] m5.8, m5.9, m5.10: index variables with `filldist` |
| 06.1 Multicollinearity | [x] m6.0 - m6.5 with `Regression` (m6.1 at maximum tree depth, as in Stan) |
| 06.2 Post-treatment bias | [x] m6.6, m6.7, m6.8; `LogNormal` priors give the positive constraint |
| 06.3 Collider bias | [x] m6.9 (index variable with `filldist`); m6.10 - m6.12 with `Regression` |
| 06.4 Confronting confounding | [x] m6.13 - m6.15, m6.17, m6.18 with `Regression` |
| 07.1 The problem with parameters | [x] m7.1; m7.1 - m7.6 (Figure 7.3) as `Polynomial` with `turing_quap` |
| 07.1b The problem with parameters | [x] m7.1 - m7.7 as `Polynomial`; m7.4, m7.5 diverge (as with DHMC and Stan) |
| 07.2 Entropy and accuracy | [x] m7.1 - m7.6 lppd/PSIS with `pointwise_loglik` of `turing_quap` draws; m7.9; m7.16 train/test simulation (about 30 s) |
| 07.4 Predictive accuracy and model comparison | [x] m7.19 (`Regression`), m6.6 - m6.8, m5.1 - m5.3, m5.3t; WAIC/PSIS with `pointwise_loglik` of `turing_quap` draws; all also with NUTS against Stan |
| 08 Conditional manatees | [x] m8.1 - m8.5 with `turing_quap` (WAIC, PSIS) and NUTS against Stan |
| 09.1 - 09.3 | [x] no models: Metropolis and HMC by hand, ported unchanged |
| 09.4 Easy HMC | [x] m9.1; chain table, pairplot, trace and trank plots |
| 09.5 Care of Markov chains | [x] m9.2 - m9.5, Cauchy, m5.8 / m5.8s2; the wild and non-identified chains also misbehave with Turing |
| 10 Big entropy and the generalized linear model | [x] two simulated GLMs (`BinomialLogit`, `LogPoisson`), compared with Stan |
| 11 God spiked the integers | [x] m11.4 - m11.11, m11.13, m11.14, the Poisson model with NUTS; m11.1 - m11.3, m11.12 and the binomial model with `turing_quap`; PSIS with `pointwise_loglik` |
| 12 Monsters and mixtures | [x] beta-binomial, gamma-Poisson, zero-inflated Poisson (`@addlogprob!`), ordered logit (`ordered` + `OrderedLogistic`), the education simplex (`Dirichlet`) |
| 13 Models with memory | [x] tadpoles, ponds, multilevel chimpanzees, the funnel and the non-centered models, with divergence counts (`sampler_summary`) |
| 14 Adventures in covariance | [x] m14.1 - m14.11 (with m14.4x, m14.6x, m14.8nc); `LKJCholesky` and `filldist` of a Cholesky MvNormal for varying effects, instruments, social relations (m14.7, 656 parameters, with `AutoReverseDiff(; compile = true)`), Gaussian processes |
| 15 Missing data and other opportunities | [x] measurement error, imputation with explicit `B_impute`, m15.7 with `LKJCholesky`, discrete cats averaged out with `@addlogprob!` |
| 16 Generalized linear madness | [x] cylinder people, child strategies (`Dirichlet` mixture), nut cracking, lynx and hares (hand-written RK4 solver, ForwardDiff duals) |

`CausalInference` and `Explorations` notebooks of StatisticalRethinkingCmdStanPluto have no Stan models to translate and are not copied.

## Differences from the DynamicHMC notebooks

* Turing has no separate transformation: the support of each prior is the parameter's constraint. Where Stan bounds a parameter whose prior is unbounded (e.g. `real<lower=0, upper=250> mu; mu ~ normal(178, 20)`), the prior is `truncated`, which only adds a constant.
* `pointwise_loglik(model, chn)` re-evaluates the model, so likelihoods are written as loops with one `~` per observation; there are no `loglik_terms` functions.
* `turing_quap` finds the mode with Turing's `maximum_a_posteriori` from `init`; m4.3 needs an `init` at the data (sigma = 50 is a bound the optimizer can stop at; `turing_quap` then warns).
* Turing's NUTS has more divergences than Stan on the centered multilevel chimpanzee models m13.4 and m13.6, and some on m5.8s2; the posteriors still agree.
