---
title: "Learning from experience: MC, TD, and Q-learning"
subtitle: Lecture 8
sidebar: notes
body-classes: course-notes
toc: true
number-sections: true
---

You observe a move from A to B and receive reward $1$. Your current estimate of the remaining return at B is $4$. The next move ends the episode with reward $3$. With discount $\gamma=0.9$, should the update at A use $1+0.9(4)$ or $1+0.9(3)$? The two numbers use different information, available at different times.

This note follows that distinction from **prediction**, where we evaluate a given policy, to **control**, where we also decide how to act. For each update, identify the quantity being estimated, the number used as a target, and the entry that changes. To analyze the update, ask what its target would average to over fresh experience.

## What information does the learner have? {#setting}

The [previous note](function-approximation-and-lsvi.md) replaced a large value table by a function with shared parameters. Here we change a different part of the problem. We return to small tables and remove access to the reward and transition model.

| Access | What can we do at $(x,a)$? |
|:--|:--|
| Known model | Compute the expected reward and average over possible successors. |
| Generative simulator | Request a fresh reward and successor at any feasible pair, including pairs far from the current trajectory. |
| Online interaction | Choose an action at the **current** state. The resulting successor determines where we can act next. |
| Offline dataset | Read previously collected transitions. The dataset is fixed, so a missing action cannot be tried on demand. |

A simulator that only lets us step along a trajectory offers less access than a generative simulator. The distinction between **model-based** and **model-free** learning concerns what we do with the data. We can estimate a model and plan with it, or use samples directly to update values or a policy. Either approach can start with recorded or newly collected data.

### The discounted model and reward timing

Assume a finite observed state space $\mathcal X$, with a finite nonempty action set $\mathcal A(x)$ at every nonterminal state. At time $t$, the agent observes $X_t$, chooses $A_t$, and receives the pair $(R_t,X_{t+1})$. Given the current state and action, the joint law of this pair is independent of the earlier history and the same at every time. Its mean reward and transition probabilities are

$$
\begin{aligned}
r(x,a)&=\mathbb E[R_t\mid X_t=x,A_t=a],\\
\mathcal P(x'\mid x,a)&=\Pr(X_{t+1}=x'\mid X_t=x,A_t=a).
\end{aligned}
$$

