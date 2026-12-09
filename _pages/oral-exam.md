---
layout: page
title: Oral examination
nav_order: 7
permalink: /oral-exam/
---

# Final oral examination question pool

The preparation and examination rules are stated in the
[course syllabus]({% link _pages/syllabus.md %}). Prepare an initial board presentation of about
12--15 minutes. Each question asks for one central mathematical task, not for
a survey of the whole topic. Define the objects needed for the task, carry out
the requested argument, and state the conclusion. The instructor will use
related course material for follow-up questions during the remaining
examination time.

When a question asks you to **derive** or **show** a result, carry out the
argument. When a question asks you to **state and explain** a result, give its
assumptions and conclusion and explain the main proof mechanism; a line-by-line
proof is not required. Algebraically equivalent formulas are acceptable.

## Question 1: From next-token prediction to task performance

Let \(T\ge2\), let \(P=\delta_{0^T}\) be the point mass on the all-zero binary
sequence, and let \(\kappa>0\). Define two model laws by

\[
\begin{aligned}
Q_-(0^T)&=e^{-\kappa},
&Q_-(10^{T-1})&=1-e^{-\kappa},\\
Q_+(0^T)&=e^{-\kappa},
&Q_+(0^{T-1}1)&=1-e^{-\kappa}.
\end{aligned}
\]

Show that

\[
D(P\mathbin\Vert Q_-)=D(P\mathbin\Vert Q_+)=\kappa.
\]

For the terminal cost \(c(x_{1:T})=\mathbf 1\{x_T=1\}\), calculate the
expected cost under all three laws. Use the calculation to explain why an
average per-token log-loss gap \(\eta\), and hence a sequence relative entropy
\(\kappa=T\eta\), can permit a terminal error of \(1-e^{-T\eta}\). State
precisely what the example does and does not imply about the relation among a
conditional model, a decoding rule, and a sequence-level task objective.

## Question 2: What makes a dataset informative?

In the arbitrary-label boxes problem, an unknown rule
\(f:\mathcal X\to\{0,1\}\) assigns a deterministic label to each input. A
learner observes \(n\) independent input--label pairs and is evaluated on an
independent test input from the same input law. Define

\[
R(\mathcal A,f)
=\mathbb P\bigl(\mathcal A(D)(X)\ne f(X)\bigr),
\]

where the probability includes the sample, test input, and any learner
randomness. Let

\[
U=\{X\notin\{X_1,\ldots,X_n\}\}.
\]

Allow randomized learning algorithms and prove the two directions of

\[
\min_{\mathcal A}\max_f R(\mathcal A,f)
=\tfrac12\mathbb P(U).
\]

Identify exactly where the information needed to predict an unseen label is
absent.

## Question 3: State, memory, and repeated computation

For bits \(b_1,\ldots,b_d\), define running parity by \(z_1=b_1\) and
\(z_i=z_{i-1}\oplus b_i\). Show that

\[
g(a,b)=[a+b]_+-2[a+b-1]_++[a+b-2]_+
\]

equals \(a\oplus b\) on \(\{0,1\}^2\), and prove that repeated application of
\(g\) computes parity. For fixed predictors \(g_i\), define the teacher-forced
local errors by

\[
\varepsilon_i
=\mathbb P\bigl(g_i(X,Z_{<i})\ne Z_i\bigr).
\]

Explain why these local errors give the rollout guarantee

\[
\mathbb P(\widehat Z_{1:d}\ne Z_{1:d})
\le\sum_{i=1}^d\varepsilon_i,
\]

but do not provide independent control of the errors made after an incorrect
rollout prefix.

## Question 4: Interpolation and implicit solution selection

Consider the squared loss

\[
L(w)=\tfrac12\lVert\mathbf Xw-y\rVert_2^2,
\]

where \(\mathbf X\in\mathbb R^{n\times d}\) has row rank \(n<d\). Define

\[
w^\star=\mathbf X^\top
(\mathbf X\mathbf X^\top)^{-1}y.
\]

Show that every interpolating minimizer has the form \(w^\star+v\), where
\(v\in\operatorname{null}(\mathbf X)\), and that \(w^\star\) is the unique
minimum-Euclidean-norm interpolator. For gradient descent with a convergent
fixed step size
\(0<\eta<2/\lVert\mathbf X\rVert_{\mathrm{op}}^2\), show that initialization
\(w_0\) leads to

\[
w_t\longrightarrow w^\star
+\operatorname{proj}_{\operatorname{null}(\mathbf X)}(w_0).
\]

State the conclusion about which interpolating solution gradient descent
selects.

## Question 5: From local gradients to global convergence

Let \(L:\mathbb R^d\to\mathbb R\) be differentiable and
\(\beta\)-smooth. Suppose that \(L\) also satisfies the
\(\mu\)-Polyak--Lojasiewicz inequality

\[
\tfrac12\lVert\nabla L(\theta)\rVert_2^2
\ge \mu\bigl(L(\theta)-L^\star\bigr).
\]

For gradient descent
\(\theta_{t+1}=\theta_t-\eta\nabla L(\theta_t)\), with
\(0<\eta\le1/\beta\), use the smoothness inequality

