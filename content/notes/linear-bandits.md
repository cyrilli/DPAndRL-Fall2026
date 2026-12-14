---
title: Exploration in linear bandits
subtitle: Lecture 10
sidebar: notes
body-classes: course-notes
toc: true
number-sections: true
---

On Monday and Tuesday a campus news app could show Mei only sports stories. She saw one each day and rated both $+1/2$ on a scale from $-1$ to $1$. On Wednesday the editors can offer sports, music, or a story about the halftime concert. **How should the app score a story it has never shown?**

The [previous note](q-learning-to-dqn.md) considered the problem of collecting experience while learning to act. Here we isolate exploration by assuming that today's action leaves tomorrow's menu distribution unchanged. We will use a shared regression model to predict rewards, turn uncertainty about its coefficients into a bonus for each available action, and bound the cumulative cost of choosing by these optimistic scores.

## From bandit feedback to a linear model {#linear-bandit}

The app observes only the rating of the story it shows. This is **bandit feedback**. The two sports observations are compatible with very different music preferences. For example, suppose we consider just two possible profiles for Mei.

| Candidate profile | Mean for pure sports | Mean for pure music |
|:--|--:|--:|
| Dislikes music coverage | $0.5$ | $-0.6$ |
| Enjoys music coverage | $0.5$ | $0.6$ |

An optimistic rule takes the highest plausible mean separately for each action. It compares $0.5$ with $0.6$ and tries music. We will replace this illustrative list of profiles by a confidence set determined by data and assumptions on the noise.

Let $\theta_\star=(\theta_s,\theta_m)^\top$ collect the unknown mean ratings for pure sports and pure music. Describe a story by a vector $\phi$ of the two topic shares. Assume that the story's mean is $\phi^\top\theta_\star$.

| Story | Feature vector | Mean rating |
|:--|:--|:--|
| Sports | $e_1=(1,0)^\top$ | $\theta_s$ |
| Music | $e_2=(0,1)^\top$ | $\theta_m$ |
| Halftime concert | $(e_1+e_2)/2$ | $(\theta_s+\theta_m)/2$ |

Every sports rating now tells us something about the halftime story. It gives no direct observation of the pure music coordinate. This sharing comes from the assumed relation among means.

### The order of events

There are $N$ rounds, a known feature map $(x,a)\mapsto\phi(x,a)\in\mathbb R^d$, and one unknown, fixed vector $\theta_\star\in\mathbb R^d$. In round $t$ the learner proceeds as follows.

1. Observe the context $X_t=x_t$ and a finite, nonempty menu $\mathcal A_t(x_t)$. Each available arm has mean reward $r_t(x_t,a)=\phi(x_t,a)^\top\theta_\star$.
2. Select $A_t=a_t$ from this menu. Write $\phi_t=\phi(x_t,a_t)$ for the selected feature.
3. Receive $R_t=\phi_t^\top\theta_\star+\eta_t$. The noise has conditional mean zero given all information through the choice of $A_t$.
4. If $t<N$, the environment supplies the next context. Contexts can be correlated over time. The learner's action does not control their evolution.

In a multi-armed bandit with one mean per arm, the context can be fixed and each arm can have its own coordinate. In a contextual linear bandit the same action label can have different features in different contexts. In an MDP, an action can also affect which state comes next. A *linear MDP* places linear structure on the transition probabilities as well as on the mean rewards.

### The comparator and pseudo-regret {#pseudo-regret}

Let $a_t^\star$ be any maximizer of the true mean in the observed menu and set $\phi_t^\star=\phi(x_t,a_t^\star)$. The **instantaneous regret** and **cumulative pseudo-regret** are

$$
\begin{aligned}
\Delta_t
&=r_t(x_t,a_t^\star)-r_t(x_t,a_t)\\
&=(\phi_t^\star-\phi_t)^\top\theta_\star\ge 0,\\
\operatorname{Reg}(N)&=\sum_{t=1}^N\Delta_t.
\end{aligned}
$$

