# Course notation reference index

Consult this index before introducing notation and again when checking the
completed revision. Read the relevant source definitions, including their
scope, rather than copying a displayed formula alone. The shared conventions
govern defaults; the lecture references below provide examples and deliberate
local conventions. Compare neighboring lectures as well. When sources differ,
use the shared convention and the definition with the same mathematical role;
do not copy an older local variant merely because it occurs in the series.

## Shared conventions

- [Probability notation](probability-notation-conventions.tex): random
  quantities, laws, mass functions, kernels, conditioning, and expectations.
- [Learning notation](learning-notation-conventions.tex): pointwise loss,
  population and empirical risks, dependencies, normalization, and exceptions.
- [Scribe template](scribe_template.tex): macros, column vectors, and theorem
  environments. Use the shared macro and its established argument syntax.

## Definitions and examples to consult

The labels below are stable search targets in the linked LaTeX sources.

| Object or role | Course notation and source |
| --- | --- |
| Probability, law, and mass | `\P(E)` is an event probability; `\Law(Z)` is a law; `p(z)` is a mass or density. Consult the sections “The main objects have different types” and “Mass functions, probability vectors, and predictive kernels” in the probability conventions. |
| Expectation | Declare the random experiment, then use `\E[U]`. Use `\E_P[f]` when a named law itself is being compared. Consult “Expectation” in the probability conventions. |
| Loss and risk | `\ell` is pointwise loss, `L` its population average, and `L_n` its empirical average. Suppress a fixed law unless the argument compares or varies laws; then define, for example, `L_P` and `L_Q`. See “Dependencies and multiple tasks” in the learning conventions. |
| Fixed sample size | Use lowercase `n` for the number of independent observations, including response--reward pairs at a fixed prompt. State what is counted. See the learning conventions' first section, the scribe template, and [Lecture 19](../scribes/lecture19.tex), `eq:empirical-dpo`. |
| Entropy and KL divergence | `H(p)` and `\KL(p,q)`, rendering `D(p,q)`, with the data law first in forward KL. [Lecture 3](../scribes/lecture03.tex): `eq:entropy-kl`, its notation endnote, and `eq:log-regret`. The course default uses a comma, not `\Vert`. [Lecture 19](../scribes/lecture19.tex), `sec:gibbs`, uses the same convention for policies. |
| Successful-data bound | [Lecture 4](../scribes/lecture04.tex), `prop:positive-data` and `eq:positive-data-bound`: data law `P`, generated law `Q`, cost `c`. When restating the bound for rewards, identify the substitution `c=1-r` and the corresponding laws. |
| Token sequences and response policies | `y_{1:H}` is a sequence; `y_{<h}=y_{1:h-1}` is its prefix. A token kernel is `p_\theta`; a complete-response policy is `\pi_\theta`. See the probability conventions' kernel section and [Lecture 19](../scribes/lecture19.tex), `eq:sequence-score`. State changes of horizon symbols, prompt notation, or stopping convention. |
| Logits, signed features, and margins | [Lecture 10](../scribes/lecture10.tex), `sec:max-margin`: logit `s_w(x)=\langle w,x\rangle`, signed feature `z_i=y_ix_i`, and margin `m=ys_w(x)`. Preserve the role when extending to `z(x)=y(x)x`; do not introduce `\phi` for the same signed feature. |
| Score and Fisher information | [Lecture 3](../scribes/lecture03.tex), `eq:score-fisher`: vector score `s_\theta=\nabla\log p_\theta` and matrix `I(\theta)`. For a conditional policy, write `s_\theta(x,y)=\nabla\log\pi_\theta(y\mid x)`: the score is a function of the pair `(x,y)`, while the vertical bar remains inside the conditional policy. Distinguish the vector score from Lecture 10's scalar logit. |
| Rewards, objectives, and gaps | [Lecture 20](../scribes/lecture20.tex), `eq:reward-objective` and `sec:bandit-setup`: observed reward `R`, mean reward `r`, expected reward `J`, optimum `J^\star=\sup_\theta J(\theta)`, and gap `\delta(\theta)=J^\star-J(\theta)`. A benchmark of one equals `J^\star` only if the policy class can approach reward one. |
| Value prediction | [Lecture 11](../scribes/lecture11.tex), `sec:linear-td`, uses `v_w(s)` for a state-value predictor. [Lecture 20](../scribes/lecture20.tex), `sec:feedback`, uses `v_w(x)` to predict the policy's expected reward `J_x(\theta)` at a prompt. Keep the predictor's parameters `w` distinct from the policy's parameters `\theta`. |
| Iterates and flows | Define the sequence and index range; use `\theta_t` for an iterate and `\theta(t)` for a continuous-time trajectory, as in [Lecture 20](../scribes/lecture20.tex), `eq:sampled-update` and `prop:local-pg`. Lecture 20 explicitly retains lowercase iterates even when random; the probability conventions otherwise prefer uppercase random quantities. |
| Continuation and retention regret | [Lecture 21](../scribes/lecture21.tex), `def:local`, `def:continuation`, and `def:retention`: `H_n=(X_0,Z_1,\ldots,X_{n-1},Z_n)` records decisions and observations; `\cA(\cdot\mid h)` is the decision kernel. For fixed environment law `P`, `\P_{h,\cA}` and `\E_{h,\cA}` describe continuation from `h`. `R_P^\cA(h,T)` is local expected cumulative excess loss, `\Cont_{\cP}^\cA(T)` takes the worst inherited history, and `\Ret_P^\cA(n,K)` averages over the learner's own history using `\E_{\varnothing,\cA}`. Use `T` for the selected adaptation timescale, `n` for the number of preceding steps, and `K` for retention-window length, leaving `L_P` for population risk. |
| Environment classes for continued learning | [Lecture 21](../scribes/lecture21.tex), `sec:environments`: `\cP_{\rm const}=\{\delta_z:z\in[0,1]\}` supplies constant scalar targets under half-squared loss; `\cP_{\rm fi}` contains all laws of two-action loss vectors on `[0,1]^2`. The AR(1) model uses latent state `S_t`, measurement `Y_{t+1}`, known persistence `\gamma`, and unknown innovation and measurement-noise variances `q,r`. The later bandit extension in `sec:bandit-testing` uses sampled actions `A_t` and observations `Z_{t+1}=c_{A_t}` for `c\in\{c^-,c^+\}`. |

## Revision check

For each introduced or changed symbol, verify its type, mathematical role,
scope, argument order, index range, and normalization against the appropriate
source above. For an imported result, write down the correspondence between
its objects and the course objects. Apply the same choices to the statement,
proof, examples, endnotes, glossary, exercises, and solutions. Preserve an
explicit local convention when its different role requires it.

Record the consulted sources and justified departures in the lecture's
validation notes. Update this index when the course adopts a new convention
or an established role is missing; avoid turning incidental notation from
one example into a course-wide rule.
