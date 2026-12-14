---
title: Linear MDPs and policy gradients
subtitle: Lecture 11
sidebar: notes
body-classes: course-notes
toc: true
number-sections: true
---

Suppose the news app in [Lecture 10](linear-bandits.md#next-menu) first opens one of two desks. Both desks offer a familiar recap. Only the Events desk offers an untried live session. How can the app explore that session if it keeps choosing the other desk?

The first decision has to account for uncertainty **at the next state**. We will see how least-squares value iteration with upper confidence bounds (LSVI-UCB) carries that uncertainty backward, and why this leads to a regret guarantee. We then learn how to adjust the probabilities of actions directly using a gradient estimated from complete trajectories.

## The finite-horizon decision problem {#episodic-mdp}

There are $H$ decisions per episode, no discount, and zero terminal payoff. Use a finite state space $\mathcal X$ and finite, nonempty action menus. At stage $t$, action $a$ at state $x$ gives deterministic reward $r_t(x,a)\in[0,1]$ and a successor distributed according to $\mathcal P_t(\cdot\mid x,a)$. The environment is fixed across episodes and can vary with stage. The learner knows the feasible actions and features, and observes rewards and successors along its trajectory.

For any next-stage function $V:\mathcal X\to\mathbb R$, define the transition average and the Bellman backup by

$$
\begin{aligned}
(\mathcal P_t V)(x,a)&=\sum_{x'}\mathcal P_t(x'\mid x,a)V(x'),\\
(B_tV)(x,a)&=r_t(x,a)+(\mathcal P_t V)(x,a).
\end{aligned}
$$

The operator $\mathcal P_t$ is linear in $V$. The map $B_t$ also adds the fixed reward. The [finite-horizon Bellman equations](finite-horizon-dp-and-online-planning.md) for a Markov policy $\pi=(\pi_1,\ldots,\pi_H)$ and for optimal behavior are

$$
\begin{aligned}
Q_t^\pi&=B_tV_{t+1}^\pi,&
V_t^\pi(x)&=\sum_a\pi_t(a\mid x)Q_t^\pi(x,a),\\
Q_t^\star&=B_tV_{t+1}^\star,&
V_t^\star(x)&=\max_a Q_t^\star(x,a).
\end{aligned}
$$

Both terminal functions are zero. The first column fixes the initial action and averages over the next state. The second averages over the policy's action or maximizes over the menu. There are $H-t+1$ rewards left at stage $t$, so all these true values lie in $[0,H-t+1]\subseteq[0,H]$.

## The linear MDP assumption {#linear-mdp}

A table with the same $|\mathcal A|$ actions at every state needs $|\mathcal X||\mathcal A|$ action values at each stage. We seek a guarantee governed by a feature dimension $d$ that can be much smaller. This calls for an assumption about the environment in addition to our choice of representation.

::: {#def-stage-linear-mdp}
## A linear MDP with known features

For a known map $\phi(x,a)\in\mathbb R^d$, suppose there are unknown stage-specific vectors $\theta_t\in\mathbb R^d$ and $\mu_t(x')\in\mathbb R^d$ for each possible successor such that

$$
\begin{aligned}
r_t(x,a)&=\phi(x,a)^\top\theta_t,\\
\mathcal P_t(x'\mid x,a)&=\phi(x,a)^\top\mu_t(x').
\end{aligned}
$$

The same features describe both quantities. The resulting probabilities must be nonnegative and sum to one over $x'$ for each feasible $(x,a)$.
:::

Individual coordinates of $\mu_t(x')$ may be signed. Validity is required of the feature-weighted transition row. To recover a tabular model, give each pair $(x,a)$ its own coordinate $e_{(x,a)}$. Store the corresponding reward in that coordinate of $\theta_t$, and the probability of successor $x'$ in that coordinate of $\mu_t(x')$. With fewer coordinates, the assumption restricts how the reward and transition rows can vary together.

### Every Bellman backup has a common coefficient vector {#linear-backup}

Fix **any** bounded continuation $V$. Substitution gives

$$
\begin{aligned}
(B_tV)(x,a)
&=\phi(x,a)^\top\theta_t+
   \sum_{x'}\phi(x,a)^\top\mu_t(x')V(x')\\
&=\phi(x,a)^\top\left(\theta_t+\sum_{x'}\mu_t(x')V(x')\right)\\
&=\phi(x,a)^\top w_t(V).
\end{aligned}
$$ {#eq-linear-backup}

The current feature is independent of the summation index $x'$, so it factors out. The remaining vector

$$
w_t(V):=\theta_t+\sum_{x'}\mu_t(x')V(x')
$$

depends on the entire continuation and the stage. **One vector works for all current pairs.** This is linearity in the current features. The continuation itself may be nonlinear, clipped, or a maximum over actions.

Choosing $V=V_{t+1}^\pi$ gives $Q_t^\pi$. Choosing $V=V_{t+1}^\star$ gives $Q_t^\star$. The same argument also works with an intermediate continuation produced by a learning algorithm. Knowing only that $Q_t^\star$ is linear would leave this last case unjustified. This is the [Bellman completeness issue from Lecture 6](function-approximation-and-lsvi.md#bellman-completeness).

### What can the learner observe? {#episode-regret}

Run $K$ episodes for $T=KH$ decisions. Before episode $k$, use earlier episodes to choose a deterministic Markov policy $\pi^k$. The superscript indexes episodes, and $t$ indexes stages within an episode. From the supplied start $x_1^k$, execute

$$
a_t^k=\pi_t^k(x_t^k),\qquad R_t^k=r_t(x_t^k,a_t^k),\qquad
x_{t+1}^k\sim\mathcal P_t(\cdot\mid x_t^k,a_t^k).
$$

Here $x_t^k,a_t^k$ denote the observed state and action. The transition law above is conditional on the full history through selection of the current action. For example, in the [two-desk problem](#bonus-propagation), learning the reward of the new action at desk $R$ requires reaching $R$ first and then taking that action. A simulator that returns a sample at any requested pair would give more information.

Compare the learner and an optimal policy from the **same start** in each episode. Write

$$
\Delta_k=V_1^\star(x_1^k)-V_1^{\pi^k}(x_1^k),\qquad
\operatorname{Regret}(K)=\sum_{k=1}^K \Delta_k.
$$

These are gaps in expected returns. They can depend on the observed data through the policy and the starting state. Sublinear cumulative regret means that the average loss per episode tends to zero.

## LSVI-UCB plans backward and acts forward {#lsvi-ucb}

Three different uses of a value function appear in the analysis.

| Object | Meaning at stage $t$ |
|:--|:--|
| $V_t^\star(x)$ | Optimal expected return in the true environment |
| $V_t^{\pi^k}(x)$ | Expected return of the policy that will be executed |
| $V_t^k(x)$ | Optimistic estimate computed before episode $k$ |

Only the third function is available to the algorithm during planning.

### Recompute sampled labels {#sampled-labels}

Set $V_{H+1}^k=0$. Work backward through $t=H,\ldots,1$. At stage $t$ the current continuation $V_{t+1}^k$ is already available. Each earlier episode $\tau<k$ contributed a stored row $(x_t^\tau,a_t^\tau,R_t^\tau,x_{t+1}^\tau)$. Form

$$
\phi_t^\tau=\phi(x_t^\tau,a_t^\tau),\qquad
y_t^{\tau,k}=R_t^\tau+V_{t+1}^k(x_{t+1}^\tau).
$$ {#eq-lsvi-label}

The superscripts on the label distinguish **when the row was collected** from **when it is being fitted**. A row's successor stays fixed. Its label can change every time we compute a new continuation.

For a fixed $V$ and a fresh transition at $(x,a)$, the sampling law gives

$$
\begin{aligned}
\mathbb E[R_t+V(X_{t+1})\mid X_t=x,A_t=a]
 &=r_t(x,a)+(\mathcal P_t V)(x,a)\\
 &=\phi(x,a)^\top w_t(V).
\end{aligned}
$$

This explains what the regression is trying to estimate. For the old rows in @eq-lsvi-label, $V_{t+1}^k$ can depend on those very rows. We will account for this dependence in the [confidence argument](#lsvi-confidence).

### Fit a separate ridge regression at each stage

With unit regularization, solve

$$
w_t^k=\arg\min_w\left\{
  \sum_{\tau<k}\big((\phi_t^\tau)^\top w-y_t^{\tau,k}\big)^2
  +\|w\|_2^2\right\}.
$$

The labels are held fixed in this minimization. Applying the [ridge normal equation](linear-bandits.md#ridge-regression) to the rows at stage $t$ gives

$$
\begin{aligned}
\Lambda_t^k&=I+\sum_{\tau<k}\phi_t^\tau(\phi_t^\tau)^\top,\\
w_t^k&=(\Lambda_t^k)^{-1}\sum_{\tau<k}\phi_t^\tau y_t^{\tau,k}.
\end{aligned}
$$ {#eq-lsvi-fit}

Every $\Lambda_t^k$ is positive definite because it adds positive semidefinite outer products to $I$. The fitted vector $w_t^k$ estimates the unknown coefficient $w_t(V_{t+1}^k)$ of the current backup. No transition table has to be estimated.

### Add uncertainty before backing up

For $\phi=\phi(x,a)$ define the half-width, the clipped score and the value passed to the preceding stage by

$$
\begin{aligned}
\mathrm{CB}_t^k(x,a)&=\beta\sqrt{\phi^\top(\Lambda_t^k)^{-1}\phi},\\
Q_t^k(x,a)&=\operatorname{clip}_{[0,H]}
       \big(\phi^\top w_t^k+\mathrm{CB}_t^k(x,a)\big),\\
V_t^k(x)&=\max_a Q_t^k(x,a).
\end{aligned}
$$ {#eq-lsvi-ucb}

Here $\operatorname{clip}_{[0,H]}(u)=\min\{H,\max\{0,u\}\}$. The range contains every true value. It also keeps estimated values bounded even on data where the fit is inaccurate.

For one-hot pair features, let $N_t^{k-1}(x,a)$ count previous visits to a specific pair at stage $t$. The diagonal entry of $\Lambda_t^k$ is $1+N_t^{k-1}(x,a)$, and the bonus is $\beta/\sqrt{1+N_t^{k-1}(x,a)}$. Shared features allow visits to different pairs to contribute to the same direction at that stage.

**Forward pass.** Once all stages have been fitted, take $\pi_t^k(x)\in\arg\max_a Q_t^k(x,a)$ with fixed tie breaking. Execute this policy for the whole episode, storing each new transition. The policy and estimates remain fixed during execution. Only the observed rewards enter the stored rows. The bonus changes future decisions through both the maximization and the labels computed in the backward pass.

## Worked example with two desks {#bonus-propagation}

Plan episode $k=3$ with $H=2$, $V_3^3=0$, $d=2$ and unit regularization. Use $\beta=1$ for this calculation. The regret theorem below requires its own confidence scale.

At the start $x$, **left** opens desk $L$ and earns $1/5$. **Right** opens desk $R$ and earns $0$. Both desks offer a common action worth zero. Only $R$ also offers a new action whose reward is unknown. The following diagram labels edges by action and reward.

~~~{=html}
<figure>
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 630 268" width="700" style="display:block;margin:0 auto;height:auto" role="img" aria-label="Left earns one fifth and reaches L. Right earns zero and reaches R. A common action at either desk earns zero. Only R also offers a new action with unknown reward. All second actions end the visit.">
<g fill="none" stroke-width="2.2" stroke-linejoin="round">
<path stroke="#6c625d" d="M 54 114 L 228 52 M 216 51 L 228 52 L 220 60 M 276 45 L 532 45 M 522 40 L 532 45 L 522 50 M 276 200 L 532 147 M 521 144 L 532 147 L 523 154"/>
<path stroke="#662878" d="M 54 132 L 228 197 M 220 188 L 228 197 L 216 198 M 276 210 L 532 237 M 523 231 L 532 237 L 521 241"/>
<circle cx="31" cy="123" r="23" fill="#f9f6f1" stroke="#6c625d"/>
<circle cx="252" cy="45" r="23" fill="#f9f6f1" stroke="#6c625d"/>
<circle cx="252" cy="205" r="23" fill="#f3eafa" stroke="#662878"/>
</g>
<g font-family="system-ui,sans-serif" font-size="18" fill="#443d3b" text-anchor="middle">
<text x="31" y="129">x</text><text x="252" y="51">L</text><text x="252" y="211">R</text>
<text x="128" y="55">Left, 1/5</text>
<text x="128" y="201" fill="#662878">Right, 0</text>
<text x="400" y="32">Common, 0</text><text x="391" y="147">Common, 0</text>
<text x="400" y="252" fill="#662878" font-weight="600">New, ?</text>
<text x="573" y="51">End</text><text x="573" y="153">End</text><text x="573" y="243">End</text>
</g>
</svg>
<figcaption>The purple path reaches the only untried action. Both desks have already been visited.</figcaption>
</figure>
~~~

At stage 1, left uses $e_1=(1,0)^\top$ and right uses $e_2=(0,1)^\top$. At stage 2, common uses $e_1$ at both desks and new uses $e_2$. The two stages have separate coefficients. Their shared coordinate names do not pool the data across time.

| Episode | Stage 1 record | Stage 2 record |
|:--|:--|:--|
| $1$ | $(x,\mathrm{left},1/5,L)$ | $(L,\mathrm{common},0,\mathrm{end})$ |
| $2$ | $(x,\mathrm{right},0,R)$ | $(R,\mathrm{common},0,\mathrm{end})$ |

These two records are given as the input to the calculation. We need no assumptions on how their actions were selected.

### Stage 2 sets the continuation

Both labels equal $0+V_3^3(\mathrm{end})=0$ and both features are $e_1$. Thus

$$
\Lambda_2^3=I+2e_1e_1^\top=\operatorname{diag}(3,1),\qquad
w_2^3=(0,0)^\top.
$$

The inverse has diagonal entries $1/3,1$. The fitted means are both zero, so the optimistic scores are just the square roots of those entries. Clipping leaves both unchanged. At $L$ the only action is common. At $R$ the new action wins the maximization,

$$
V_2^3(L)=1/\sqrt3,\qquad
V_2^3(R)=\max\{1/\sqrt3,1\}=1.
$$

### Stage 1 uses the updated labels

The two stored successors are $L$ and $R$. By @eq-lsvi-label their new labels are $y_{\rm left}=1/5+1/\sqrt3$ and $y_{\rm right}=0+1$. There is one observation in each stage-1 direction, so

$$
\begin{aligned}
\Lambda_1^3&=I+e_1e_1^\top+e_2e_2^\top=2I,\\
w_1^3&=\tfrac12(e_1y_{\rm left}+e_2y_{\rm right})\\
&=\left(\frac{1/5+1/\sqrt3}{2},\frac12\right)^\top.
\end{aligned}
$$

The stage-1 bonuses are both $1/\sqrt2$. Each score is $y/2+1/\sqrt2$ and lies in $[0,2]$, so clipping has no effect. For comparison, consider a rule that adds bonuses only when selecting actions, passing back just the maximum **fitted** stage-2 mean. Its two continuations are zero.

| Quantity | Bonus only when acting | Bonus in the backup |
|:--|--:|--:|
| Values passed back at $(L,R)$ | $(0,0)$ | $(1/\sqrt3,1)$ |
| Stage-1 labels | $(1/5,0)$ | $(1/5+1/\sqrt3,1)$ |
| Left score | $0.100+0.707=0.807$ | $0.389+0.707=1.096$ |
| Right score | $0+0.707=0.707$ | $0.500+0.707=1.207$ |
| First action | **Left** | **Right** |

The scores are rounded. The immediate bonuses agree in both comparisons. Both continuation values rise. Passing them back increases the right score by $1/2$ and the left score by $1/(2\sqrt3)$. The net change $(1-1/\sqrt3)/2\approx0.211$ exceeds the original left lead of $0.1$. This difference comes from the extra option at $R$. The two records supply no observation of the new reward. Choosing right is an exploration decision and does not establish that right has the larger true return.

## What the regret theorem assumes {#lsvi-guarantee}

Recall the [LinUCB proof](linear-bandits.md#linucb-regret). Write $n$ for a bandit round to keep $t$ free for an MDP stage. With $\lambda=1$ the self-normalized theorem and the ridge contribution give the following radius in terms of the observed design,

$$
\beta_n=S+\sigma\sqrt{\log\det\Lambda_n+2\log(1/\delta)},
\qquad \Lambda_n=I+\sum_{i<n}\phi_i\phi_i^\top .
$$

The determinant increases by a factor $1+\|\phi_n\|_{\Lambda_n^{-1}}^2\ge1$ on each update, so this radius is nondecreasing. [Lecture 10](linear-bandits.md#confidence) used the upper bound $d\log(1+(n-1)/d)$ on $\log\det\Lambda_n$ to get a radius computable from $n$ alone. Either radius gives the same three steps. Confidence gives an upper bound on every mean. Maximizing those upper bounds controls the gap by twice the selected bonus. Elliptical potential controls the sum of selected bonuses. Each step has an MDP counterpart.

| Step | Linear bandit | Linear MDP |
|:--|:--|:--|
| What the regression estimates | One fixed reward mean function | A backup of a learned continuation |
| What optimism must cover | Today's best mean | The optimal remaining return |
| What must be summed | Visited bonuses | Visited bonuses and transition fluctuations |

For the guarantee, keep the finite-horizon linear model, deterministic rewards in $[0,1]$, unit regularization and the algorithm in @eq-lsvi-ucb. Assume for every stage and feasible pair that

$$
\|\phi(x,a)\|_2\le1,\qquad \|\theta_t\|_2\le\sqrt d.
$$

Also assume the following bound for **every** bounded continuation $V$,

$$
\left\|\sum_{x'}\mu_t(x')V(x')\right\|_2
  \le\sqrt d\,\|V\|_\infty,\qquad
\|V\|_\infty=\max_{x'}|V(x')|.
$$ {#eq-transition-normalization}

This assumption controls the size of the coefficients in the backup. The vectors $\mu_t(x')$ can have signed entries, so controlling their sum only for the constant function $V=1$ would not by itself establish @eq-transition-normalization.

::: {#thm-lsvi-ucb}
## LSVI-UCB regret

Let $T=KH$, $0<\delta<1$ and $\iota=\log(2dT/\delta)$. Choose

$$
\beta=c\,dH\sqrt{\iota}
$$

for a sufficiently large universal constant $c$. Under the preceding assumptions, with probability at least $1-\delta$,

$$
\begin{aligned}
\operatorname{Regret}(K)
&\le C\sqrt{d^3H^3T}\,\iota\\
&=C d^{3/2}H^2\sqrt K\,\iota,
\end{aligned}
$$

where $C$ is independent of $d,H,K,\delta$.
:::

The bound uses $K$ episodes and $T$ individual decisions. Substituting $T=KH$ accounts for the change from $H^{3/2}$ in the first expression to $H^2$ in the second. The proof below identifies the concentration results used as inputs and derives the remaining inequalities.

## Confidence for a learned Bellman backup {#lsvi-confidence}

### Identify the noise in a historical label

Fix $k,t$ and first consider an arbitrary function $V$ taking values in $[0,H]$. For a historical stage-$t$ row, add and subtract the expected continuation at the same pair. Define

$$
\varepsilon_t^\tau(V)
=V(x_{t+1}^\tau)-(\mathcal P_tV)(x_t^\tau,a_t^\tau).
$$

Because the observed reward equals the deterministic $r_t$, @eq-linear-backup yields the exact identity

$$
\begin{aligned}
R_t^\tau+V(x_{t+1}^\tau)
 &=(B_tV)(x_t^\tau,a_t^\tau)+\varepsilon_t^\tau(V)\\
 &=(\phi_t^\tau)^\top w_t(V)+\varepsilon_t^\tau(V).
\end{aligned}
$$ {#eq-lsvi-signal-noise}

This equality is algebraic. It continues to hold when we substitute $V=V_{t+1}^k$. A conditional mean claim requires more care.

If $V$ is fixed in advance, condition on the history through the choice of $a_t^\tau$, just before the successor was drawn. The feature is known and the average of $V(x_{t+1}^\tau)$ under this conditional law is precisely $(\mathcal P_tV)(x_t^\tau,a_t^\tau)$. Thus the error is conditionally centered. It belongs to $[-H,H]$ and is conditionally $H$-sub-Gaussian.

To see the last implication, let $Z$ be centered conditional on $\mathcal F$ with $|Z|\le H$. For any real $s$, convexity of $z\mapsto e^{sz}$ bounds it by the chord between $-H$ and $H$. Taking the conditional expectation gives

$$
\begin{aligned}
\mathbb E[e^{sZ}\mid\mathcal F]
&\le \mathbb E\!\left[
 \frac{H-Z}{2H}e^{-sH}+\frac{H+Z}{2H}e^{sH}
 \,\middle|\,\mathcal F\right]\\
&=\frac{e^{-sH}+e^{sH}}2
 \le e^{s^2H^2/2}.
\end{aligned}
$$

For the last inequality compare the power series. The coefficient of $(sH)^{2j}$ on the left is $1/(2j)!$, bounded by $1/(2^j j!)$ on the right since the even factors of $(2j)!$ already multiply to $2^j j!$.

### Why a fixed-function bound is insufficient

At a fixed stage, index the observations by episode $\tau$. For a predetermined $V$, the [bandit concentration theorem](linear-bandits.md#confidence) applies with $\sigma=H$ and $\lambda=1$. The actions can already depend on past observations. The new issue is that $V_{t+1}^k$ is fitted **after** observing the very successors being evaluated.

For example, let a successor be equally likely to be $L$ or $R$. After observing it, define $V$ to be one on the observed state and zero on the other. Then $V$ evaluated on that observation is always one, whereas its transition average for a fresh draw is $1/2$. The historical error is always $1/2$. This example illustrates why the timing of the choice of $V$ matters.

::: {#lem-lsvi-uniform}
## Uniform concentration for the learned continuations

For the LSVI-UCB value functions and scale in @thm-lsvi-ucb, with probability at least $1-\delta/2$, simultaneously for all $k,t$,

$$
\left\|\sum_{\tau<k}\phi_t^\tau
     \varepsilon_t^\tau(V_{t+1}^k)\right\|_{(\Lambda_t^k)^{-1}}
\le c_0 d H\sqrt{\iota}.
$$

For a fixed choice of $c$, $c_0$ is a numerical constant. Its dependence on $c$ is at most of order $\sqrt{1+\log c}$ for $c\ge1$.
:::

We use @lem-lsvi-uniform as a supplied concentration result. The idea is to cover the possible fitted value functions by a finite list chosen in advance, apply fixed-function concentration at each point of the list, and use a union bound. If a fitted function and a list member differ by at most $\epsilon$ everywhere, their observed values and transition averages each differ by at most $\epsilon$. The corresponding label errors then differ by at most $2\epsilon$. This explains how a uniform bound can permit selecting a function after seeing the data. The classroom argument can continue from this lemma. The optional details below show why the dependence on the bonus scale is mild.

<details>
<summary>Optional proof of the uniform bound using a finite cover</summary>

**1. Bound the class before seeing any data.** For each stage, all fitted continuations have the form

$$
V(x)=\max_a\operatorname{clip}_{[0,H]}
  \big(\phi(x,a)^\top w+\|U\phi(x,a)\|_2\big).
$$

Indeed $U=\beta\Lambda^{-1/2}$ gives the bonus. Since $\Lambda\succeq I$, the sum of squared singular values of $U$ is at most $\beta^2 d$, so $\|U\|_F\le\beta\sqrt d$ in Frobenius norm. Each label lies in $[0,H+1]$, each feature has norm at most 1 and $\|\Lambda^{-1}\|_{\rm op}\le1$. The fitted coefficient therefore satisfies $\|w\|_2\le K(H+1)\le2KH$. The terminal zero function is covered by taking both parameters zero.

**2. Approximate the two parameters.** If each parameter changes by at most $1/(2K)$ in its indicated norm, then every score changes by at most $1/K$. Use Cauchy–Schwarz for the linear part and the reverse triangle inequality followed by $\|(U-U')\phi\|_2\le\|U-U'\|_F\|\phi\|_2$ for the bonus. Clipping and maximization preserve that error bound.

A Euclidean ball of radius $R$ in dimension $m$ has an $h$-net of size at most $(1+2R/h)^m$. To see this, take a maximal collection of points separated by more than $h$. Balls of radius $h/2$ centered at the points are disjoint and lie inside the ball of radius $R+h/2$. Comparing volumes gives the bound, and maximality ensures every point is within $h$ of a center. Apply this twice, viewing a matrix as a vector of $d^2$ entries. For $h=1/(2K)$ the product list has size $M$ satisfying

$$
\log M\le d\log(1+8HK^2)
 +d^2\log(1+4K\beta\sqrt d).
$$

**3. Apply the fixed-function result first.** Choose the lists independently of the observations. Apply the Lecture 10 bound to each stage and each list member with failure probability $\delta/(2HM)$. It holds over all episodes at once. A union bound over $HM$ choices and $\log\det\Lambda_t^k\le d\log(1+K/d)$ give a noise bound of

$$
H\sqrt{d\log(1+K/d)+2\log(2HM/\delta)}.
$$

**4. Pass to the fitted function.** Its label errors differ from the nearest list member's by at most $2/K$. The triangle inequality and $\|\phi\|_{\Lambda^{-1}}\le1$ show that the norm of the change in the sum is at most $K(2/K)=2$. We can now choose the fitted function using the observed data.

For example, take $c=20$. With $\iota=\log(2dKH/\delta)\ge\log 2$ the two logarithms in the list-size bound are at most $6\iota$ and $9\iota$. For the latter use $KHd^{3/2}\le(dKH)^{3/2}$ and $\sqrt\iota\le e^{\iota/2}$. Thus $\log M\le15d^2\iota$, and the noise is at most $H\sqrt{33d^2\iota}+2$. Adding the ridge term $(H+1)\sqrt d$ below still gives less than $20dH\sqrt\iota$. More generally $c$ occurs only inside the second logarithm in $\log M$. The required multiplier grows at most as $\sqrt{1+\log c}$, so any sufficiently large fixed $c$ covers both contributions.

</details>

### Turn the label bound into a prediction bound

Now take $V=V_{t+1}^k$. Multiply @eq-lsvi-fit by $\Lambda_t^k$ and substitute @eq-lsvi-signal-noise into its right side,

$$
\begin{aligned}
\Lambda_t^k w_t^k
&=\sum_{\tau<k}\phi_t^\tau
   \left((\phi_t^\tau)^\top w_t(V)+\varepsilon_t^\tau(V)\right)\\
&=(\Lambda_t^k-I)w_t(V)+
    \sum_{\tau<k}\phi_t^\tau\varepsilon_t^\tau(V).
\end{aligned}
$$

Subtract $\Lambda_t^k w_t(V)$ from both sides to isolate the error,

$$
\Lambda_t^k(w_t^k-w_t(V))
=\sum_{\tau<k}\phi_t^\tau\varepsilon_t^\tau(V)-w_t(V).
$$

The last term is the ridge contribution for unit regularization. As in the [bandit error calculation](linear-bandits.md#prediction-error), take the inverse-matrix norm and apply the triangle inequality. On the uniform event,

$$
\begin{aligned}
\|w_t^k-w_t(V)\|_{\Lambda_t^k}
&\le c_0 dH\sqrt{\iota}+
      \|w_t(V)\|_{(\Lambda_t^k)^{-1}}\\
&\le c_0 dH\sqrt{\iota}+\|w_t(V)\|_2\\
&\le c_0 dH\sqrt{\iota}+(H+1)\sqrt d\\
&\le\beta.
\end{aligned}
$$

The second inequality follows from $\Lambda_t^k\succeq I$. For the third, apply the triangle inequality to $w_t(V)$ and use @eq-transition-normalization,

$$
\begin{aligned}
\|w_t(V)\|_2
&\le \|\theta_t\|_2+
 \left\|\sum_{x'}\mu_t(x')V(x')\right\|_2\\
&\le\sqrt d+\sqrt d\,\|V\|_\infty
\le(H+1)\sqrt d.
\end{aligned}
$$

The last step uses a sufficiently large fixed $c$. By the uniform lemma, $c_0$ grows more slowly than $c$. The ridge term is covered as well since $H+1\le2H$, $\sqrt d\le d$ and $\iota\ge\log 2$.

Finally, for every query $\phi=\phi(x,a)$, weighted Cauchy–Schwarz gives

$$
\begin{aligned}
\left|\phi^\top w_t^k-(B_tV_{t+1}^k)(x,a)\right|
 &=|\phi^\top(w_t^k-w_t(V))|\\
 &\le \|\phi\|_{(\Lambda_t^k)^{-1}}\|w_t^k-w_t(V)\|_{\Lambda_t^k}\\
 &\le \mathrm{CB}_t^k(x,a).
\end{aligned}
$$ {#eq-lsvi-confidence}

This bound covers the backup of **the current learned continuation**. A separate comparison with the optimal continuation is still needed.

## Optimism by backward induction {#optimism}

::: {#lem-lsvi-optimism}
## Simultaneous optimism

Whenever @eq-lsvi-confidence holds at every stage and feasible pair of episode $k$, the computed scores and values satisfy

$$
Q_t^k(x,a)\ge Q_t^\star(x,a),\qquad
V_t^k(x)\ge V_t^\star(x)
$$

for all stages and feasible inputs.
:::

::: {.proof}
**Base case.** $V_{H+1}^k=V_{H+1}^\star=0$.

**Induction step.** Suppose $V_{t+1}^k(x')\ge V_{t+1}^\star(x')$ at every successor. At a fixed $(x,a)$, the difference between the two backups is

$$
\begin{aligned}
&(B_tV_{t+1}^k)(x,a)-(B_tV_{t+1}^\star)(x,a)\\
&\qquad=\sum_{x'}\mathcal P_t(x'\mid x,a)
     \big(V_{t+1}^k(x')-V_{t+1}^\star(x')\big)\ge0 .
\end{aligned}
$$

The immediate rewards cancel. Each probability multiplying a nonnegative difference is nonnegative. Combine this comparison with the lower side of the confidence inequality and the optimal Bellman equation,

$$
\begin{aligned}
\phi^\top w_t^k+\mathrm{CB}_t^k(x,a)
&\ge (B_tV_{t+1}^k)(x,a)\\
&\ge (B_tV_{t+1}^\star)(x,a)\\
&= Q_t^\star(x,a).
\end{aligned}
$$

Clipping is nondecreasing and fixes every number in $[0,H]$, including $Q_t^\star(x,a)$. Apply it to both sides to obtain $Q_t^k(x,a)\ge Q_t^\star(x,a)$. This inequality holds for every available action, so taking maxima over the same menu gives $V_t^k(x)\ge V_t^\star(x)$. This proves the induction step.
:::

With one decision left, the two continuation functions are both zero and the comparison reduces to immediate rewards. At earlier stages, the induction step is precisely where carrying the bonus backward matters.

## From confidence to the loss of an episode {#regret-recursion}

Define the gap between the estimate and the executed policy's true value by

$$
g_t^k(x)=V_t^k(x)-V_t^{\pi^k}(x),\qquad g_{H+1}^k=0.
$$

The optimal value is between these two functions on the optimism event. In particular,

$$
0\le\Delta_k
=V_1^\star(x_1^k)-V_1^{\pi^k}(x_1^k)
\le g_1^k(x_1^k).
$$

### One step leaves an expected future gap

Use the upper side of @eq-lsvi-confidence and add one bonus to each side. This gives

$$
\phi^\top w_t^k+\mathrm{CB}_t^k(x,a)
\le (B_tV_{t+1}^k)(x,a)+2\mathrm{CB}_t^k(x,a).
$$

The right side is nonnegative because rewards, clipped values and bonuses are nonnegative. Clipping the left side preserves the inequality. The lower clip can raise a negative score only to zero, and the upper clip can only reduce a score. Hence the same upper bound holds for $Q_t^k(x,a)$.

Now fix the greedy action $a=\pi_t^k(x)$. Greediness identifies $V_t^k(x)$ with $Q_t^k(x,a)$. The Bellman equation for the deterministic policy uses exactly this same action. Therefore

$$
\begin{aligned}
g_t^k(x)
 &= Q_t^k(x,a)-V_t^{\pi^k}(x)\\
 &= Q_t^k(x,a)-r_t(x,a)-(\mathcal P_tV_{t+1}^{\pi^k})(x,a)\\
 &\le 2\mathrm{CB}_t^k(x,a)
       +(\mathcal P_tV_{t+1}^k)(x,a)
       -(\mathcal P_tV_{t+1}^{\pi^k})(x,a)\\
 &=2\mathrm{CB}_t^k(x,a)+(\mathcal P_tg_{t+1}^k)(x,a).
\end{aligned}
$$ {#eq-lsvi-recursion}

The inequality cancels the immediate reward after applying the score bound. The last equality uses linearity of the transition average. As in LinUCB, the factor two consists of the possible fit error and the added bonus. Here an expected future gap remains.

### Replace the average by a visited successor {#transition-noise}

Elliptical potential counts features that were actually added to a design matrix. To express the preceding inequality along the observed trajectory, define

$$
\zeta_{t+1}^k
=(\mathcal P_t g_{t+1}^k)(x_t^k,a_t^k)-g_{t+1}^k(x_{t+1}^k).
$$

The sign is **expected minus observed**. Rearranging this definition and substituting in @eq-lsvi-recursion gives

$$
\begin{aligned}
g_t^k(x_t^k)-g_{t+1}^k(x_{t+1}^k)
\le 2\mathrm{CB}_t^k(x_t^k,a_t^k)+\zeta_{t+1}^k.
\end{aligned}
$$

Summing over $t$ cancels each interior term at the very same visited state. The left side becomes $g_1^k(x_1^k)-g_{H+1}^k(x_{H+1}^k)=g_1^k(x_1^k)$. Consequently

$$
\Delta_k\le
2\sum_{t=1}^H\mathrm{CB}_t^k(x_t^k,a_t^k)
+\sum_{t=1}^H\zeta_{t+1}^k.
$$ {#eq-lsvi-episode}

The fluctuations here concern **new** transitions generated after fitting the policy. The historical label errors in @eq-lsvi-signal-noise have already been accounted for by the confidence radius.

## Summing over episodes {#lsvi-regret}

### Bound the visited bonuses stage by stage

Fix $t$. As $k$ increases, the stage-$t$ matrix starts at $I$ and adds exactly one outer product per episode,

$$
\Lambda_t^{k+1}=\Lambda_t^k+\phi_t^k(\phi_t^k)^\top.
$$

Apply the [elliptical-potential lemma](linear-bandits.md#elliptical-potential) to this sequence of $K$ vectors, each of norm at most one. The matrix in each summand is the one **before** the corresponding update,

$$
\sum_{k=1}^K\|\phi_t^k\|_{(\Lambda_t^k)^{-1}}^2
\le2\log\det\Lambda_t^{K+1}
\le2d\log(1+K/d).
$$

Cauchy–Schwarz against $K$ ones then bounds the sum of the unsquared lengths by $\sqrt{2Kd\log(1+K/d)}$. Multiply by $\beta$ and add the bounds for the $H$ separate designs to obtain

$$
\sum_{t=1}^H\sum_{k=1}^K\mathrm{CB}_t^k(x_t^k,a_t^k)
\le\beta H\sqrt{2Kd\log(1+K/d)}.
$$ {#eq-lsvi-bonus-sum}

### Bound the new transition fluctuations

Let $\mathcal F_t^k$ contain all earlier observations and the current state and action just before the new successor is drawn. The fitted functions and policy were fixed before episode $k$. The true model is fixed as well, so $g_{t+1}^k$ is a fixed function given this information even though the learner cannot compute its true-policy term. The Markov property now implies

$$
\begin{aligned}
\mathbb E[g_{t+1}^k(X_{t+1}^k)\mid\mathcal F_t^k]
  &=(\mathcal P_tg_{t+1}^k)(x_t^k,a_t^k),\\
\mathbb E[\zeta_{t+1}^k\mid\mathcal F_t^k]&=0.
\end{aligned}
$$

Both $V_{t+1}^k$ and $V_{t+1}^{\pi^k}$ lie in $[0,H]$ on **every history**, so $|g_{t+1}^k|\le H$. Its transition average and its observed value both lie in $[-H,H]$. Their difference has absolute value at most $2H$.

Use the one-sided Azuma–Hoeffding inequality. For a chronological sequence of $T$ conditionally centered increments bounded in absolute value by $b$, the probability that their sum exceeds $u>0$ is at most $\exp(-u^2/(2Tb^2))$. Here $b=2H$. Setting the bound equal to $\delta/2$ gives, with probability at least $1-\delta/2$,

$$
\sum_{k=1}^K\sum_{t=1}^H\zeta_{t+1}^k
\le 2H\sqrt{2T\log(2/\delta)}.
$$ {#eq-lsvi-azuma}

We applied this inequality to the original process. Conditioning on the event that all fits are accurate could change the law of the transitions and spoil the conditional mean calculation.

### Combine the bounds

The failure probabilities of @lem-lsvi-uniform and @eq-lsvi-azuma are at most $\delta/2$ each. Their union has probability at most $\delta$ without any independence assumption. On the intersection of the two success events, sum @eq-lsvi-episode over $k$ and substitute @eq-lsvi-bonus-sum and @eq-lsvi-azuma,

$$
\begin{aligned}
\operatorname{Regret}(K)
&\le2\beta H\sqrt{2Kd\log(1+K/d)}\\
&\quad+2H\sqrt{2T\log(2/\delta)}.
\end{aligned}
$$

To recover the stated rate, both $\log(1+K/d)$ and $\log(2/\delta)$ are at most $\iota=\log(2dT/\delta)$ since $d,H,K\ge1$. Substituting $\beta=cdH\sqrt\iota$ bounds the first term by $2\sqrt2\,c\,d^{3/2}H^2\sqrt K\,\iota$. Using $T=KH$ bounds the second by $2\sqrt2\,H^{3/2}\sqrt K\,\sqrt\iota$. Since $d,H\ge1$ and $\iota\ge\log 2$, a universal constant $C$ absorbs both terms. This proves @thm-lsvi-ucb using the stated concentration inputs.

For fixed $d,H,\delta$, dividing by $K$ gives a bound proportional to $\log K/\sqrt K$ for large $K$. The number of states does not occur explicitly in the rate. In the tabular special case it enters through $d$.

## Optimizing the policy directly {#policy-gradient}

LSVI-UCB constructs action scores and takes their maximizer. A policy-gradient method parameterizes the probability of each action and changes those probabilities to improve expected return. The environment no longer needs to be a linear MDP.

**New notation.** From here on $\theta\in\mathbb R^m$ is a parameter the learner controls. The previous $\theta_t$ described the unknown rewards of an environment. The policy is now stochastic,

$$
A_t\sim\pi_{\theta,t}(\cdot\mid X_t).
$$

Keep the finite horizon, finite states and actions, deterministic rewards $R_t=r_t(X_t,A_t)$, zero terminal payoff and no discount. Each feasible action has positive probability differentiable in $\theta$. The initial law $\rho$, rewards, action menus and transition probabilities are independent of $\theta$.

Start at $X_1\sim\rho$. The return from stage $t$ and the objective are

$$
G_t=\sum_{u=t}^H R_u,\qquad
J(\theta)=\mathbb E_{\pi_\theta}[G_1].
$$

For $N$ independent episodes from the same current policy, $N^{-1}\sum_{i=1}^N G_1^{(i)}$ estimates $J(\theta)$. A fixed batch of recorded rewards contains no explicit $\theta$. To find the derivative we must account for how changing $\theta$ changes **which trajectories are likely**.

### Differentiate the expectation over trajectories {#trajectory-score}

Let $\tau=(x_1,a_1,\ldots,x_H,a_H,x_{H+1})$ now denote an entire feasible trajectory. Write $p_\theta(\tau)$ for its probability. Its total reward is the fixed number $G_1(\tau)=\sum_{t=1}^H r_t(x_t,a_t)$ when the trajectory is held fixed.

Because feasible actions have positive probabilities, a path with zero probability must be ruled out by its initial state or a transition. Those factors are independent of $\theta$. Thus we may sum over a fixed finite set of positive-probability trajectories and use logarithms there.

For any positive differentiable $p$, the chain rule gives $\nabla_\theta\log p=(\nabla_\theta p)/p$. Rearranging and differentiating the finite expectation gives

$$
\begin{aligned}
\nabla_\theta J(\theta)
 &=\nabla_\theta\sum_\tau p_\theta(\tau)G_1(\tau)\\
 &=\sum_\tau G_1(\tau)\nabla_\theta p_\theta(\tau)\\
 &=\sum_\tau p_\theta(\tau)G_1(\tau)
                          \nabla_\theta\log p_\theta(\tau)\\
 &=\mathbb E_{\tau\sim p_\theta}
      [G_1(\tau)\nabla_\theta\log p_\theta(\tau)] .
\end{aligned}
$$ {#eq-trajectory-gradient}

The second line uses the fixed return for each path. The third uses the log-derivative identity. The last reads the sum as an expectation. The vector $\nabla_\theta\log p_\theta(\tau)$ is called the **trajectory score**.

### Which factors depend on the policy?

Generate a trajectory in chronological order. The probability chain rule multiplies the initial probability by the conditional probabilities of the actions and successors. The Markov policy and transition law reduce each conditional probability to

$$
p_\theta(\tau)
 =\rho(x_1)\prod_{t=1}^H
 \pi_{\theta,t}(a_t\mid x_t)\mathcal P_t(x_{t+1}\mid x_t,a_t).
$$

There is no extra factor for rewards since they are determined by the listed pairs. Take logarithms, then differentiate,

$$
\begin{aligned}
\log p_\theta(\tau)
 &=\log\rho(x_1)+\sum_{t=1}^H\log\pi_{\theta,t}(a_t\mid x_t)\\
 &\quad+\sum_{t=1}^H\log\mathcal P_t(x_{t+1}\mid x_t,a_t),\\
\nabla_\theta\log p_\theta(\tau)
 &=\sum_{t=1}^H\nabla_\theta\log\pi_{\theta,t}(a_t\mid x_t).
\end{aligned}
$$

At fixed states and actions, the initial probability and every transition factor have zero derivative with respect to $\theta$. The marginal distribution of $X_t$ can still change when the policy changes. The likelihood of earlier actions already accounts for this change in the trajectory probability.

Substituting into @eq-trajectory-gradient gives the full-return policy gradient,

$$
\nabla_\theta J(\theta)
=\mathbb E_{\pi_\theta}\!\left[
 G_1\sum_{t=1}^H\nabla_\theta\log\pi_{\theta,t}(A_t\mid X_t)
 \right].
$$ {#eq-full-return-gradient}

The gradient can therefore be estimated without knowing the transition probabilities. The sampled trajectories come from the environment, and the required derivatives are those of the learner's own policy.

## A sampled REINFORCE update {#reinforce}

Collect $N$ independent episodes with the same fixed parameter $\theta$. For episode $i$ let $s_t^{(i)}=\nabla_\theta\log\pi_{\theta,t}(a_t^{(i)}\mid x_t^{(i)})$ be the **action score** evaluated at the sampling parameter. Sum the scores within each episode and multiply by its total return. The full-return REINFORCE estimator is

$$
\widehat g=\frac1N\sum_{i=1}^N G_1^{(i)}
                       \sum_{t=1}^H s_t^{(i)}.
$$

The divisor is the number of episodes. The objective uses a sum of rewards over the horizon, and the trajectory score is also a sum. Linearity of expectation followed by @eq-full-return-gradient gives

$$
\begin{aligned}
\mathbb E[\widehat g]
&=\frac1N\sum_{i=1}^N
  \mathbb E\!\left[G_1^{(i)}\sum_{t=1}^H s_t^{(i)}\right]\\
&=\frac1N\sum_{i=1}^N\nabla_\theta J(\theta)
 =\nabla_\theta J(\theta).
\end{aligned}
$$

Each episode uses the same policy whose gradient we want. No independence between the actions and rewards of a single episode was used. For a step size $\alpha>0$, a stochastic gradient **ascent** step is

$$
\theta_{\rm new}=\theta+\alpha\widehat g.
$$

The plus sign reflects maximization. Unbiasedness concerns the expected gradient estimate. A noisy sample or large step can still reduce the objective.

### Which rewards belong with a particular action? {#return-to-go}

The score of $A_t$ currently receives the weight

$$
G_1=\underbrace{\sum_{u=1}^{t-1}R_u}_{\text{already observed}}
   +\underbrace{\sum_{u=t}^H R_u}_{G_t}.
$$

For example, with three stages the score of $A_2$ gets $R_1+R_2+R_3$. The **return-to-go** keeps $R_2+R_3$, including the reward of the current action. The identity introduced at the end of this lecture is

$$
\nabla_\theta J(\theta)
=\mathbb E_{\pi_\theta}\!\left[
  \sum_{t=1}^H\nabla_\theta\log\pi_{\theta,t}(A_t\mid X_t)G_t
 \right].
$$

The two gradient estimators can differ on a particular trajectory. To show that the expectation stays the same, we need the conditional mean of the action score given the history just before choosing $A_t$. [Lecture 13 proves this identity and the return-to-go formula](reinforce-and-ppo.md#return-to-go).

## Check your understanding {#mdp-gradient-checks}

1. Suppose two stage-$t$ pairs have identical features. Under the linear MDP assumption, can they have different immediate rewards? Can they have different transition probabilities to a particular successor?
2. In the two-desk example, why is the second diagonal entry of $\Lambda_2^3$ equal to $1$ even though desk $R$ has already been visited? Why is the second diagonal entry of $\Lambda_1^3$ equal to $2$?
3. A stored transition has reward $0.2$ and successor $L$. The fitted continuation at $L$ changes from $0.6$ to $0.9$ before a new episode. What changes in the stored row, the regression label, and the contribution to the design?
4. Which inequality compares the fitted mean to a backup? Which extra argument compares the optimistic score to $Q_t^\star$? Why can an upper clip at $H$ preserve optimism?
5. Why do we need uniform concentration for the historical errors $\varepsilon_t^\tau(V_{t+1}^k)$ but only conditional centering and boundedness for the new $\zeta_{t+1}^k$? What happens to $\zeta_{t+1}^k$ with deterministic transitions?
6. If each stage contributes at most $\beta\sqrt{2Kd\log(1+K/d)}$ in bonuses, where do the two powers of $H$ in the leading episode-based rate come from?
7. Why does differentiating $J(\theta)$ involve derivatives of action probabilities even though a fixed trajectory's return has zero derivative? For $H=3$, which full-return term is removed from the weight of the third action score by using return-to-go?

<details><summary>Check your answers</summary>

1. Both rewards equal the same dot product with $\theta_t$. For every fixed successor, both transition probabilities equal the same dot product with $\mu_t(x')$. Neither can differ.
2. The second stage-2 coordinate counts uses of the new action, with an initial regularizer of one. The visit to $R$ used common. At stage 1 the second coordinate counts right, which was used once, giving $1+1=2$.
3. The row is unchanged. Its label increases from $0.2+0.6=0.8$ to $0.2+0.9=1.1$. Its contribution $\phi\phi^\top$ to the design is unchanged, while $\phi y$ in the regression's right side increases by $0.3\phi$.
4. Equation @eq-lsvi-confidence covers $B_tV_{t+1}^k$. Induction and nonnegative transition probabilities imply $B_tV_{t+1}^k\ge B_tV_{t+1}^\star$. True optimal scores are at most $H$, so the upper clip cannot push an optimistic estimate below them.
5. Historical successors may have influenced the fitted continuation. The new successor is drawn after the gap function has been fixed. With deterministic transitions the transition average equals the single possible realized value, giving $\zeta_{t+1}^k=0$.
6. One factor $H$ comes from summing $H$ separate designs. The other enters through $\beta=cdH\sqrt{\iota}$. The remaining power of $d$ is $d\sqrt d$ from the radius and the potential bound.
7. The probabilities of the trajectories in the expectation change with the policy. On a fixed trajectory only the policy factors depend on $\theta$, so differentiating their log product sums their scores. For the third action the weight changes from $R_1+R_2+R_3$ to $R_3$, removing $R_1+R_2$.

</details>

This note covers Lecture 11 through p. 37. The linear MDP analysis follows the course treatment of LSVI-UCB based on Jin, Yang, Wang and Jordan (2020) and Yudong Chen's CS839 lectures 21–23. The policy-gradient derivation follows the finite-horizon version used in class.

[Previous lecture](linear-bandits.md) · [All course notes](index.md) · [Next lecture](reinforce-and-ppo.md) · [Schedule](../schedule.md)