Each difference compares conditional means at the same context. The realized reward contains noise and can exceed even the best arm's mean. Pseudo-regret can still be random because past rewards influence which arms are selected.

Why would an oracle that knows the model maximize the immediate mean? For the DP comparison, specialize to a finite set of Markov contexts with action-independent transition probabilities $\mathcal P_t(x'\mid x)$. At a fixed $x$ the optimal Bellman equation gives

$$
Q_t^\star(x,a)=r_t(x,a)+
\sum_{x'}\mathcal P_t(x'\mid x)V_{t+1}^\star(x').
$$

The sum is the same for every available arm and is zero at the last round. Subtracting the scores of any two arms therefore leaves exactly their immediate mean difference. For a learner, today's feedback can still improve tomorrow's decision. This is the reason to explore even when actions have no physical effect on the next context.

## Fitting the reward and measuring error {#ridge-regression}

At the start of round $t$, only the $t-1$ previous feature–reward pairs are available. Following [ridge regression in Lecture 6](function-approximation-and-lsvi.md#least-squares), choose $\lambda>0$ and minimize

$$
L_t(\theta)=\sum_{i<t}(R_i-\phi_i^\top\theta)^2
             +\lambda\|\theta\|_2^2.
$$

The residual has gradient $-\phi_i$. The chain rule for its square and the derivative of the penalty give

$$
\begin{aligned}
\tfrac12\nabla L_t(\theta)
&=\sum_{i<t}\phi_i(\phi_i^\top\theta-R_i)+\lambda\theta\\
&=\left(\lambda I+\sum_{i<t}\phi_i\phi_i^\top\right)\theta
  -\sum_{i<t}\phi_iR_i.
\end{aligned}
$$

Define the $d\times d$ regularized Gram matrix and the reward-weighted sum by

$$
\Lambda_t=\lambda I+\sum_{i<t}\phi_i\phi_i^\top,\qquad
b_t=\sum_{i<t}\phi_iR_i.
$$

For every nonzero $v$, $v^\top\Lambda_t v=\lambda\|v\|_2^2+\sum_{i<t}(\phi_i^\top v)^2>0$. Thus the Hessian $2\Lambda_t$ is positive definite. The zero of the gradient is the unique minimizer, given by

$$
\Lambda_t\widehat\theta_t=b_t,\qquad
\widehat\theta_t=\Lambda_t^{-1}b_t.
$$ {#eq-linucb-fit}

Initially $\Lambda_1=\lambda I$ and $b_1=0$, so $\widehat\theta_1=0$. After observing $R_t$, add $\phi_t\phi_t^\top$ to $\Lambda_t$ and $\phi_tR_t$ to $b_t$. A reward of zero can therefore change the next decision even when $b_t$ stays the same.

### One parameter bound controls every arm {#prediction-error}

For a symmetric positive definite matrix $M$, the inner product $\langle u,v\rangle_M=u^\top Mv$ induces the norm $\|v\|_M=\sqrt{v^\top Mv}$. Write $e_t=\widehat\theta_t-\theta_\star$. We want a bound on the scalar prediction error $\phi^\top e_t$ for any query $\phi$.

Choose $u=\Lambda_t^{-1}\phi$. Symmetry gives $u^\top\Lambda_t=\phi^\top$. Cauchy–Schwarz in this inner product yields

$$
\begin{aligned}
|\phi^\top e_t|
 &=|(\Lambda_t^{-1}\phi)^\top\Lambda_t e_t|\\
 &\le \|\Lambda_t^{-1}\phi\|_{\Lambda_t}\|e_t\|_{\Lambda_t}\\
 &=\|\phi\|_{\Lambda_t^{-1}}\|e_t\|_{\Lambda_t}.
\end{aligned}
$$ {#eq-linucb-prediction}

The last equality follows by squaring the first factor, which gives $\phi^\top\Lambda_t^{-1}\Lambda_t\Lambda_t^{-1}\phi=\phi^\top\Lambda_t^{-1}\phi$. The first factor depends on the queried direction. The second is common to every arm, including the one selected after comparing all the scores.

### Separating noise and regularization

Substitute the actual reward model in @eq-linucb-fit. Since the observed outer products sum to $\Lambda_t-\lambda I$,

$$
\begin{aligned}
\Lambda_t\widehat\theta_t
 &= (\Lambda_t-\lambda I)\theta_\star+\sum_{i<t}\phi_i\eta_i,\\
\Lambda_t e_t
 &=\sum_{i<t}\phi_i\eta_i-\lambda\theta_\star.
\end{aligned}
$$

The second line subtracts $\Lambda_t\theta_\star$ from both sides. Take the $\Lambda_t^{-1}$-norm. The left side has squared norm $e_t^\top\Lambda_t\Lambda_t^{-1}\Lambda_t e_t=\|e_t\|_{\Lambda_t}^2$. The triangle inequality gives

$$
\begin{aligned}
\|e_t\|_{\Lambda_t}
&\le \left\|\sum_{i<t}\phi_i\eta_i\right\|_{\Lambda_t^{-1}}
   +\lambda\|\theta_\star\|_{\Lambda_t^{-1}}\\
&\le \left\|\sum_{i<t}\phi_i\eta_i\right\|_{\Lambda_t^{-1}}
   +\sqrt\lambda\,\|\theta_\star\|_2.
\end{aligned}
$$ {#eq-linucb-noise-bias}

Indeed, $\Lambda_t\succeq\lambda I$ means that $\Lambda_t-\lambda I$ is positive semidefinite. All eigenvalues of $\Lambda_t$ are at least $\lambda$, so the largest eigenvalue of its inverse is at most $1/\lambda$. The second term bounds the effect of ridge shrinkage, which remains possible even with noiseless observations.

## A confidence ellipsoid for adaptive data {#confidence}

The chosen features can depend on previous rewards. For example, a high rating on a day with several choices may cause the app to select more sports stories the next day. Treating the whole future design as fixed in advance could reveal information about earlier noise. Instead we record what was known **just before each reward**.

Let $\mathcal F_0\subseteq\cdots\subseteq\mathcal F_N$ be an increasing sequence of information sets (a filtration). Here $\mathcal F_{i-1}$ includes the past, the current context and menu, and the chosen action at round $i$. Thus $\phi_i$ is known given $\mathcal F_{i-1}$, and $\eta_i$ is measurable with respect to $\mathcal F_i$. Assume that for a fixed $\sigma\ge 0$ and every real $s$,

$$
\mathbb E[\exp(s\eta_i)\mid\mathcal F_{i-1}]
\le \exp(s^2\sigma^2/2)
\qquad\text{almost surely}.
$$

This conditional sub-Gaussian assumption controls the noise tails. Conditional mean zero alone does not imply it.

::: {#thm-bandit-concentration}
## Self-normalized concentration

Under these timing and noise assumptions, fix $\lambda>0$ and $0<\delta<1$. With probability at least $1-\delta$, simultaneously for $t=1,\ldots,N+1$,

$$
\left\|\sum_{i<t}\phi_i\eta_i\right\|_{\Lambda_t^{-1}}
\le \sigma\sqrt{
  \log\frac{\det\Lambda_t}{\det(\lambda I)}
   +2\log(1/\delta)}.
$$
:::

We use this probability theorem as a given result (Abbasi-Yadkori, Pál and Szepesvári, *Improved Algorithms for Linear Stochastic Bandits*, 2011, Theorem 1). The same observed features enter the noise sum and the matrix that measures its length. The theorem controls all rounds on one event. The remaining steps turn that event into statements about predictions and decisions.

### A radius computable from the round number

Assume $\|\phi(x_t,a)\|_2\le1$ for all available arms and $\|\theta_\star\|_2\le S$. The trace of a rank-one matrix $\phi_i\phi_i^\top$ is the sum of its diagonal entries, $\|\phi_i\|_2^2$. Therefore

$$
\operatorname{tr}\Lambda_t
=d\lambda+\sum_{i<t}\|\phi_i\|_2^2
\le d\lambda+t-1.
$$

The positive eigenvalues of $\Lambda_t$ have this trace as their sum and $\det\Lambda_t$ as their product. Their geometric mean is at most their arithmetic mean. Using $\det(\lambda I)=\lambda^d$ gives

$$
\frac{\det\Lambda_t}{\det(\lambda I)}
\le\left(\frac{\operatorname{tr}\Lambda_t}{d\lambda}\right)^d
\le\left(1+\frac{t-1}{d\lambda}\right)^d.
$$ {#eq-bandit-trace}

Insert this bound into @thm-bandit-concentration and then into @eq-linucb-noise-bias. We obtain

$$
\begin{aligned}
\|\widehat\theta_t-\theta_\star\|_{\Lambda_t}&\le\beta_t,\\
\beta_t&=\sqrt{\lambda}\,S+
\sigma\sqrt{d\log\left(1+\frac{t-1}{d\lambda}\right)+2\log(1/\delta)}.
\end{aligned}
$$ {#eq-bandit-radius}

Equivalently, on this same event $\theta_\star$ belongs to every **confidence ellipsoid**

$$
\mathcal C_t=\{\theta\in\mathbb R^d:
 \|\theta-\widehat\theta_t\|_{\Lambda_t}\le\beta_t\}.
$$

In a unit eigenvector direction with eigenvalue $\ell$, a displacement of length $u$ from the center contributes $\ell u^2$ to the squared norm. The corresponding semiaxis has length $\beta_t/\sqrt{\ell}$. Thus a large design eigenvalue indicates precise information in that direction for a given radius.

## LinUCB and the highest plausible mean {#linucb}

For a query $\phi$, define the fitted mean $\widehat\mu_t(\phi)=\phi^\top\widehat\theta_t$ and the **confidence half-width**

$$
\mathrm{CB}_t(\phi)=\beta_t\sqrt{\phi^\top\Lambda_t^{-1}\phi}.
$$

By @eq-linucb-prediction and @eq-bandit-radius the true mean lies between $\widehat\mu_t(\phi)-\mathrm{CB}_t(\phi)$ and $\widehat\mu_t(\phi)+\mathrm{CB}_t(\phi)$. One ellipsoid gives these inequalities simultaneously for every direction. No extra probability allowance per arm is needed.

::: {#lem-linucb-support}
## Maximizing an arm's mean over the ellipsoid

The upper endpoint is attained by a parameter in the confidence set. Specifically,

$$
\mathrm{UCB}_t(\phi):=\max_{\theta\in\mathcal C_t}\phi^\top\theta
=\widehat\mu_t(\phi)+\mathrm{CB}_t(\phi).
$$
:::

::: {.proof}
For any $\theta\in\mathcal C_t$, apply the weighted Cauchy–Schwarz argument to $\theta-\widehat\theta_t$. This bounds the increase in predicted mean by $\|\phi\|_{\Lambda_t^{-1}}\beta_t$. To attain the bound when $\phi\ne0$, choose

$$
\theta^+=\widehat\theta_t+
\beta_t\frac{\Lambda_t^{-1}\phi}{\sqrt{\phi^\top\Lambda_t^{-1}\phi}}.
$$

The numerator of the fraction has $\Lambda_t$-norm $\sqrt{\phi^\top\Lambda_t^{-1}\phi}$, so the displacement has $\Lambda_t$-norm $\beta_t$. Its contribution to the mean is

$$
\phi^\top(\theta^+-\widehat\theta_t)
=\beta_t\frac{\phi^\top\Lambda_t^{-1}\phi}
                 {\sqrt{\phi^\top\Lambda_t^{-1}\phi}}
=\mathrm{CB}_t(\phi).
$$

If $\phi=0$, every parameter gives mean zero and the formula still holds.
:::

**LinUCB** fits $\widehat\theta_t$ once before scoring the menu. It selects

$$
a_t\in\arg\max_{a\in\mathcal A_t(x_t)}
  \mathrm{UCB}_t(\phi(x_t,a)),
$$

then observes only that arm's reward and updates the two sums for the next round. Each arm can attain its own upper bound at a different point of the same ellipsoid. The bonus influences the choice and is never added to the observed reward.

### One-hot features and counts {#one-hot-bonus}

If $\phi(a)=e_a$ is the coordinate vector for arm $a$, each pull adds one to a single diagonal entry. Let $N_t(a)$ count pulls of $a$ strictly before round $t$. Then $\Lambda_t$ is diagonal with entries $\lambda+N_t(a)$. Inverting the diagonal matrix gives

$$
\widehat\mu_t(e_a)=
\frac{\sum_{i<t:\,a_i=a}R_i}{\lambda+N_t(a)},\qquad
\mathrm{CB}_t(e_a)=\frac{\beta_t}{\sqrt{\lambda+N_t(a)}}.
$$

At the same round, a rarely pulled arm has a larger bonus. With shared features an arm can benefit from observations of other arms, so its own pull count no longer determines its bonus.

## Worked example with three headlines {#headline-example}

For the news app, use $d=2$, $\lambda=1$, $S=0.8$, $\sigma=0.05$ and $\delta=0.1$. These are supplied inputs for the example. In particular, two observed ratings cannot establish the assumed noise scale. Use the radius in @eq-bandit-radius throughout.

### Wednesday's choice

The two observations are $(e_1,1/2)$ and $(e_1,1/2)$. Thus

$$
\begin{aligned}
\Lambda_3&=I+2e_1e_1^\top=\operatorname{diag}(3,1),\\
b_3&=e_1(1/2)+e_1(1/2)=e_1,\\
\widehat\theta_3&=\Lambda_3^{-1}b_3=(1/3,0)^\top.
\end{aligned}
$$

The same fit follows by completing the square in the objective,

$$
2(1/2-\theta_s)^2+\theta_s^2+\theta_m^2
=3(\theta_s-1/3)^2+\theta_m^2+1/6.
$$

Both squares vanish at the stated fit. The sports estimate is below the sample average $1/2$ because of regularization. The radius and the squared length of the halftime direction are

$$
\begin{aligned}
\beta_3&=0.8+0.05\sqrt{2\log 2+2\log 10}\approx0.92239,\\
\|\phi_{\rm mix}\|_{\Lambda_3^{-1}}^2
&=\frac{(1/2)^2}{3}+(1/2)^2=\frac13.
\end{aligned}
$$

For each row add the half-width to the fit. The final column uses the unrounded numbers.

| Story | Fitted mean | Half-width | UCB |
|:--|--:|--:|--:|
| Sports | $1/3$ | $\beta_3/\sqrt3$ | $0.866$ |
| Music | $0$ | $\beta_3$ | $0.922$ |
| Halftime | $1/6$ | $\beta_3/\sqrt3$ | $0.699$ |

The fitted means favor sports. LinUCB chooses **music**. Both music and halftime are untried, but the music coordinate of the halftime feature is only $1/2$.

Why can the music UCB exceed $S=0.8$? The bound on the true parameter was used to choose the radius. This version of LinUCB maximizes over the whole resulting ellipsoid, which can contain points outside the ball $\|\theta\|_2\le S$. Such extra points can make an upper bound conservative.

### Reading the halftime score from the ellipse

The Wednesday ellipse is $3(\theta_s-1/3)^2+\theta_m^2\le\beta_3^2$. A constant halftime mean $c$ corresponds to the line $\theta_s+\theta_m=2c$. Increase $c$ until this line last touches the ellipse. The touching point is the maximizer from @lem-linucb-support,

$$
\theta^+=\left(\frac13+\frac{\beta_3}{2\sqrt3},
                    \frac{\sqrt3\,\beta_3}{2}\right)^\top
\approx (0.600,0.799)^\top.
$$

~~~{=html}
<figure>
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 552 392" width="620" style="display:block;margin:0 auto;height:auto" role="img" aria-label="Sports and music preference coordinates. Wednesday's ellipse is centered at one third, zero, and is narrower horizontally. The line for a halftime mean of one half intersects it. A parallel line tangent at 0.600, 0.799 gives a maximum of about 0.699.">
<g font-family="system-ui, sans-serif" font-size="16" fill="#423b3c">
<ellipse cx="173" cy="213" rx="87.869" ry="152.194" fill="#f3eafa" stroke="#662878" stroke-width="2"/>
<path d="M 50 213 H 412 M 404 209 l 8 4 -8 4 M 118 379 V 24 M 114 32 l 4 -8 4 8" fill="none" stroke="#685e58" stroke-width="1.4"/>
<text x="103" y="19" text-anchor="end">Music</text>
<text x="424" y="218">Sports</text>
<path d="M 105 35 L 283 213" stroke="#166c6a" stroke-width="2.2" stroke-dasharray="7 5" fill="none"/>
<path d="M 157.74 22 L 348.74 213" stroke="#662878" stroke-width="2.6"/>
<circle cx="173" cy="213" r="4.2" fill="#662878"/>
<circle cx="283" cy="213" r="4" fill="#166c6a"/>
<circle cx="348.74" cy="213" r="4" fill="#662878"/>
<circle cx="216.93" cy="81.20" r="5" fill="#662878"/>
<path d="M 222 81 H 269 L 291 60 H 308" stroke="#662878" fill="none"/>
<path d="M 174 104 H 149 L 91 81 H 68" stroke="#166c6a" fill="none"/>
<text x="57" y="72" fill="#166c6a" text-anchor="middle">c = 0.5</text>
<text x="318" y="54" fill="#662878" font-weight="600">c ≈ 0.699</text>
<text x="318" y="78" fill="#662878">Contact at (0.600, 0.799)</text>
<text x="102" y="237">0</text>
<text x="173" y="237" text-anchor="middle">1/3</text>
<text x="283" y="237" text-anchor="middle">1</text>
<text x="349" y="237" text-anchor="middle">1.398</text>
<path d="M 249 289 H 290" stroke="#662878" fill="none"/>
<text x="300" y="295" fill="#662878">Wednesday's confidence set</text>
</g>
</svg>
<figcaption>Each line has sports intercept 2c. The tangent intercept is about 1.398, so the highest plausible halftime mean is about 0.699. The axes measure the two unknown means.</figcaption>
</figure>
~~~

### Thursday after a neutral rating

Suppose the app shows music on Wednesday and receives $R_3=0$. The update adds $e_2e_2^\top$ to $\Lambda_3$ and zero to $b_3$. Hence $\Lambda_4=\operatorname{diag}(3,2)$, $b_4=e_1$ and $\widehat\theta_4=(1/3,0)^\top$. The radius increases slightly to

$$
\beta_4=0.8+0.05\sqrt{2\log(1+3/2)+2\log 10}\approx0.92686.
$$

| Story | Thursday's UCB | Value |
|:--|:--|--:|
| Sports | $1/3+\beta_4/\sqrt3$ | $0.868$ |
| Music | $\beta_4/\sqrt2$ | $0.655$ |
| Halftime | $1/6+\beta_4\sqrt{1/12+1/8}$ | $0.590$ |

Now **sports** wins. The fitted means stayed exactly the same. An observation of zero still supplied information about the music coordinate, shrinking the directional lengths for both music and halftime.

## The cost of one optimistic choice {#instantaneous-regret}

Fix a round on the simultaneous confidence event. The optimal arm's mean is at most its upper bound. The selected arm maximizes that upper bound, and confidence also controls how far its own fit can exceed its mean. In order, these facts give

$$
\begin{aligned}
r_t(x_t,a_t^\star)
 &\le \mathrm{UCB}_t(\phi_t^\star)\\
 &\le \mathrm{UCB}_t(\phi_t)\\
 &=\widehat\mu_t(\phi_t)+\mathrm{CB}_t(\phi_t)\\
 &\le r_t(x_t,a_t)+2\,\mathrm{CB}_t(\phi_t).
\end{aligned}
$$

Subtract the selected arm's mean to get

$$
0\le\Delta_t\le2\,\mathrm{CB}_t(\phi_t)
 =2\beta_t\|\phi_t\|_{\Lambda_t^{-1}}.
$$ {#eq-bandit-gap}

The factor $2$ is the full width of the selected arm's interval in units of its half-width. One half-width covers the possible fit error and one is added by the decision rule. Crucially, the bound depends only on the selected feature. That is exactly the feature added to the design matrix.

Because the radius in @eq-bandit-radius is nondecreasing, we can use $\beta_N$ in every term. Cauchy–Schwarz applied to the $N$ lengths and a vector of $N$ ones gives

$$
\begin{aligned}
\operatorname{Reg}(N)
&\le 2\beta_N\sum_{t=1}^N\|\phi_t\|_{\Lambda_t^{-1}}\\
&\le 2\beta_N\sqrt{N\sum_{t=1}^N\|\phi_t\|_{\Lambda_t^{-1}}^2}.
\end{aligned}
$$ {#eq-linucb-sum}

We must control a sum of squared lengths measured in a different matrix at each round.

## Elliptical potential {#elliptical-potential}

A feature with large uncertainty causes a large relative increase in the determinant of the design. In the example, $\det\Lambda_3=3$. A third sports rating would raise the determinant to $4$, a factor of $1+1/3$. The first music rating raises it to $6$, a factor of $1+1$. The added fractions $1/3$ and $1$ are the two squared lengths **before** the update.

::: {#lem-bandit-potential}
## Elliptical potential for a unit initial matrix

Take $\lambda=1$ and any sequence of features with $\|\phi_t\|_2\le1$. With $\Lambda_t=I+\sum_{i<t}\phi_i\phi_i^\top$,

$$
\sum_{t=1}^N\|\phi_t\|_{\Lambda_t^{-1}}^2
\le2\log\det\Lambda_{N+1}
\le2d\log(1+N/d).
$$
:::

::: {.proof}
**Relate one length to one determinant ratio.** For positive definite $M$, let $u=M^{-1/2}v$, where $M^{1/2}$ is the symmetric positive square root. Factor

$$
M+vv^\top=M^{1/2}(I+uu^\top)M^{1/2}.
$$

For $u\ne0$, $I+uu^\top$ multiplies $u$ by $1+\|u\|_2^2$ and leaves every vector orthogonal to $u$ unchanged. The product of its eigenvalues is $1+\|u\|_2^2$, which also holds for $u=0$. Multiplying determinants gives

$$
\det(M+vv^\top)=\det M\,(1+v^\top M^{-1}v).
$$

Use $M=\Lambda_t$ and $v=\phi_t$. If $z_t=\|\phi_t\|_{\Lambda_t^{-1}}^2$, the update now reads

$$
\frac{\det\Lambda_{t+1}}{\det\Lambda_t}=1+z_t.
$$

**Convert ratios into a sum.** Since $\Lambda_t\succeq I$, its inverse has eigenvalues at most one. Hence $0\le z_t\le\|\phi_t\|_2^2\le1$. For $0\le z\le1$, $2\log(1+z)-z$ starts at zero and has derivative $2/(1+z)-1\ge0$. Thus $z_t\le2\log(1+z_t)$. Substituting the determinant ratios yields

$$
\begin{aligned}
\sum_{t=1}^N z_t
 &\le2\sum_{t=1}^N
       \big(\log\det\Lambda_{t+1}-\log\det\Lambda_t\big)\\
 &=2\log\det\Lambda_{N+1}-2\log\det\Lambda_1\\
 &=2\log\det\Lambda_{N+1}.
\end{aligned}
$$

The interior terms cancel and $\det\Lambda_1=\det I=1$.

**Bound the final determinant.** Apply @eq-bandit-trace with $t=N+1$ and $\lambda=1$. We have $\det\Lambda_{N+1}\le(1+N/d)^d$. Taking logarithms proves the claim.
:::

This argument holds for every realized sequence, even when the arms are chosen adaptively. The unit initial matrix was used to ensure $z_t\le1$. For an arbitrary small positive $\lambda$, that step needs to be checked again.

## Cumulative regret for LinUCB {#linucb-regret}

::: {#thm-linucb-regret}
## LinUCB pseudo-regret

Under the linear reward and conditional noise assumptions above, take $\|\theta_\star\|_2\le S$, $\|\phi(x_t,a)\|_2\le1$ and $\lambda=1$. Run LinUCB with @eq-bandit-radius. With probability at least $1-\delta$,

$$
\operatorname{Reg}(N)
\le 2\beta_N\sqrt{2Nd\log(1+N/d)}.
$$
:::

::: {.proof}
On the event of @thm-bandit-concentration, @eq-bandit-radius holds at every round. Weighted Cauchy–Schwarz gives simultaneous arm bounds, so @eq-bandit-gap and its sum @eq-linucb-sum hold. Apply @lem-bandit-potential to the actual sequence of selected arms in that sum. This last step has no additional failure probability.
:::

For bounded $S$ and $\sigma$, $\beta_N=\widetilde O(\sqrt d)$ and $\operatorname{Reg}(N)=\widetilde O(d\sqrt N)$. Here $\widetilde O$ suppresses logarithmic factors, including dependence on $1/\delta$. For fixed $d$ and $\delta$, the high-probability bound on the average loss tends to zero as $N$ grows. It allows individual rounds on which exploration selects a suboptimal arm.

## When the action changes the next menu {#next-menu}

Suppose a visit now has two screens. The first choice opens the Sports desk $L$ or the Events desk $R$. Both offer a recap, but only $R$ offers a new live session. Reaching the untried action requires choosing $R$ first. The continuation terms for the two first actions can now differ. The [next note](linear-mdps-and-policy-gradients.md#bonus-propagation) shows how including a bonus in a Bellman backup can change that first choice.

## Check your understanding {#bandit-checks}

1. In the headline example, which combination of parameters gives the average of the two pure-topic means? Can any number of sports ratings alone identify that average?
2. Suppose the design is $\operatorname{diag}(3,2)$ and the next feature is $(1/2,1/2)^\top$. Find the squared directional length and the new determinant without inverting the updated matrix.
3. Why does the one-round regret bound need confidence for the optimal arm as well as for the selected arm? Which arm appears in the sum of widths?
4. If $\lambda=1/4$ and the first selected feature has unit length, which step of the elliptical-potential proof fails? Does the determinant identity still hold?
5. Separate the probabilistic and deterministic parts of the regret proof. Where could you start if a simultaneous parameter error bound were supplied?

<details><summary>Check your answers</summary>

1. The average is $(\theta_s+\theta_m)/2$. Any two profiles with the same sports coordinate and different music coordinates give the same pure sports mean and different averages. Sports observations alone cannot distinguish them in general.
2. The squared length is $(1/2)^2/3+(1/2)^2/2=5/24$. The old determinant is $6$, so the updated determinant is $6(1+5/24)=29/4$.
3. Confidence bounds the optimal mean by its own UCB. Greedy selection transfers that comparison to the selected UCB. Confidence for the selected arm then bounds its UCB by its mean plus twice its own half-width. Only selected features enter the potential sum.
4. The first squared length is $1/\lambda=4$. The inequality $4\le2\log 5$ is false. The determinant identity still holds because $\lambda I$ is positive definite.
5. Self-normalized concentration is the probabilistic input. Given the parameter event, start from @eq-linucb-prediction. The arm comparison, the sum by Cauchy–Schwarz and the determinant argument then hold on every path in that event.

</details>

This note follows Lecture 10, pp. 1–26. Page 27 introduces the change in the next menu that leads into Lecture 11.

[Previous lecture](q-learning-to-dqn.md) · [All course notes](index.md) · [Next lecture](linear-mdps-and-policy-gradients.md) · [Schedule](../schedule.md)