\[
L(\theta_{t+1})
\le L(\theta_t)-\frac\eta2
\lVert\nabla L(\theta_t)\rVert_2^2
\]

to derive

\[
L(\theta_t)-L^\star
\le(1-\eta\mu)^t
\bigl(L(\theta_0)-L^\star\bigr).
\]

Explain exactly where the Polyak--Lojasiewicz inequality enters and why
smoothness alone gives a stationarity conclusion rather than a global
optimality conclusion.

## Question 6: Sharing and transfer across tasks

Let \(\mathcal H\) be a finite representation class and \(\mathcal G\) a
finite head class. There are \(T\) source tasks with \(n\) independent
examples per task, and performance is measured with zero--one loss. Assume
that one representation and one head per task have zero population loss, and
that the learner returns a tuple with zero empirical loss. Derive the joint
finite-class bound

\[
\overline L(\widehat h,\widehat{\boldsymbol g})
\le
\frac{\log|\mathcal H|+T\log|\mathcal G|+\log(1/\delta)}{nT}
\]

with probability at least \(1-\delta\). Your argument should identify the
augmented hypothesis class, bound the probability that a fixed predictor with
positive average risk is consistent with all \(nT\) observations, and apply a
union bound. Rewrite the main terms as

\[
\frac{\log|\mathcal H|}{nT}
+\frac{\log|\mathcal G|}{n},
\]

and explain why the representation cost is shared across tasks while the head
cost is paid once per task.

## Question 7: Preferences and identified objectives

Under a correctly specified Bradley--Terry model, show why a connected
comparison graph identifies the scores \(r(y)\) up to one additive constant.
For a strictly positive reference policy \(\pi_{\mathrm{ref}}\) and
\(\beta>0\), define

\[
F_r(\pi)
=\mathbb E_{Y\sim\pi}[r(Y)]
-\beta D(\pi\mathbin\Vert\pi_{\mathrm{ref}}).
\]

Derive

\[
\pi_r^\star(y)=
\frac{\pi_{\mathrm{ref}}(y)e^{r(y)/\beta}}
     {\sum_z\pi_{\mathrm{ref}}(z)e^{r(z)/\beta}}
\]

and prove the gap identity

\[
F_r(\pi_r^\star)-F_r(\pi)
=\beta D(\pi\mathbin\Vert\pi_r^\star).
\]

Explain why the additive ambiguity in \(r\) does not change the optimizer.

## Question 8: Policy gradients and baselines

For a fixed context \(x\), let \(Y\sim\pi_\theta(\cdot\mid x)\) and let
\(J_x(\theta)=\mathbb E[R]\), where the conditional reward distribution may
depend on \(Y\) but has no additional direct dependence on \(\theta\). Derive

\[
\nabla J_x(\theta)
=\mathbb E\!\left[R\nabla\log\pi_\theta(Y\mid x)\right]
\]

and

\[
\mathbb E\!\left[\nabla\log\pi_\theta(Y\mid x)\right]=0.
\]

Use the second identity to state precisely when subtracting a baseline from
\(R\) preserves unbiasedness. Explain why the reward or evaluator need not be
differentiable for this likelihood-ratio calculation.

## Question 9: Exact learning and target-specific symmetry

Let a group \(G\) act on inputs, labels, and target rules. For a fixed target
\(h^\star\), let \(\phi_n(\mathcal A,\rho,h^\star)\) denote the probability
that the rule returned by \(\mathcal A\) after \(n\) independent labeled
examples differs from \(h^\star\). Define

\[
\alpha_g(h^\star)
=\mathbb P\bigl(h^\star(X)\ne(gh^\star)(X)\bigr),
\qquad
\Delta_{\rho,G}(h^\star)
=\inf_{g:\,gh^\star\ne h^\star}\alpha_g(h^\star).
\]

Assume that the input law \(\rho\) is \(G\)-invariant and that the learner
\(\mathcal A\) is \(G\)-equivariant. Prove the target-specific lower bound

\[
\phi_n(\mathcal A,\rho,h^\star)
\ge\tfrac12
\bigl(1-\Delta_{\rho,G}(h^\star)\bigr)^n.
\]

The proof should identify the event on which the sample fails to distinguish
\(h^\star\) from \(gh^\star\), use equivariance to compare the two failure
probabilities, and then take the infimum over nontrivial orbit elements.

## Question 10: Denoising and score estimation

Let

\[
X_t=X_0+\sqrt t\,Z,
\qquad Z\sim\mathcal N(0,I_d),
\]

where \(Z\) is independent of \(X_0\), and let \(p_t\) denote the density of
\(X_t\). Derive Tweedie's noise identity

\[
\mathbb E[Z\mid X_t=x]
=-\sqrt t\,\nabla\log p_t(x).
\]

Then use the conditional-mean property of squared loss to show why minimizing

\[
\mathbb E\bigl[\lVert Z-\varepsilon(X_t,t)\rVert_2^2\bigr]
\]

estimates the score \(\nabla\log p_t\) up to the known factor
\(-1/\sqrt t\). State the regularity needed to differentiate the Gaussian
convolution under the integral.