The learner sees realizations $(x,a,r,x')$. The number $r$ in a row is a sample of the reward, while $r(x,a)$ is its unknown mean. The reward and successor can be correlated. Expressions conditional on visiting a state or pair refer to events of positive probability. The model itself also specifies what would happen if we started at any feasible pair.

Assume $|R_t|\le R_{\max}$ and $0\le\gamma<1$ unless stated otherwise. In an episode let $T$ be the last action time and $\dagger$ the terminal state $X_{T+1}$. The last transition carries the final reward **once**. There is no separate terminal payoff. With $G_{T+1}=0$, splitting off the first reward gives

$$
G_t=\sum_{j=t}^{T}\gamma^{j-t}R_j
=R_t+\gamma G_{t+1}.
$$

Thus $G_T=R_T$, even when $R_T\ne 0$. The time $T$ can differ across episodes. In a continuing problem the sum runs to infinity. In both cases the triangle inequality and the geometric series give

$$
|G_t|\le \sum_{j=0}^{\infty}\gamma^j R_{\max}
=\frac{R_{\max}}{1-\gamma}.
$$

A stationary Markov policy $\pi$ chooses $A_t$ from $\pi(\cdot\mid X_t)$. Its **state value** $V^\pi(x)$ is the expected return starting at $x$ and following $\pi$. Its **action value** $Q^\pi(x,a)$ is the expected return starting at $x$, taking $a$ first and then following $\pi$. Forcing the first action defines $Q^\pi(x,a)$ even when $\pi(a\mid x)=0$. The value and stored continuation at a terminal state are zero.

At a visit to $x$ under $\pi$, the law of the remaining trajectory depends only on $x$. This follows by applying the same policy and the same Markov transition rule at every future step. Hence $\mathbb E_\pi[G_t\mid X_t=x]=V^\pi(x)$. The return changes with the observed trajectory. Its conditional mean has no stage index because the model and policy are stationary and there is no fixed deadline.

## Monte Carlo prediction and repeated visits {#mc-visits}

**Monte Carlo (MC) prediction** estimates a value by averaging complete observed returns under a fixed policy. We can use visits inside episodes that begin elsewhere. We do not need to reset the environment at the queried state.

For the opening episode, write each observed reward above the arrow.

$$
\mathrm A \xrightarrow{1} \mathrm B \xrightarrow{3} \dagger .
$$

Compute returns backward. At B, $G_2=3+0.9(0)=3$. At A, $G_1=1+0.9(3)=3.7$. If a second episode follows the same states with rewards $0,1$, its returns at A and B are $0.9$ and $1$. Pooling by starting state gives $\widehat V(\mathrm A)=(3.7+0.9)/2=2.3$ and $\widehat V(\mathrm B)=(3+1)/2=2$. A hat denotes a stored estimate.

### Which returns enter the average?

Start a separate comparison with the following two episodes, still with $\gamma=0.9$. The second episode visits A twice.

$$
\begin{aligned}
1.\quad &\mathrm A \xrightarrow{1}\mathrm B \xrightarrow{3}\dagger\\
2.\quad &\mathrm A \xrightarrow{1}\mathrm B \xrightarrow{2}\mathrm A \xrightarrow{3}\dagger
\end{aligned}
$$

In episode 2 the final A has return $3$, B has return $2+0.9(3)=4.7$, and the first A has return $1+0.9(4.7)=5.23$. The two A visits have different amounts of the trajectory left.

| Estimate at A | Episode 1 | Episode 2 | Pooled estimate |
|:--|:--|:--|:--|
| First-visit MC | $3.7$ | $5.23$ | $(3.7+5.23)/2=4.465$ |
| Every-visit MC | $3.7$ | $5.23,3$ | $(3.7+5.23+3)/3\approx3.977$ |

**First-visit** uses the earliest occurrence of each state in each episode. Computing returns backward does not reverse the meaning of “first.” **Every-visit** gives each occurrence equal weight. Averaging within episodes and then giving each episode equal weight would change those weights. An episode missing A contributes to neither the numerator nor the denominator.

### Keeping a running average {#incremental-mean}

Write $G^{(n)}(x)$ for the $n$-th return accepted for $x$ by the chosen rule. The count $n$ is specific to $x$. For $n\ge2$, separate the most recent observation and use the definition of the previous mean.

$$
\begin{aligned}
\widehat V_n(x)
&=\frac1n\sum_{i=1}^n G^{(i)}(x)\\
&=\frac{(n-1)\widehat V_{n-1}(x)+G^{(n)}(x)}{n}\\
&=\widehat V_{n-1}(x)+
\frac1n\big[G^{(n)}(x)-\widehat V_{n-1}(x)\big].
\end{aligned}
$$

Initialize a finite table and counts $N(x)=0$ once. For each episode, follow $\pi$ to termination, compute returns backward, then select visits using the chosen rule. For each accepted visit, increment $N(x)$ and update with step $1/N(x)$. The first step is $1$, so the first return replaces the initialization. Keep the counts and table between episodes.

More generally, a **target** $y$ is the number toward which the update moves a stored number $u$.

$$
u_{\rm new}=u+\alpha(y-u)=(1-\alpha)u+\alpha y,\qquad 0<\alpha\le1.
$$

A fixed $\alpha$ weights recent observations more heavily when $0<\alpha<1$. Repeated substitution gives the latest target weight $\alpha$, the preceding one $\alpha(1-\alpha)$, and the initial value weight $(1-\alpha)^n$ after $n$ updates. For $\alpha=1$ only the latest target remains. The sample-mean proof below uses $1/N(x)$.

## Why both MC averages converge {#mc-convergence}

The independent units in this argument are **episodes**. For example, on a path $\mathrm A\xrightarrow{1}\mathrm A\xrightarrow{2}\dagger$, the returns are $2.8$ and $2$ at $\gamma=0.9$. The same final reward appears in both. If that reward varies across runs, it can move both returns together.

::: {#thm-mc-averages}
## First-visit and every-visit prediction

Collect independent, identically distributed episodes from the same reset distribution under a fixed stationary policy $\pi$. In the bounded discounted model above, assume $\mathbb E[T]<\infty$ and a positive probability of visiting the nonterminal state $x$ in an episode. As the number of episodes tends to infinity, both sample-mean estimators at $x$ converge to $V^\pi(x)$ with probability one.
:::

We use the **strong law of large numbers** as a given theorem. For independent identically distributed $Z_k$ with $\mathbb E|Z_1|<\infty$, the sample average $K^{-1}\sum_{k=1}^K Z_k$ tends to $\mathbb E[Z_1]$ with probability one.

### The mean at a reached visit

In one episode let $C$ count visits to $x$ and let $\tau_j$ be the time of the $j$-th visit, set to infinity if absent. For $j\ge1$ write $p_j=\Pr(C\ge j)$. Define $U_j=G_{\tau_j}$ if this visit occurs and $U_j=0$ otherwise.

The event $\{\tau_j=t\}$ is determined by the history through $X_t$, before the action at time $t$. On that event $X_t=x$. Given this history, the Markov property and the fixed policy give conditional mean $V^\pi(x)$ for the future return. Partitioning by the time of the visit and applying total expectation gives

$$
\begin{aligned}
\mathbb E[U_j]
&=\sum_{t:\,\Pr(\tau_j=t)>0}
   \Pr(\tau_j=t)\,\mathbb E[G_t\mid\tau_j=t]\\
&=\sum_{t\ge1}\Pr(\tau_j=t)V^\pi(x)
=p_j V^\pi(x).
\end{aligned}
$$

The missing visit contributes zero. Each return is bounded, so the probability-weighted sum is absolutely convergent. In particular $\mathbb E[G_{\tau_j}\mid C\ge j]=V^\pi(x)$ when $p_j>0$. Conditioning on **exactly** $j$ visits would also reveal that the trajectory never returns to $x$ afterward. That information can change the mean.

### First visit

Let $I_k$ indicate that episode $k$ hits $x$. The indicators are independent and identically distributed across episodes and have mean $p_1>0$. By the strong law, the fraction of hits among the first $N$ episodes tends to $p_1$. In particular, the number of kept episodes tends to infinity with probability one.

Let $F_k$ be the return from the first visit in the $k$-th **kept** episode. Why are these selected returns independent? Fix any possible indices of the first $K$ kept episodes. This specifies a hit or miss for each episode through the last of those indices. Each condition concerns only its own independent episode. Thus the joint conditional law of the $K$ returns factors into $K$ copies of the first-return law given a hit. This product is the same for every possible index list, so averaging over the lists gives the same product. The $F_k$ are therefore independent and identically distributed.

Each $F_k$ is bounded by $R_{\max}/(1-\gamma)$ in absolute value. By the reached-visit calculation with $j=1$, its mean is $V^\pi(x)$. A second application of the strong law gives

$$
\widehat V_{\mathrm{first},K}(x)
=\frac1K\sum_{k=1}^K F_k
\longrightarrow V^\pi(x).
$$

### Every visit

Now let $K$ count **all** episodes. Let $C_k$ be the visit count and $S_k$ the sum of all returns starting from $x$ in episode $k$. Both are zero in an episode missing $x$. For instance, the two episodes $\mathrm A\xrightarrow{1}\mathrm A\xrightarrow{2}\dagger$ and $\mathrm A\xrightarrow{3}\dagger$ give $(C_1,S_1)=(2,4.8)$ and $(C_2,S_2)=(1,3)$ at A. Their pooled estimate is $(4.8+3)/(2+1)=2.6$.

The pairs $(S_k,C_k)$ are independent across episodes. Within an episode the two components can depend on each other. To verify integrability, use $C_k\le T_k$, where $T_k$ is the length of episode $k$, and the return bound.

$$
\begin{aligned}
0<p_1&\le \mathbb E[C_1]\le\mathbb E[T_1]<\infty,\\
\mathbb E[|S_1|]&\le \frac{R_{\max}}{1-\gamma}\mathbb E[C_1]<\infty.
\end{aligned}
$$

Applying the strong law separately to the two episode averages and dividing by the positive limit gives

$$
\widehat V_{\mathrm{every},K}(x)
=\frac{K^{-1}\sum_{k=1}^K S_k}{K^{-1}\sum_{k=1}^K C_k}
\longrightarrow \frac{\mathbb E[S_1]}{\mathbb E[C_1]}.
$$

To identify this ratio, return to a single episode. Each reached visit adds one to the count and its return to the sum. Thus $C=\sum_{j\ge1}\mathbf 1\{C\ge j\}$ and $S=\sum_{j\ge1}U_j$. The count terms are nonnegative. The sum of absolute return contributions is at most $C R_{\max}/(1-\gamma)$, which has finite expectation. These two facts justify interchanging expectation and summation for the count and the return sum respectively. Consequently

$$
\begin{aligned}
\mathbb E[C]&=\sum_{j\ge1}p_j,\\
\mathbb E[S]&=\sum_{j\ge1}\mathbb E[U_j]
=\sum_{j\ge1}p_jV^\pi(x)
=V^\pi(x)\mathbb E[C].
\end{aligned}
$$

Substitution gives the second limit in @thm-mc-averages. This proof establishes an almost-sure limit. It gives no general finite-sample unbiasedness claim for the every-visit ratio.

MC can use every reward after a visit, but it must wait for them. In a continuing task the wait may never end. The next method needs just one transition.

## Learning after one transition with TD(0) {#td-update}

For a fixed policy, the [Bellman equation](bellman-operators.md#operators) expresses the value as

$$
V^\pi(x)=\mathbb E_\pi[R_t+\gamma V^\pi(X_{t+1})\mid X_t=x].
$$

The complete return uses $G_{t+1}$ after the current reward. One-step **temporal-difference learning**, or TD(0), substitutes the current prediction $\widehat V(X_{t+1})$ for that unobserved continuation. Using an existing estimate inside a new target is called **bootstrapping**.

$$
\begin{aligned}
Y_t&=R_t+\gamma\widehat V(X_{t+1}),\\
\delta_t&=Y_t-\widehat V(X_t),\\
\widehat V(X_t)&\leftarrow\widehat V(X_t)+\alpha\delta_t.
\end{aligned}
$$ {#eq-td-zero}

Follow $\pi$, observe a transition, and evaluate the whole right-hand side using the table **before** the update. Change only the departing state's entry. Even on a self-loop both occurrences of that state use its old value. Continue at the successor, or reset after a terminal transition. Keep $\widehat V(\dagger)=0$ and retain the learned table across episodes.

### A forward pass and a second visit

Use $\mathrm A\xrightarrow{1}\mathrm B\xrightarrow{3}\dagger$, $\gamma=0.9$, $\alpha=0.5$ and initial estimates $(\widehat V(\mathrm A),\widehat V(\mathrm B))=(2,4)$.

1. At B, reward $1$ has been observed and the next reward is still unknown. The target for A is $1+0.9(4)=4.6$. The error is $4.6-2=2.6$, so A changes to $2+0.5(2.6)=3.3$.
2. At termination the target for B is $3+0.9(0)=3$. B changes to $4+0.5(3-4)=3.5$. This does not retroactively alter the update at A.

For comparison, restart MC from the original table. It waits until termination and uses the actual continuation return $3$ at B.

| Method | Target for A | New A | New B |
|:--|:--|:--|:--|
| MC | $1+0.9(3)=3.7$ | $2+0.5(3.7-2)=2.85$ | $3.5$ |
| TD(0) | $1+0.9(4)=4.6$ | $2+0.5(4.6-2)=3.3$ | $3.5$ |

To isolate how information travels, now assume every episode deterministically follows this path. Restart from zeros and take $\alpha=1$. In the first episode TD sets A to $1+0.9(0)=1$ and B to $3$. The next visit to A uses the learned $3$, giving $1+0.9(3)=3.7$. MC with $\alpha=1$ has both values after the first complete episode. A step of $1$ replaces the current entry by the new target. That target can still carry past information through other entries or a self-loop. With noisy observations, a single sample can move the estimate considerably.

### Driving home {#driving-home}

Consider a fixed driving policy and a trip ending at home. Here the reward is segment duration in minutes and **only in this example** $\gamma=1$, so the finite return adds the remaining minutes. The task is prediction. Each checkpoint has an old prediction of time **remaining**. At the car the driver notices rain.

| Checkpoint | Elapsed | Old remaining | Old predicted total |
|:--|--:|--:|--:|
| Office | 0 | 30 | 30 |
| Car | 5 | 35 | 40 |
| Highway exit | 20 | 15 | 35 |
| Behind truck | 30 | 10 | 40 |
| Home street | 40 | 3 | 43 |
| Home | 43 | 0 | 43 |

With $\alpha=1$, reaching the car changes the office estimate to $5+35=40$. Reaching the highway exit changes the car estimate to $(20-5)+15=30$. To plot the change in **total** trip time predicted at the car, add the elapsed time at the car to each prediction. The plotted point moves from $5+35=40$ to $5+30=35$. The update takes place at minute $20$, but the prediction concerns the checkpoint reached at minute $5$.

Start MC from the old predictions. After getting home, it replaces the office estimate by $43-0=43$ and the car estimate by $43-5=38$. Adding back each checkpoint's elapsed time now gives the same total, $43$.

This example, adapted from Sutton and Barto's driving-home illustration, separates two choices.

| Prediction method | What is averaged or sampled? | Where does the continuation come from? |
|:--|:--|:--|
| DP | All one-step outcomes, weighted by their probabilities | A value table |
| MC | One trajectory to termination | Observed future rewards |
| TD(0) | One transition | The current value table at the sampled successor |

## What does a TD target estimate on average? {#td-target-mean}

Fix a nonterminal state $x$ and a candidate table $v$ with $v(\dagger)=0$. Hold $v$ fixed **for one fresh draw** under $\pi$. During learning $v$ can be the current table, in which case we condition on the history through $X_t$, before sampling the action. Define

$$
\begin{aligned}
r^\pi(x)&=\sum_a\pi(a\mid x)r(x,a),\\
\mathcal P^\pi(x'\mid x)&=\sum_a\pi(a\mid x)\mathcal P(x'\mid x,a).
\end{aligned}
$$

They average over the policy's action at $x$. State sums here include the terminal state with zero continuation. Let $\mathbb E_x^\pi$ denote expectation for a fresh trajectory starting **at time $t$** from $X_t=x$ under $\pi$.

### Complete return, one-step mean and bias

Expand $G_t=R_t+\gamma G_{t+1}$. Given the history through $X_{t+1}$, the fixed policy and Markov property give mean $V^\pi(X_{t+1})$ for the remaining return, including zero at termination. By total expectation, then by the definitions of $r^\pi$ and $\mathcal P^\pi$,

$$
\begin{aligned}
V^\pi(x)=\mathbb E_x^\pi[G_t]
&=\mathbb E_x^\pi[R_t]+\gamma\mathbb E_x^\pi[V^\pi(X_{t+1})]\\
&= r^\pi(x)+\gamma\sum_{x'}\mathcal P^\pi(x'\mid x)V^\pi(x').
\end{aligned}
$$

For $Y_t=R_t+\gamma v(X_{t+1})$, linearity of expectation gives the policy Bellman backup of the candidate table.

$$
\mathbb E_x^\pi[Y_t]
=r^\pi(x)+\gamma\sum_{x'}\mathcal P^\pi(x'\mid x)v(x')
=:(T^\pi v)(x).
$$

Subtract the first expression from the second. The two immediate reward means cancel, leaving

$$
\mathbb E_x^\pi[Y_t]-V^\pi(x)
=\gamma\sum_{x'}\mathcal P^\pi(x'\mid x)
\big[v(x')-V^\pi(x')\big].
$$ {#eq-td-bias}

This is the bias relative to the **true value**. The same target is unbiased for the **current backup** $(T^\pi v)(x)$. Neither calculation requires independence of reward and successor. An exact continuation table removes the bias. Errors of opposite signs can also cancel at a particular state.

For later use, let $\|v-u\|_\infty=\max_z|v(z)-u(z)|$. Each absolute successor error is at most $\|v-V^\pi\|_\infty$. Apply the triangle inequality to @eq-td-bias and use nonnegative probabilities summing to one.

$$
\begin{aligned}
|(T^\pi v)(x)-V^\pi(x)|
&\le\gamma\sum_{x'}\mathcal P^\pi(x'\mid x)|v(x')-V^\pi(x')|\\
&\le\gamma\|v-V^\pi\|_\infty.
\end{aligned}
$$

The right side is the same at every state. Taking the maximum over $x$ bounds $\|T^\pi v-V^\pi\|_\infty$ by the same number. Replacing $V^\pi$ by an arbitrary table $u$ and comparing the two backups gives the [Bellman contraction](bellman-operators.md#contraction).

### Value error, TD error and sampling noise {#td-noise}

The value error at $x$ is $v(x)-V^\pi(x)$. It usually cannot be computed from a single transition. The **TD error** $\delta_t=Y_t-v(x)$ is observable. Add and subtract the conditional mean target to obtain

$$
\begin{aligned}
\delta_t&=\underbrace{(T^\pi v)(x)-v(x)}_{\text{mean TD error}}
          +\underbrace{Y_t-(T^\pi v)(x)}_{M_t},\\
M_t&=R_t-r^\pi(x)\\
&\quad+\gamma\left[v(X_{t+1})-
   \sum_{x'}\mathcal P^\pi(x'\mid x)v(x')\right].
\end{aligned}
$$

The first term of $\delta_t$ is the signed **Bellman residual**. It differs from the target bias in @eq-td-bias because it subtracts the current prediction. The noise $M_t$ contains both reward and successor-value fluctuations. Each has conditional mean zero by the preceding definitions.

Consider a new model. From A, reward $0$ leads deterministically to B. From B the episode ends with reward $+1$ or $-1$, each with probability $1/2$. At $\gamma=0.9$, $V^\pi(\mathrm B)=0$ by symmetry and $V^\pi(\mathrm A)=0+0.9(0)=0$. With $v(\mathrm B)=2$, MC at A sees $+0.9$ or $-0.9$, of mean zero. TD at A always sees $0+0.9(2)=1.8$ for this table. Its target at A has no sampling variation here, yet its mean is wrong.

Suppose the observed reward at B is $+1$. Before updating B,

| Quantity at B | Calculation |
|:--|:--|
| Value error | $2-0=2$ |
| Mean TD error | $0-2=-2$ |
| Sampling noise | $1-0=1$ |
| Sampled TD error | $1-2=-1=(-2)+1$ |

A step of $1/2$ changes B to $2+\frac12(1-2)=1.5$. The next A target becomes $0.9(1.5)=1.35$. If instead B already had the correct value $0$, the TD error there would still be $+1$ or $-1$. At the true table its **conditional mean** vanishes.

### From the mean update to sampled convergence {#td-convergence}

For $0<\alpha\le1$, imagine updating **all** entries using their mean targets. The resulting map $F_\alpha(v)=(1-\alpha)v+\alpha T^\pi v$ satisfies

$$
\begin{aligned}
\|F_\alpha(v)-V^\pi\|_\infty
&\le(1-\alpha)\|v-V^\pi\|_\infty
    +\alpha\|T^\pi v-V^\pi\|_\infty\\
&\le[1-\alpha(1-\gamma)]\|v-V^\pi\|_\infty .
\end{aligned}
$$

The first line follows by splitting $V^\pi$ into the same two weights and applying the triangle inequality. The second uses the contraction bound above. The factor is less than one.

Actual TD changes one visited entry using a noisy sample. The preceding calculation alone cannot prove convergence of that process. **The lecture's proof outline** adds two ingredients. Every nonterminal state must receive repeated corrections, and the step sizes must control the accumulated noise. Under a fixed policy in the bounded discounted setting, infinite visits to every nonterminal state and steps $1/n$ on each state's $n$-th visit imply $\widehat V\to V^\pi$ with probability one. This last step invokes stochastic approximation. We [verify its hypotheses below](#tabular-convergence) together with those for action values.

## What fixed data teach MC and TD {#batch}

Hold a dataset of eight completed episodes fixed, with $\gamma=0.9$.

| Number of episodes | Trajectory with observed rewards |
|--:|:--|
| 1 | $\mathrm A\xrightarrow{0}\mathrm B\xrightarrow{0}\dagger$ |
| 6 | $\mathrm B\xrightarrow{1}\dagger$ |
| 1 | $\mathrm B\xrightarrow{0}\dagger$ |

We solve each method's **empirical equations**. A single online pass, or repeatedly replaying samples with a constant step, need not give these solutions.

**Batch MC** fits complete observed returns. For returns $g_1,\ldots,g_n$ at one state, let $\bar g$ be their mean. Expand each $u-g_i=(u-\bar g)+(\bar g-g_i)$. The cross terms sum to zero because $\sum_i(\bar g-g_i)=0$. Hence

$$
\sum_{i=1}^n(u-g_i)^2
=n(u-\bar g)^2+\sum_{i=1}^n(\bar g-g_i)^2.
$$

For $n>0$ the first term has unique minimum at $\bar g$, and the second is constant. The sole return at A is $0$, while B has six ones and two zeros. Thus $\widehat V_{\rm MC}(\mathrm A)=0$ and $\widehat V_{\rm MC}(\mathrm B)=6/8=0.75$.

**Batch TD** sets the mean observed TD error at each visited state to zero. If $I_x$ indexes the departures from $x$, then

$$
\begin{aligned}
0&=\frac1{|I_x|}\sum_{i\in I_x}\big[r_i+\gamma v(x'_i)-v(x)\big],\\
v(x)&=\frac1{|I_x|}\sum_{i\in I_x}[r_i+\gamma v(x'_i)].
\end{aligned}
$$

The second line follows because $v(x)$ is the same in every summand. Grouping successors by their counts gives the Bellman equations of the empirical Markov model. All departures from B terminate, so $\widehat V_{\rm TD}(\mathrm B)=6/8=0.75$. The only departure from A leads to B, so $\widehat V_{\rm TD}(\mathrm A)=0+0.9(0.75)=0.675$.

MC at A uses the one continuation actually seen from A. TD at A uses all eight visits to B through the shared estimate of B's continuation. The data alone do not tell us which estimate is closer to the true value.

## How long to wait before bootstrapping {#n-step-returns}

For an integer $n\ge1$, collect up to $n$ rewards starting from $X_t$. If the episode ends earlier, stop there. In an episode let $m=\min\{n,T-t+1\}$, the number of rewards used. Expanding $G_s=R_s+\gamma G_{s+1}$ exactly $m$ times gives

$$
G_t=\sum_{j=0}^{m-1}\gamma^jR_{t+j}+\gamma^m G_{t+m}.
$$

In the **$n$-step return**, replace the remaining return by an estimate. With $\widehat V(\dagger)=0$ this yields a single formula for both cases.

$$
\begin{aligned}
G_t^{(n)}&=\sum_{j=0}^{m-1}\gamma^jR_{t+j}
              +\gamma^m\widehat V(X_{t+m}),\\
\widehat V(X_t)&\leftarrow\widehat V(X_t)+
    \alpha\big[G_t^{(n)}-\widehat V(X_t)\big].
\end{aligned}
$$

The target becomes available after observing $R_{t+m-1}$ and $X_{t+m}$. In a continuing task take $m=n$. In an online update read the table when the delayed update is made. The affected entry is the **start** of the segment. For $n=1$ we recover TD(0). Whenever $t+n\ge T+1$, the terminal continuation vanishes and we recover the full MC return.

Compare different targets on $\mathrm A\xrightarrow{1}\mathrm B\xrightarrow{2}\mathrm C\xrightarrow{3}\dagger$ with $\gamma=0.9$. For this comparison freeze the table at $\widehat V(\mathrm A)=2$, $\widehat V(\mathrm B)=4$, $\widehat V(\mathrm C)=5$.

| Target at A | First available | Calculation |
|:--|:--|:--|
| One step | Arrival at B | $1+0.9(4)=4.6$ |
| Two steps | Arrival at C | $1+0.9(2)+0.9^2(5)=6.85$ |
| Three steps or longer | Termination | $1+0.9(2)+0.9^2(3)=5.23$ |

More observed rewards need not move the target in one direction. With $\alpha=0.5$ the two-step update changes A to $2+0.5(6.85-2)=4.425$. It reads C's estimate without changing it.

## Learning which action to take {#sarsa-q-learning}

Prediction specifies a policy to evaluate. Control seeks a policy with a large expected return. Either goal can use MC or TD targets. In an unknown model, knowing $V^\pi(x)$ alone gives no direct comparison of the actions at $x$. Action values allow such a comparison without computing a transition expectation.

Recall that $Q^\pi(x,a)$ forces $a$ first and then follows $\pi$. The optimal action value $Q^*(x,a)$ forces the same first action and then uses an optimal continuation. If we know $Q^*$, choosing any maximizing action at every state gives an [optimal policy](bellman-operators.md#optimal-action-values).

Let $q=\widehat Q$ be the current table. Whichever target $y$ we choose, the update for an observed pair $(x,a)$ is

$$
q(x,a)\leftarrow q(x,a)+\alpha[y-q(x,a)].
$$

### One transition, three targets

Suppose we take **go** at A, receive $1$ and arrive at B. At B the agent selects **right**. Use $\gamma=0.9$, $\alpha=0.5$ and the following current table.

| $(\mathrm A,\mathrm{go})$ | $(\mathrm B,\mathrm{left})$ | $(\mathrm B,\mathrm{right})$ |
|--:|--:|--:|
| $2$ | $4$ | $1$ |

**SARSA** uses the action actually selected at B. Its name records the sequence state, action, reward, state, action. **Q-learning** uses the largest estimate at B. The maximum supplies a number for the target. It does not execute an action. Neither method needs the reward from executing right.

Now execute right and observe reward $3$ and termination. MC can use the completed return. The following rows are **alternative** calculations from the same initial value $2$.

| Method | First available | Target $y$ | Updated $q(\mathrm A,\mathrm{go})$ |
|:--|:--|:--|:--|
| SARSA | Right selected | $1+0.9(1)=1.9$ | $2+0.5(1.9-2)=1.95$ |
| Q-learning | B observed | $1+0.9(4)=4.6$ | $2+0.5(4.6-2)=3.3$ |
| MC | Episode complete | $1+0.9(3)=3.7$ | $2+0.5(3.7-2)=2.85$ |

On the final transition both TD methods use $y=3$ and set $q(\mathrm B,\mathrm{right})=1+0.5(3-1)=2$. The left entry is still $4$. The stored right estimate $1$ and the observed right reward $3$ play different roles.

### Choosing actions and carrying them forward {#epsilon-greedy}

Fix a tie rule and let $g_q(x)$ be the greedy action it selects from $\arg\max_b q(x,b)$. The **$\epsilon$-greedy policy** uses $0\le\epsilon\le1$. With probability $1-\epsilon$ take $g_q(x)$, and with probability $\epsilon$ choose uniformly from **all** feasible actions, including $g_q(x)$. Adding the probabilities of these two disjoint ways to choose $a$ gives

$$
\pi_\epsilon(a\mid x)
=(1-\epsilon)\mathbf 1\{a=g_q(x)\}
+\frac{\epsilon}{|\mathcal A(x)|}.
$$

At B with $\epsilon=0.1$, left has probability $0.9+0.1/2=0.95$ and right has probability $0.1/2=0.05$. Both algorithms can use this rule.

Initialize a finite table once, for example to zero. At each episode reset to a start state $x$. Choose the step size for the current pair before the new reward and successor are drawn.

| Point in the loop | SARSA | Q-learning |
|:--|:--|:--|
| Before executing $a$ | Choose $a$ at reset. Later use the action carried forward. | Choose $a$ from the current behavior policy on each visit. |
| After observing $(r,x')$ with $x'$ nonterminal | Select $a'$ at $x'$. Use $y=r+\gamma q(x',a')$. | Read $y=r+\gamma\max_b q(x',b)$. |
| After observing termination | Use $y=r$. No next action. | Use $y=r$. No maximization. |
| After updating $q(x,a)$ | If continuing, advance to $(x',a')$ and execute that same $a'$. | If continuing, advance to $x'$ and choose the actual action there. |

At termination retain the updated table and reset. After learning we can act greedily using the final table. Resampling a fresh action in SARSA after its update would break the connection between the sampled continuation and the next action actually taken.

## The two Bellman backups behind control {#control-bellman}

The **behavior policy** generates the trajectory. The **target policy** specifies the continuation whose value the algorithm is learning about. SARSA is on-policy when it uses the action selected by the behavior policy. Q-learning is off-policy because it uses a greedy continuation even when behavior explores. On a particular transition the targets agree whenever the chosen next action attains the largest stored value.

Fix $q$ and a stationary policy $\pi$ before a fresh transition from $(x,a)$. Write $X'=X_{t+1}$. In the equations below the successor sums run over **nonterminal** states, since terminal continuations are zero. The reward mean includes all outcomes. For a nonterminal successor define

$$
\begin{aligned}
h_q^\pi(x')&=\sum_b\pi(b\mid x')q(x',b),\\
h_q^*(x')&=\max_{b\in\mathcal A(x')}q(x',b).
\end{aligned}
$$

Extend both functions by zero at termination. These are two different ways to turn the next row of $q$ into one number. For a nonterminal successor the sampled targets are

$$
\begin{aligned}
Y^{\rm S}&=R_t+\gamma q(X',A_{t+1}),\\
Y^{\rm Q}&=R_t+\gamma h_q^*(X').
\end{aligned}
$$

Both equal $R_t$ at termination.

**SARSA.** Given $X'=x'$ nonterminal, the next action $A_{t+1}$ is drawn from $\pi(\cdot\mid x')$. Therefore the conditional mean of $q(x',A_{t+1})$ is $h_q^\pi(x')$. Average first over that action, then over $X'$, using the law of total expectation. Write $\mathbb E_{x,a}$ for expectation with the first pair fixed.

$$
\begin{aligned}
\mathbb E_{x,a}[Y^{\rm S}]
&=\mathbb E_{x,a}[R_t]+\gamma\mathbb E_{x,a}[h_q^\pi(X')]\\
&=r(x,a)+\gamma\sum_{x'}\mathcal P(x'\mid x,a)
            \sum_b\pi(b\mid x')q(x',b)\\
&=(T^\pi q)(x,a).
\end{aligned}
$$

This $T^\pi$ acts on action values. Its fixed point is $Q^\pi$. For **Expected SARSA**, compute $R_t+\gamma h_q^\pi(X')$ directly after observing $X'$. It has the same conditional mean as the sampled SARSA target and removes the randomness of drawing a next action for that target. In the example with probabilities $0.95,0.05$, it gives $1+0.9[0.95(4)+0.05(1)]=4.465$.

**Q-learning.** Once $X'$ is given, the maximum of its stored row is determined. Average over the reward and successor.

$$
\begin{aligned}
\mathbb E_{x,a}[Y^{\rm Q}]
&=\mathbb E_{x,a}[R_t]+\gamma\mathbb E_{x,a}[h_q^*(X')]\\
&=r(x,a)+\gamma\sum_{x'}\mathcal P(x'\mid x,a)
                   \max_b q(x',b)\\
&=(T^*q)(x,a).
\end{aligned}
$$

The maximum is inside the successor average because we can choose after observing the next state. The [optimal action-value equation](bellman-operators.md#optimal-action-values) gives $T^*Q^*=Q^*$. A sample at the current $q$ estimates its backup, which can still be far from $Q^*$.

### MC control {#mc-control}

Assume each policy used for collection finishes an episode with probability one. Discounting can make an infinite return well defined, but it cannot make a simulator stop. For a complete episode, the same first-visit rule used for states can be applied to **pairs**. A first visit to $(x,a)$ can occur after a visit to $(x,b)$ with $b\ne a$. Initialize $q$ and counts $N(x,a)=0$. Hold the current $\epsilon$-greedy policy fixed throughout an episode. At termination, compute returns backward. For each distinct pair use the return $G_t$ at its earliest occurrence and update

$$
\begin{aligned}
N(x,a)&\leftarrow N(x,a)+1,\\
q(x,a)&\leftarrow q(x,a)+\frac{G_t-q(x,a)}{N(x,a)}.
\end{aligned}
$$

For example, if the visits at one state are $(x,b),(x,a),(x,b)$ in that order, retain the returns at positions 1 and 2. Position 2 is the first visit to its **pair** even though it is the second visit to $x$. Computing returns backward does not change which occurrence was earliest.

Use the updated table to choose the next episode's policy and keep the counts. This averages returns generated under successive policies. The fixed-policy MC theorem does not prove that each noisy control update improves the policy.

<details>
<summary>Why improvement does hold for exact action values (supplement)</summary>

Fix a state with $m$ actions. An $\epsilon$-soft policy $\pi$ reserves at least $\epsilon/m$ probability for each action. Keep this reserve and put the remaining $1-\epsilon$ on a maximizer of **exact** $Q^\pi$. This maximizes the average of $Q^\pi$ under the constraint. Doing so at every state gives a policy $\pi'$ with

$$
(T^{\pi'}V^\pi)(x)=\sum_a\pi'(a\mid x)Q^\pi(x,a)
\ge \sum_a\pi(a\mid x)Q^\pi(x,a)=V^\pi(x).
$$

By [monotonicity and convergence of policy evaluation](value-and-policy-iteration.md#from-one-step-improvement-to-policy-improvement), iterating $T^{\pi'}$ gives $V^{\pi'}\ge V^\pi$. With a sampled table the maximizing action might be wrong. That is where the proof stops applying.

</details>

## When do tabular updates converge? {#tabular-convergence}

The conditions below separate **where data arrive** from **how observations are weighted**. They apply to a finite, time-homogeneous MDP with bounded rewards, $0\le\gamma<1$, finite initial tables and zero terminal continuation. Fresh outcomes must follow the MDP law at the visited pair.

### Visits, local steps and the limiting policy

For each entry $i$ being estimated, require infinitely many visits with probability one. On the $n$-th visit to **that entry** use a step chosen before the fresh sample, satisfying

$$
0<\alpha_n(i)\le1,\qquad
\sum_{n\ge1}\alpha_n(i)=\infty,\qquad
\sum_{n\ge1}\alpha_n(i)^2<\infty.
$$ {#eq-local-steps}

For state prediction, choose the step before sampling the policy action. For action values, choose it after identifying the current pair and before observing its outcome. The divergent sum keeps corrections active. For example, expanding $u_n=(1-\alpha_n)u_{n-1}+\alpha_nY_n$ with the observed targets left as symbols gives the initial entry the explicit coefficient $\prod_{j=1}^n(1-\alpha_j)\le\exp(-\sum_{j=1}^n\alpha_j)$, by $1-u\le e^{-u}$. That coefficient tends to zero. A bootstrap target can itself carry earlier errors. For a zero-reward self-loop, one step with $\alpha=1$ replaces $u$ by $\gamma u$. The explicit coefficient is zero, yet $\gamma$ times the original error remains. This is why the convergence argument also needs contraction. The square sum controls cumulative noise in stochastic approximation. The harmonic step $1/n$ satisfies both tests by the harmonic and $p$-series tests. A positive constant fails the square-sum test. The sequence $2^{-n}$ has finite sum and fails the first test.

| Method | Entry $i$ | Further policy condition | Almost-sure limit |
|:--|:--|:--|:--|
| TD(0) | Nonterminal state | Fixed $\pi$, actions sampled from $\pi$ | $V^\pi$ |
| Fixed-policy SARSA | Feasible pair | Fixed $\pi$, next action sampled from $\pi$ | $Q^\pi$ |
| SARSA control | Feasible pair | GLIE, using the chosen next action | $Q^*$ |
| Q-learning | Feasible pair | Any behavior satisfying the sampling and visit conditions | $Q^*$ |

**GLIE** means *greedy in the limit with infinite exploration*. Every feasible nonterminal pair is visited infinitely often, and at each state the total probability of actions that fail to maximize the current table tends to zero. Both conditions are required almost surely. The probabilities refer to the next-action rule given the past and the table before updating. Ties can share greedy probability. With two actions and a unique maximizer the nongreedy probability is $\epsilon/2$. Sending $\epsilon$ to zero verifies only the second condition. Reaching states deep in a trajectory may require several exploratory choices. A fixed positive $\epsilon$ keeps such actions in SARSA's target and does not generally justify a $Q^*$ limit. Q-learning already uses a greedy target.

Coverage is also a real assumption for fixed-policy SARSA. If the policy always turns left at B, ordinary on-policy episodes cannot update the right action there. A guarantee for the whole table would require a way to sample that pair and then follow the fixed policy.

### The stochastic approximation result used here {#stochastic-approximation}

We give the details behind the lecture's convergence outline. **We invoke the asynchronous stochastic approximation theorem for contractions** in the following bounded form. Its general proof is outside this note.

Consider a bounded finite table $u_t$ with one entry $i_t$ updated at a time toward a target of the form

$$
Y_t=(F u_t)(i_t)+b_t+M_t.
$$

The history $\mathcal H_t$ includes the past samples, current table, entry and step before the new sample. Assume $F$ is a contraction in the maximum norm, $b_t$ is determined by $\mathcal H_t$ and tends to zero almost surely, and the noise has conditional mean zero and uniformly bounded conditional second moment given $\mathcal H_t$. The algorithm need not know the value of $b_t$. Under infinite visits and @eq-local-steps at every entry, the updates $u_t(i_t)+\alpha[Y_t-u_t(i_t)]$, leaving other entries unchanged, converge almost surely to the unique fixed point of $F$. The case $b_t=0$ suffices for fixed-policy prediction and Q-learning.

### Checking the hypotheses

**1. Identify the mean and noise.** For TD include the past, current state, table and step in $\mathcal H_t$ before drawing $A_t$. For action values also include the current action, before drawing $(R_t,X_{t+1})$. Let $M_t=Y_t-\mathbb E[Y_t\mid\mathcal H_t]$. Conditional expectation of a known quantity gives that quantity back, so $\mathbb E[M_t\mid\mathcal H_t]=0$. The [TD calculation](#td-target-mean) and [control calculations](#control-bellman) give $F=T^\pi$ for fixed-policy TD and SARSA, and $F=T^*$ for Q-learning. They apply conditional on the current history because the next outcomes follow the MDP law. Consecutive targets can be dependent.

**2. Check contraction.** For policy averaging, the absolute difference between the averages of two tables is bounded by the largest absolute entry difference, since the weights are nonnegative and sum to one. For a maximum, let $D=\|q-u\|_\infty$. At any successor and any action $b$,

$$
q(x',b)\le u(x',b)+D\le\max_c u(x',c)+D.
$$

Maximize the left side and exchange $q,u$ to bound the absolute difference of maxima by $D$. The terminal continuation difference is zero. In either backup the rewards cancel, so at every pair

$$
|(Fq)(x,a)-(Fu)(x,a)|
\le\gamma\sum_{x'}\mathcal P(x'\mid x,a)D\le\gamma D.
$$

The last inequality allows the sum over nonterminal successors to have mass below one. Maximizing over all pairs preserves this common bound. For state values the same argument was given in [the TD mean calculation](#td-target-mean). The factor $\gamma<1$ and the Bellman equations identify the unique fixed points.

**3. Bound the tables and noise.** Let $K=\max\{\|u_0\|_\infty,R_{\max}/(1-\gamma)\}$. If all entries are in $[-K,K]$, so is any selected continuation, maximum or policy average. Therefore

$$
|Y_t|\le R_{\max}+\gamma K\le K.
$$

The last inequality uses $(1-\gamma)K\ge R_{\max}$. The new entry is a convex combination of its previous value and the target. Other entries stay fixed. Induction from $u_0$ proves boundedness throughout. The conditional mean target also lies in $[-K,K]$, so $|M_t|\le2K$ and $\mathbb E[M_t^2\mid\mathcal H_t]\le4K^2$.

**4. Account for changing behavior in SARSA.** For the usual GLIE rule, let $\pi_t(\cdot\mid x')$ specify how the next action will be drawn at each possible successor using the current table, before its update. Write $p_t(x')$ for the total probability of nongreedy actions at $x'$. For each action the gap from the maximum is zero if greedy and at most $2K$ otherwise. Weighting by $\pi_t$ therefore gives

$$
0\le \max_b q(x',b)-\sum_b\pi_t(b\mid x')q(x',b)
\le 2Kp_t(x').
$$

At terminal states set both continuation terms and $p_t$ to zero. Averaging this inequality over successors and multiplying by $\gamma$ gives

$$
\begin{aligned}
b_t&=(T^{\pi_t}q)(x,a)-(T^*q)(x,a),\\
|b_t|&\le2\gamma K\max_{x'}p_t(x')\longrightarrow0.
\end{aligned}
$$

Here the next-action rule is specified for each possible successor given the pre-transition history, as with an $\epsilon$ schedule and current table. The limit uses greediness in the limit at each state and finiteness of the state set. Thus the mean approaches the optimality backup even though an individual SARSA update can still use an exploratory action.

The visit and step-size assumptions now supply the remaining hypotheses of the quoted theorem, yielding the limits in the table. Neither a decrease of the error at every update nor vanishing individual noise samples is required. The argument relies on independent **storage** of table entries. When one update changes many predictions, this theorem no longer applies directly.

## Check your understanding {#check}

1. A trajectory is $\mathrm B\xrightarrow{-1}\mathrm A\xrightarrow{2}\dagger$. Take $\gamma=0.9$, $\alpha=0.5$ and initial estimates $v(\mathrm A)=2$, $v(\mathrm B)=4$. Find both MC returns and the updated entries. Would TD's first target differ here?
2. With a fixed policy, suppose two equally likely successors have prediction errors $+2$ and $-2$. Find the TD target bias at the current state. Does the result imply that its mean TD error is zero?
3. At C, **go** earns $-1$ and reaches D. The selected next action is left. Current estimates are $q(\mathrm C,\mathrm{go})=0$, $q(\mathrm D,\mathrm{left})=2$ and $q(\mathrm D,\mathrm{right})=6$. Compute the two one-step control updates with $\gamma=\alpha=0.5$.
4. A pair is visited only at global times $2,4,8,16,\ldots$. Would a step of $1/t$ at global time $t$ pass both local tests? What if we use the pair's own visit count?

<details>
<summary>Check your answers</summary>

1. A has return $2$, so it stays at $2$. B has return $-1+0.9(2)=0.8$, so it changes to $4+0.5(0.8-4)=2.4$. TD also uses $0.8$ because the old estimate at A happens to equal the realized continuation.
2. The bias is $\gamma[(1/2)2+(1/2)(-2)]=0$. Thus the mean target equals $V^\pi(x)$. Subtracting $v(x)$ gives the mean TD error, which vanishes only if the current entry is also correct.
3. SARSA uses $-1+0.5(2)=0$, leaving the entry at zero. Q-learning uses $-1+0.5(6)=2$, giving $0+0.5(2)=1$. Both update only $(\mathrm C,\mathrm{go})$.
4. At visit $n$, the global-time rule gives $2^{-n}$. Its total sum is $1$, so the divergent-sum condition fails despite infinite visits. Local steps $1/n$ have divergent sum and finite square sum.

</details>

The [Lecture 8 slides](../materials/slides/DPRL_lec08_mc_td_q_learning.pdf) illustrate the sampled updates. The [next note](q-learning-to-dqn.md) asks what happens when shared parameters replace the table.

[Previous: Function approximation and least-squares value iteration](function-approximation-and-lsvi.md) · [All course notes](index.md) · [Next: From Q-learning to deep Q-networks](q-learning-to-dqn.md)
