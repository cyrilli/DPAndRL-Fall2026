---
title: REINFORCE and PPO
subtitle: Lecture 13
sidebar: notes
body-classes: course-notes
toc: true
number-sections: true
lightbox: auto
---

A robot is learning to walk. Falling forward can earn a moment of high speed, even if the rest of the run goes badly. One decision can also change which situations the robot will encounter later. How much credit should each action receive? And if recording another run is expensive, what can we learn from the same run a second time?

[Lecture 11](linear-mdps-and-policy-gradients.md#policy-gradient) derived a gradient that gives every action the entire episode's return. We will first change the weight on each action without changing the **expected gradient**. Then we will change the policy while keeping the **data** fixed. The second question motivates **Proximal Policy Optimization (PPO)**. The distinction matters. A trajectory sampled by yesterday's policy generally has a different probability under today's policy.

## From a trajectory to a gradient {#trajectory-gradient}

There are $H$ decisions, no discount and no terminal payoff. Draw $X_1\sim\rho$. At stage $t$ draw $A_t\sim\pi_{\theta,t}(\cdot\mid X_t)$, receive $R_t=r_t(X_t,A_t)$ and draw $X_{t+1}$ from $\mathcal P_t(\cdot\mid X_t,A_t)$. The state and action sets are finite. The initial law, transitions and rewards are independent of $\theta$. Each feasible action has positive differentiable probability. Define

$$
G_t=\sum_{u=t}^H R_u,\qquad G_{H+1}=0,\qquad
J(\theta)=\mathbb E_{\pi_\theta}[G_1].
$$

The **actor** is the policy we want to improve. Its **score** for a sampled action is a derivative, $s_t=\nabla_\theta\log\pi_{\theta,t}(A_t\mid X_t)$. A positive weight on $s_t$ favors increasing that action's log probability locally. A shared parameter can influence many probabilities, so their joint update need not increase every positively weighted action's probability.

**Step 1. Differentiate the probability of a fixed path.** A feasible path $\tau=(x_1,a_1,\ldots,x_H,a_H,x_{H+1})$ has probability

$$
p_\theta(\tau)=\rho(x_1)\prod_{t=1}^H
\pi_{\theta,t}(a_t\mid x_t)\mathcal P_t(x_{t+1}\mid x_t,a_t).
$$

This factorization uses the chain rule of probability and the Markov property. The reward is specified by each state and action. Once the path is fixed, $G_1(\tau)$ is a number. The log turns products into sums. Only the policy terms have nonzero derivatives, so $\nabla_\theta\log p_\theta(\tau)=\sum_t s_t(\tau)$. Paths ruled out by the environment have probability zero for every candidate and can be omitted.

**Step 2. Average over paths.** Differentiate the finite sum, use $\nabla p=p\nabla\log p$ for $p>0$ and substitute the path score.

$$
\begin{aligned}
\nabla_\theta J
 &=\sum_\tau G_1(\tau)\nabla_\theta p_\theta(\tau)\\
 &=\sum_\tau p_\theta(\tau)G_1(\tau)\nabla_\theta\log p_\theta(\tau)\\
 &=\mathbb E_{\pi_\theta}\left[\sum_{t=1}^H s_tG_1\right].
\end{aligned}
$$

The state distribution can depend on $\theta$. Its dependence is already included through the probabilities of the preceding actions. This is why the formula works with sampled transitions even when we cannot write down the transition model.

## Which rewards can give credit to an action? {#return-to-go}

Imagine a walking robot that turns at stage $t$. The turn cannot affect a speed reward already recorded at stage $t-1$. Yet that reward and the current action can be correlated through the state. We need a conditional argument to remove past rewards.

### The conditional mean of a score {#zero-score}

Let $\mathcal H_t=(X_1,A_1,R_1,\ldots,X_t)$ be the information available **just before** drawing $A_t$. This includes $R_{t-1}$ and $X_t$, but neither $A_t$ nor $R_t$.

::: {#lem-zero-score}
## Conditional score identity

For every $t$, $\mathbb E_{\pi_\theta}[s_t\mid\mathcal H_t]=0$. Hence $\mathbb E_{\pi_\theta}[s_t B_t]=0$ for any bounded scalar $B_t$ determined by that history.
:::

::: {.proof}
**Average over the next draw.** With the history fixed, $X_t$ is known. The action follows the current policy. Therefore

$$
\begin{aligned}
\mathbb E[s_t\mid\mathcal H_t]
 &=\sum_a\pi_{\theta,t}(a\mid X_t)
      \nabla_\theta\log\pi_{\theta,t}(a\mid X_t)\\
 &=\sum_a\nabla_\theta\pi_{\theta,t}(a\mid X_t)\\
 &=\nabla_\theta\sum_a\pi_{\theta,t}(a\mid X_t)=\nabla_\theta 1=0 .
\end{aligned}
$$

The second line uses positive probabilities. The last uses a finite sum and normalization. Now condition once more. By the tower property and because $B_t$ is known at that time,

$$
\mathbb E[s_t B_t]=
\mathbb E\big[B_t\,\mathbb E[s_t\mid\mathcal H_t]\big]=0.
$$
:::

### Removing the past and implementing REINFORCE {#reinforce}

For each $t$ separately, split $G_1=\sum_{u<t}R_u+G_t$. The first sum is known given $\mathcal H_t$. Apply the lemma with that sum as $B_t$, then sum over $t$.

$$
\mathbb E[s_tG_1]=\mathbb E[s_tG_t],
\qquad
\nabla_\theta J=\mathbb E_{\pi_\theta}\left[\sum_{t=1}^H s_tG_t\right].
$$

$G_t$ is the **return-to-go**. It includes the reward from the current action. The removed terms have zero mean, but their realized values can be large.

**One REINFORCE update.** Collect $N$ independent episodes under a fixed $\theta$. Within each episode compute $G_t^{(i)}=R_t^{(i)}+G_{t+1}^{(i)}$ backward from zero. Form

$$
\widehat g=\frac{1}{N}\sum_{i=1}^N\sum_{t=1}^H
s_t^{(i)}G_t^{(i)},\qquad \theta_{\rm new}=\theta+\alpha\widehat g,\quad\alpha>0.
$$

Each episode sum has expectation $\nabla J$ by the identity above. Linearity gives the same expectation for the average. There is no independence assumption between steps of one episode. Evaluate scores at the sampling parameters, treat the weights as numbers and collect new episodes after the update. In the PPO example later we average over **rows**, which introduces a factor $1/H$.

### One episode can give two different answers {#two-decisions}

Use the two-decision example from slides 12–13. There are three actions at each visited state. At $\theta=0$ we sampled $a_1$ at $x_1$, then $a_2$ at $x_2$. Both rewards were $2$. For $-1<\theta<1$, the probabilities of those particular actions are

$$
p_1(\theta)=0.25(1+\theta),\qquad
p_2(\theta)=0.40(1-\theta/2).
$$

At each state the other two actions split the remaining probability equally. Evaluate $s_t=p_t'(0)/p_t(0)$ and compute returns from right to left in time.

| Stage | Score | $G_t$ | $s_tG_1$ | $s_tG_t$ |
|:--|--:|--:|--:|--:|
| 1 | $0.25/0.25=1$ | 4 | 4 | 4 |
| 2 | $-0.20/0.40=-0.5$ | 2 | $-2$ | $-1$ |
| Sum | | | **2** | **3** |

The difference is $s_2R_1=-1$ on this path. To check its mean, hold the history through $x_2$ fixed. Each other action has probability $0.30$ and derivative $0.10$, giving score $1/3$. Thus $0.40(-0.5)+2(0.30)(1/3)=0$. It would be wrong to give all three actions equal weight.

## Baselines, advantages and the critic {#baselines}

### Subtracting a state baseline {#baseline-proof}

Suppose a robot folds a shirt. A neat fold earns $1$, a wrinkled fold $0.5$ and no fold $0$. The grip is chosen at $t<H$. Random transitions can lead to different final configurations. Only the final configuration earns a reward. A wrinkled fold gives a positive return, yet may be disappointing in a state where the robot usually does better. We can compare the outcome to a prediction made before choosing the grip.

::: {#thm-state-baseline}
## A fixed state baseline preserves the expected gradient

Fix a bounded function $b_t(x)$ at each stage before collecting the batch. Then

$$
\nabla_\theta J=
\mathbb E_{\pi_\theta}\left[\sum_{t=1}^H s_t\big(G_t-b_t(X_t)\big)\right].
$$
:::

::: {.proof}
Given $\mathcal H_t$, the value $b_t(X_t)$ is known. The conditional score identity gives $\mathbb E[s_tb_t(X_t)]=0$ at each stage. Subtract these zero terms from the return-to-go formula and use linearity. The calculation only differentiates the log probability. If a baseline comes from a learned network, hold its output fixed in this calculation.
:::

The baseline may be inaccurate. Accuracy affects the variability of the estimate. The proof guarantees the mean and does not guarantee that every baseline reduces variance.

**Where could the proof fail?** For $b_t(X_t,A_t)$ the factor can vary over the action draw, so in general it cannot be taken outside the conditional expectation. As a one-step check, give both actions zero reward, choose action 1 with probability $\theta\in(0,1)$ and subtract a baseline of 1 only on that action. The true gradient is zero, but the estimator has mean $\theta(-1/\theta)+(1-\theta)0=-1$. Even a state prediction fitted to the same sampled actions and returns needs care. Freezing a critic from before collection avoids this dependence.

### Three different numbers for the same grip {#advantage}

Write $\pi=\pi_\theta$. Define $Q_t^\pi(x,a)$ by starting at $(t,x)$, taking $a$ and following $\pi$ thereafter. This definition also covers unreachable pairs. It gives the conditional mean $Q_t^\pi(x,a)=\mathbb E_\pi[G_t\mid X_t=x,A_t=a]$ on visited pairs. Because $s_t$ is fixed given $(X_t,A_t)$, the tower property gives

$$
\mathbb E_\pi[s_tG_t]=
\mathbb E_\pi[s_tQ_t^\pi(X_t,A_t)].
$$

The policy averages over its grip choices, so $V_t^\pi(x)=\sum_a\pi_t(a\mid x)Q_t^\pi(x,a)$. Define the **advantage** $A_t^\pi(x,a)=Q_t^\pi(x,a)-V_t^\pi(x)$. The superscript distinguishes this function from the random action $A_t$. At the current parameter, use $V_t^\pi$ as the state baseline with its value held fixed. It follows that

$$
\nabla_\theta J=
\mathbb E_\pi\left[\sum_t s_t A_t^\pi(X_t,A_t)\right].
$$

For grip $a$, the probabilities of a neat, wrinkled or missing fold are $0.5,0.4,0.1$. Thus $Q_t^\pi(x,a)=0.5(1)+0.4(0.5)+0.1(0)=0.70$. Suppose the policy chooses grips $b,a,c$ with probabilities $0.25,0.50,0.25$ and their conditional means are $0.60,0.70,1$. Then $V_t^\pi(x)=0.25(0.60)+0.50(0.70)+0.25(1)=0.75$.

A **critic** predicts returns. Suppose its prediction for this stage and state is an independently fitted scalar. Ten earlier visits yielded seven neat folds, two wrinkled folds and one failure. Minimizing a sum of squared deviations in that scalar gives the sample mean, $b_t(x)=(7+2\cdot0.5)/10=0.80$. A shared regression model need not reproduce that local mean.

| What we compare for grip $a$ | Calculation | Value |
|:--|:--|--:|
| One wrinkled fold against the critic | $G_t-b_t(x)$ | $-0.30$ |
| Mean over outcomes of the grip against that critic | $Q_t^\pi(x,a)-b_t(x)$ | $-0.10$ |
| Mean against the policy's true average | $A_t^\pi(x,a)$ | $-0.05$ |

At a fixed $(x,a)$ the second and third rows differ by $V_t^\pi(x)-b_t(x)$. This difference is the same for all grips at $x$. Multiplication by the score followed by the policy average cancels it. This explains how a weight can be biased for the **advantage of one action** and still give an unbiased **policy gradient**.

### What changes with a one-step TD error? {#td-advantage}

Take a critic $V_{w,t}$ fixed before the sample with $V_{w,H+1}=0$. We can either wait for $G_t$ or bootstrap after one transition using

$$
\delta_t(w)=R_t+V_{w,t+1}(X_{t+1})-V_{w,t}(X_t).
$$

With the true values, the conditional mean of $R_t+V^\pi_{t+1}(X_{t+1})$ is $Q_t^\pi(x,a)$ by Bellman evaluation. Subtracting $V_t^\pi(x)$ gives the true advantage. To see the consequence of approximation, write $e_t(x)=V_{w,t}(x)-V_t^\pi(x)$. Substitution and conditional expectation give

$$
\begin{aligned}
\mathbb E_\pi[\delta_t(w)\mid x,a]
 &=A_t^\pi(x,a)-e_t(x)\\
 &\quad+\sum_{x'}\mathcal P_t(x'\mid x,a)e_{t+1}(x').
\end{aligned}
$$

Here and below, conditioning on $x,a$ means fixing $(X_t,A_t)=(x,a)$. The current-state error cancels in the expected gradient as above. The average successor error can depend on the chosen action, so it can bias that gradient. At the final decision the successor error is zero. The PPO loop below uses complete returns and a frozen baseline.

## What changes when the policy changes? {#performance-difference}

Collecting data can be much more expensive than taking a gradient step. Suppose one batch came from $\pi_{\rm old}=\pi_{\theta_{\rm old}}$ and we want to evaluate a candidate $\pi_\theta$ after an update. We begin with **population quantities**. Both policies face the same environment and initial distribution. Write $V_t^{\rm old},Q_t^{\rm old},A_t^{\rm old}$ for the true functions of the rollout policy. Throughout this argument the old policy stays fixed.

::: {#thm-performance-difference}
## Performance difference for a finite horizon

When $V_{H+1}^{\rm old}=0$,

$$
J(\theta)-J(\theta_{\rm old})=
\mathbb E_{\pi_\theta}\left[\sum_{t=1}^H
 A_t^{\rm old}(X_t,A_t)\right].
$$

The candidate generates the visits and actions. The old policy supplies the advantage function.
:::

::: {.proof}
**1. Fix the present state and action.** Evaluate the old TD error $\delta_t^{\rm old}=R_t+V_{t+1}^{\rm old}(X_{t+1})-V_t^{\rm old}(X_t)$ on a candidate trajectory. Given the same input $(x,a)$, both policies see the same law for this transition. Thus

$$
\begin{aligned}
\mathbb E_{\pi_\theta}[\delta_t^{\rm old}\mid x,a]
 &=r_t(x,a)+\sum_{x'}\mathcal P_t(x'\mid x,a)V_{t+1}^{\rm old}(x')\\
 &\quad-V_t^{\rm old}(x)\\
 &=Q_t^{\rm old}(x,a)-V_t^{\rm old}(x)\\
 &=A_t^{\rm old}(x,a).
\end{aligned}
$$

The second equality uses the old Bellman equation. Only the first transition was sampled. All subsequent value in this calculation comes from the old policy.

**2. Sum along one path.** The continuation added at one step is subtracted at the next, even if the candidate chooses very different actions.

$$
\begin{aligned}
\sum_t \delta_t^{\rm old}
 &=\sum_t R_t+V_{H+1}^{\rm old}(X_{H+1})-V_1^{\rm old}(X_1)\\
 &=G_1-V_1^{\rm old}(X_1).
\end{aligned}
$$

**3. Average over candidate paths.** By step 1 and the tower property, the expected left side is the expected sum of old advantages. On the right, $\mathbb E_{\pi_\theta}G_1=J(\theta)$. Both policies start from $\rho$, so $\mathbb E_{\pi_\theta}V_1^{\rm old}(X_1)=\sum_x\rho(x)V_1^{\rm old}(x)=J(\theta_{\rm old})$. Combining these facts proves the result.
:::

A quick check is $\theta=\theta_{\rm old}$. At every visited state, the average of $A_t^{\rm old}$ over old actions is zero by the definition of $V_t^{\rm old}$. The right side vanishes as it should.

## From the identity to a surrogate {#surrogate}

### Change the state weights {#state-distribution}

Let $d_t^\pi(x)=\Pr_\pi(X_t=x)$. Write $m_t(x,\theta)=\sum_a\pi_{\theta,t}(a\mid x)A_t^{\rm old}(x,a)$. Conditioning first on the state gives

$$
\begin{aligned}
J(\theta)-J(\theta_{\rm old})
 &=\sum_{t,x}d_t^{\pi_\theta}(x)m_t(x,\theta),\\
L_{\rm old}(\theta)
 &:=\sum_{t,x}d_t^{\pi_{\rm old}}(x)m_t(x,\theta).
\end{aligned}
$$

The first line is exact. The second defines a **surrogate**, a simpler objective computed with the old frequencies of states. The two lines generally differ away from the rollout policy.

In the [two-decision example](#two-decisions), suppose every episode starts at $x_1$, $a_1$ leads to $x_2$ with certainty and both other actions lead elsewhere. Only the first decision controls whether the second decision occurs at $x_2$. At $\theta=0$ the probability of reaching $x_2$ is $0.25$. At $\theta=0.30$ it is $0.25(1+0.30)=0.325$. Changing the action probabilities **given** $x_2$ cannot change how often the visit happened. This is the state-distribution approximation on slides 26–27. With the same environment and positive probabilities for every feasible action, both policies can reach the same states. Their probabilities of reaching them can differ.

### Reweight the action at a fixed state {#action-ratio}

The inner average still uses candidate actions. For an old probability positive on the candidate's support, define the **probability ratio**

$$
\eta_t(\theta;x,a)=\frac{\pi_{\theta,t}(a\mid x)}{\pi_{{\rm old},t}(a\mid x)} .
$$

At fixed $t,x$, multiply and divide by the old probability in each term. For any real-valued function $f$ of the action,

$$
\begin{aligned}
\sum_a\pi_{\theta,t}(a\mid x)f(a)
 &=\sum_a\pi_{{\rm old},t}(a\mid x)\eta_t(\theta;x,a)f(a)\\
 &=\mathbb E_{a\sim\pi_{{\rm old},t}(\cdot\mid x)}[\eta_t(\theta;x,a)f(a)].
\end{aligned}
$$

This change of action distribution by **importance sampling** is exact. At $x_2$, moving from $\theta=0$ to $0.30$ changes the sampled action's probability from $0.40$ to $0.34$, so its ratio is $0.85$. The other ratios are $0.33/0.30=1.10$. Their old-probability weighted average is $0.40(0.85)+2(0.30)(1.10)=1$. In general this follows by setting $f=1$. Reweighting redistributes the available probability mass at this state and leaves its total unchanged.

For the sampled pair $(x_2,a_2)$, the old joint probability is $0.25(0.40)=0.10$. Applying only the action ratio gives $0.10(0.85)=0.085$. The candidate's actual joint probability is $0.325(0.34)=0.1105$. The missing change is in the probability of **visiting** $x_2$.

Now set $f(a)=A_t^{\rm old}(x,a)$ and average over the old states. Suppressing the sampled inputs in $\eta_t$ gives

$$
L_{\rm old}(\theta)
=\mathbb E_{\pi_{\rm old}}\left[
 \sum_t\eta_t(\theta) A_t^{\rm old}(X_t,A_t)\right].
$$

Only one action ratio appears at each stage. The expression evaluates the surrogate with old trajectories. Reconstructing the candidate's entire path distribution would be a different calculation.

### Why the first gradient agrees {#local-gradient}

At the rollout policy $L_{\rm old}(\theta_{\rm old})=0$. Differentiate with the old distribution and its true advantages held fixed. Since $\nabla_\theta\eta_t=\eta_t\nabla_\theta\log\pi_{\theta,t}(A_t\mid X_t)$ and every ratio equals 1 at $\theta_{\rm old}$,

$$
\begin{aligned}
\nabla_\theta L_{\rm old}(\theta_{\rm old})
 &=\mathbb E_{\pi_{\rm old}}\left[\sum_t s_t^{\rm old}A_t^{\rm old}(X_t,A_t)\right]\\
 &=\nabla_\theta J(\theta_{\rm old}).
\end{aligned}
$$

Here $s_t^{\rm old}$ is the score evaluated at the old parameter. The last line is the [advantage form of the gradient](#advantage). Agreement of the initial gradient leaves open how accurate the objective will be after several steps.

### From true advantages to stored numbers {#batch-objective}

A batch of $N$ episodes gives $NH$ rows indexed by episode $i$ and time $t$. At collection, store the old log probability $l_{it}^{\rm old}$ of the action taken and a weight $\widehat A_{it}=G_t^{(i)}-b_t(x_t^{(i)})$. At each candidate, recompute the ratio as $\exp(\log \pi_{\theta,t}(a_t^{(i)}\mid x_t^{(i)})-l_{it}^{\rm old})$. Before clipping, the row average is

$$
\widehat L_{\rm ratio}(\theta)
 =\frac{1}{NH}\sum_{i,t}\eta_{it}(\theta)\widehat A_{it}.
$$

**Why is an imperfect baseline usable here?** Fix the candidate and baseline before sampling. Given $x,a$ in the old data, the mean stored weight is $A_t^{\rm old}(x,a)+V_t^{\rm old}(x)-b_t(x)$. Average the last two terms times the ratio over old actions. The ratio has mean one at that state, so these terms survive as a constant in $\theta$. This gives

$$
\begin{aligned}
\mathbb E_{\rm old}\widehat L_{\rm ratio}(\theta)
 &=\frac{1}{H}L_{\rm old}(\theta)\\
 &\quad+\frac{1}{H}\sum_{t,x}d_t^{\pi_{\rm old}}(x)
 \big[V_t^{\rm old}(x)-b_t(x)\big].
\end{aligned}
$$

The factor $1/H$ comes from averaging all rows instead of summing within each episode. This calculation concerns the unclipped objective for a fixed candidate. It does not justify treating a policy selected using this batch as independent of the same data. Clipping also changes the argument because the chosen branch depends on the sign of the weight.

## PPO-Clip and the sign of the advantage {#clipping}

The old state weights can become inaccurate after repeated policy updates. PPO-Clip removes the incentive for **additional** change in a sample's favorable direction once its ratio goes far enough. To see why the direction matters, take $\epsilon=0.2$ and a positive weight of 2. At $\eta=1.4$ the raw term is $2.8$. Capping it at $2.4$ removes extra gain. At $\eta=0.5$ the raw term is 1. Raising it to $1.6$ would conceal part of a loss and make the term flat where we still want a correction.

Write $c(\eta)=\min\{1+\epsilon,\max\{1-\epsilon,\eta\}\}$, where $0<\epsilon<1$. For one fixed sampled weight $A$ (possibly negative), PPO takes the smaller product

$$
\ell(\eta,A)=\min\{\eta A,c(\eta)A\}.
$$

**Derive the branches.** For $A>0$, taking the smaller product selects the smaller ratio. The lower cap is irrelevant because the raw ratio is smaller there. For $A<0$, multiplication reverses order. The smaller product uses the larger ratio, making the upper cap irrelevant. Thus

$$
\ell(\eta,A)=
\begin{cases}
 A\min\{\eta,1+\epsilon\} & A>0,\\
 A\max\{\eta,1-\epsilon\} & A<0,\\
 0 & A=0 .
\end{cases}
$$

![For a positive advantage the objective flattens above the upper edge. For a negative advantage it flattens below the lower edge. Dashed lines show the discarded part of the raw product.](../assets/notes/ppo-clip-branches.svg){fig-alt="Two graphs of PPO's sample objective. A positive weight gives an increasing line up to ratio 1.2, then a plateau. A negative weight gives a plateau up to 0.8, then a decreasing line."}

Away from the bends the slope with respect to $\eta$ is $A$ on the sloping segment and zero on the plateau. At the bend the ordinary derivative does not exist when $A\ne0$. Inside the interval both arguments of the minimum agree throughout a neighborhood, so there is no kink there.

| Ratio | Weight | Raw | Clipped product | Minimum | Slope in $\eta$ |
|--:|--:|--:|--:|--:|--:|
| 1.4 | $+2$ | 2.8 | 2.4 | 2.4 | 0 |
| 1.4 | $-2$ | $-2.8$ | $-2.4$ | $-2.8$ | $-2$ |
| 0.7 | $+3$ | 2.1 | 2.4 | 2.1 | 3 |
| 0.7 | $-3$ | $-2.1$ | $-2.4$ | $-2.4$ | 0 |

To obtain an actor gradient, multiply the slope by $\nabla_\theta\eta$. At the start of a batch all ratios equal 1. For the same stored weights the clipped and unclipped sample gradients agree there. Writing $s_{it}^{\rm old}$ for the old score in row $(i,t)$ gives

$$
\left.\nabla_\theta \widehat L^{\rm clip}_{\mathcal B}(\theta)
\right|_{\theta=\theta_{\rm old}}
=\frac{1}{NH}\sum_{i,t}s_{it}^{\rm old}\widehat A_{it}.
$$

When each weight is the return-to-go minus a frozen state baseline, this row average equals the baseline REINFORCE estimate divided by $H$.


**A baseline check after clipping.** Consider one state, two actions, a zero reward for either action and just one decision. The old policy has probabilities $(0.5,0.5)$. With baseline 1 both weights are $-1$. The unclipped mean over old actions is always $-1$, since the old mean of the ratio is 1. At candidate probabilities $(0.7,0.3)$, the ratios are $1.4$ and $0.6$. With $\epsilon=0.2$ the clipped mean is $(-1.4-0.8)/2=-1.1$, whereas it was $-1$ at the old policy. With baseline zero both weights would vanish for every candidate. Consequently changing a baseline can affect the clipped objective by more than a constant, even with exact expectations.

## Reusing one batch for several updates {#ppo-loop}

### What stays fixed? {#frozen-batch}

**Collect once.** Snapshot the policy and critic as $\theta_{\rm old},w_{\rm old}$. Collect $N$ complete episodes. Compute returns backward **within each episode** before shuffling. At each row store the inputs and three quantities.

| Fixed until the batch is retired | How it is used |
|:--|:--|
| Old log probability of the observed action | Denominator of every ratio, in log form |
| Target $y_{it}=G_t^{(i)}$ | Regression target for the critic |
| Weight $\widehat A_{it}=y_{it}-V_{w_{\rm old},t}(x_t^{(i)})$ | Coefficient in the actor objective |

**Optimize repeatedly.** One **epoch** visits the rows once in shuffled minibatches. For a minibatch $\mathcal B$ of $m$ rows, recompute the candidate ratios and current critic predictions, and form

$$
\begin{aligned}
\widehat L^{\rm clip}_{\mathcal B}(\theta)
  &=\frac{1}{m}\sum_{(i,t)\in\mathcal B}\ell(\eta_{it}(\theta),\widehat A_{it}),\\
L_V(w;\mathcal B)
  &=\frac{1}{2m}\sum_{(i,t)\in\mathcal B}
      (V_{w,t}(x_t^{(i)})-y_{it})^2 .
\end{aligned}
$$

Take an **ascent** step $\theta\leftarrow\theta+\alpha\nabla_\theta\widehat L^{\rm clip}_{\mathcal B}$ and a **descent** step $w\leftarrow w-\beta\nabla_w L_V$ with positive step sizes. The parameters are separate here. A minimization routine should use the negative actor objective. No gradients flow through the three stored quantities. At an exact bend in a row objective, choose one of the two one-sided slopes for that row, for example zero.

**Collect again.** Repeat the minibatch procedure for $K$ epochs. Then discard the batch and snapshot the updated models for a new collection. For $N=2$, $H=3$ there are six rows. Minibatches of size two give three steps per epoch. Two epochs mean six actor and six critic steps from one collection.

### Two steps by hand {#two-updates}

Return to the [episode with two rewards of 2](#two-decisions). The old actor has $\theta_{\rm old}=0$, and the critic has two independent predictions $w^{(0)}=(2,4)$. Use the two rows together for each of two epochs, with $\epsilon=0.2$, $\alpha=0.2$ and $\beta=1$.

| Stage | Old probability | Old value | Return $y_t$ | Stored $\widehat A_t$ |
|:--|--:|--:|--:|--:|
| 1 | 0.25 | 2 | 4 | $+2$ |
| 2 | 0.40 | 4 | 2 | $-2$ |

The second return is positive but falls short of its prediction. Divide each candidate probability by its corresponding old probability to obtain $\eta_1=1+\theta$ and $\eta_2=1-\theta/2$. Substituting the two signs into the clipped mean gives

$$
\widehat L^{\rm clip}(\theta)=
\min\{1+\theta,1.2\}-\max\{1-\theta/2,0.8\}.
$$

The factors $+2$ and $-2$ combined with the average $1/2$.

**Epoch 1.** At $\theta^{(0)}=0$ both rows are on their sloping segments. Near zero the objective is $(1+\theta)-(1-\theta/2)=1.5\theta$. The first update gives $\theta^{(1)}=0+0.2(1.5)=0.30$. The ratios become $1.30$ and $0.85$.

**Epoch 2.** At $\theta^{(1)}=0.30$ the first minimum is locally the constant $1.2$, while the second maximum still selects $1-\theta/2$. The derivative is $0-(-1/2)=0.5$. Thus $\theta^{(2)}=0.30+0.2(0.5)=0.40$. The ratios become $1.40$ and $0.80$. The derivatives were evaluated at $0$ and $0.30$. The second update lands on a bend at $0.40$ without taking a derivative there.

**Critic in both epochs.** Here $y=(4,2)$, so $L_V=\big((w_1-4)^2+(w_2-2)^2\big)/4$. The chain rule gives $\nabla_w L_V=(w-y)/2$. With $\beta=1$, each update averages the current prediction with the target. The actor still uses the stored weights.

| After epoch | $\theta$ | Ratios | Critic | Stored weights |
|:--|--:|:--|:--|:--|
| 0 | 0 | $(1,1)$ | $(2,4)$ | $(2,-2)$ |
| 1 | 0.30 | $(1.30,0.85)$ | $(3,3)$ | $(2,-2)$ |
| 2 | 0.40 | $(1.40,0.80)$ | $(3.5,2.5)$ | $(2,-2)$ |

The first row contributes zero to the second gradient. The second row still changes the shared parameter, moving the first ratio even farther above $1.2$. PPO-Clip changes an objective. It neither projects ratios into an interval nor guarantees a bound on the KL divergence or an increase in the true return. KL divergence measures a discrepancy between the full action distributions. The HalfCheetah-v1 comparison on slide 50 shows a higher final return for PPO-Clip than for vanilla policy gradient with an adaptive step size. This empirical comparison cannot establish monotone improvement.

### Diagnose a mistaken second update {#diagnose-refresh}

Consider the first action before epoch 2. Its probability has reached $0.325$ and the critic now predicts $3$. What if a program overwrites the saved probability and recomputes the weight with the updated critic? Treat the overwritten numbers as constants during this step.

<details>
<summary>Trace the two changes</summary>

With the original data the ratio is $0.325/0.25=1.30$ and the weight is $4-2=2$. The positive row is flat. Replacing the denominator by $0.325$ makes the ratio 1 and restores a nonzero slope. Replacing the predicted value by 3 changes the weight to $4-3=1$. The target remains 4. Neither change follows from collecting new data. The first update has changed the policy and critic, but the batch still came from the old pair.

</details>

## Check your understanding {#review}

1. Given $\mathcal H_t$, which of $R_{t-1}$, $R_t$ and $b_t(X_t)$ can be factored out of a conditional expectation in general?
2. At a fixed state the action ratios have old-policy mean one. Why can the new probability of visiting that state still be different?
3. At ratio $1.3$ and $\epsilon=0.2$, compare the gradients in the ratio for weights $+1$ and $-1$. Can a sample with zero gradient still change probability?
4. Which step in the performance difference argument would change if policies had different initial state distributions?

<details>
<summary>Check your answers</summary>

1. $R_{t-1}$ and a fixed state baseline are known before the draw. $R_t$ generally depends on the action and the environment's response.
2. Earlier actions control visits. The ratio used at this state only redistributes action probabilities conditional on having reached it.
3. The slopes are 0 and $-1$ respectively. Another row can move the shared parameters, as happened in the second epoch.
4. The cancellation is pathwise and still works. The last expectation of $V_1^{\rm old}(X_1)$ would use the candidate's initial law and need not equal the old performance.

</details>

This chapter covers Lecture 13, slides 1–50. It uses complete episodes, separate actor and critic parameters and fixed batch weights. The optional material on other estimators and objectives is unnecessary for these derivations.

[Previous lecture on linear MDPs and policy gradients](linear-mdps-and-policy-gradients.md) · [All course notes](index.md) · [Schedule](../schedule.md)
