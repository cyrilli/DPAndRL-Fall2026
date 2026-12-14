---
title: From Q-learning to deep Q-networks
subtitle: Lecture 9
sidebar: notes
body-classes: course-notes
toc: true
number-sections: true
---

In Breakout the player moves a paddle to bounce a ball into bricks. A learner sees recent game frames, chooses among left, right, stay and launch, and receives points scored after the action. It seeks a large expected discounted sum of future rewards. Even a small shift in the ball's position can produce a new screen. A table with an independent row for every possible input would need experience at far too many rows.

The [previous note](learning-from-experience.md) showed how to learn from one transition. [Lecture 6](function-approximation-and-lsvi.md#representation) showed how to share parameters across inputs. This note combines those ideas. We will follow one transition through a table update, a gradient step and repeated training from stored data. The key question is **which predictions change when we fit one target?**

A deep Q-network (DQN) learns action values and uses them to compare actions. Another approach, policy gradients, learns the rule for choosing actions directly. Here we work with finite action sets so we can compare all feasible action scores at a state.

## From evaluation to a sampled optimality backup {#sampled-optimality}

Assume a finite, time-homogeneous MDP with bounded rewards and $0\le\gamma<1$. Given the state and action, the environment draws the reward and successor from a fixed joint law. We observe $(X_t,A_t,R_t,X_{t+1})$, with $R_t$ earned by action $A_t$. In a realized row $(x,a,r,x')$, $r$ is an observation. The mean reward $r(x,a)$ and transition probabilities $\mathcal P(x'\mid x,a)$ are unknown. The final transition carries the last reward. A terminal state has zero continuation.

### What a fixed policy can reveal

Consider a corridor with three feasible pairs. From A the only move is **go** to B. From B, **left** leads to G and **right** leads to C. Both G and C are terminal.

$$
\begin{array}{ccccc}
&&\mathrm A&&\\
&&\downarrow\,\mathrm{go}&&\\
\mathrm G&\xleftarrow{\mathrm{left}}&\mathrm B&
\xrightarrow{\mathrm{right}}&\mathrm C
\end{array}
$$

The fixed policy $\pi$ takes go, then left. One observed episode has rewards $1,4$ on these moves. At $\gamma=0.9$ its return from A is $G_1=1+0.9(4)=4.6$. The symbol $G_1$ denotes a return, while G in the diagram names a location.

Suppose the current state estimates are $\widehat V(\mathrm A)=2$ and $\widehat V(\mathrm B)=2$. For $\alpha=1/2$, the update at A is $\widehat V(\mathrm A)\leftarrow 2+\frac12(y-2)$.

| Method | Target $y$ | Updated A |
|:--|:--|:--|
| MC after reaching G | $1+0.9(4)=4.6$ | $2+\frac12(4.6-2)=3.3$ |
| TD(0) on reaching B | $1+0.9(2)=2.8$ | $2+\frac12(2.8-2)=2.4$ |

Both methods are evaluating $\pi$. The policy always takes left, so $V^\pi(\mathrm B)=Q^\pi(\mathrm B,\mathrm{left})$. A return from B is simply its observed left reward because the successor is terminal. The alternative $Q^\pi(\mathrm B,\mathrm{right})$ is also well defined. It is the mean reward if we force right. More episodes from this policy give no direct observations of that reward.

### Turning an equation into a target

For control, $Q^*(x,a)$ is the expected return from forcing $a$ at $x$ and choosing future actions optimally. The [optimality equation](bellman-operators.md#optimal-action-values) gives

$$
Q^*(x,a)=\mathbb E\left[R+\gamma\max_b Q^*(X',b)\mid x,a\right].
$$

Here $R,X'$ are the random reward and successor at the specified pair. At a nonterminal state the maximum is over its feasible actions. At termination the entire continuation is defined to be zero. The maximum is inside the expectation because the next decision can depend on which state is reached.

There are two substitutions between this equation and a learning update.

1. Replace the unknown continuation table $Q^*$ by the current estimate $q=\widehat Q$. The resulting expectation is the backup $(T^*q)(x,a)$.
2. Replace that expectation by one observed reward and successor. The target becomes

$$
y=\begin{cases}
r,&x'\text{ terminal},\\
r+\gamma\max_b q(x',b),&x'\text{ nonterminal}.
\end{cases}
$$ {#eq-sampled-q}

To see what sampling preserves, fix $q$ before a fresh draw. The expectation of the first term is $r(x,a)$. At each nonterminal successor the maximum is now a fixed number. The law of total expectation therefore gives

$$
\mathbb E[Y\mid x,a]
=r(x,a)+\gamma\sum_{x'\text{ nonterminal}}\mathcal P(x'\mid x,a)
    \max_b q(x',b)
=(T^*q)(x,a).
$$

Here $Y$ is the random target whose realization is $y$. At the current table this mean need not equal $Q^*(x,a)$. See [the two Bellman backups](learning-from-experience.md#control-bellman) for the corresponding policy average in SARSA.

## Following an update through the corridor {#corridor-control}

Use the pair order $(\mathrm A,\mathrm{go})$, $(\mathrm B,\mathrm{left})$, $(\mathrm B,\mathrm{right})$ throughout the corridor examples. Start with **action values** $(2,4,1)$. These are estimates supplied for the calculation, distinct from the earlier state estimates.

Observe $(\mathrm A,\mathrm{go},1,\mathrm B)$ with $\gamma=0.9$. Q-learning reads the largest estimate at B, giving $y=1+0.9\max\{4,1\}=4.6$. With $\alpha=1/2$ the update is

$$
\begin{aligned}
q(x,a)&\leftarrow q(x,a)+\alpha[y-q(x,a)],\\
q(\mathrm A,\mathrm{go})&\leftarrow 2+\tfrac12(4.6-2)=3.3.
\end{aligned}
$$

The table is now $(3.3,4,1)$. No reward for taking right was observed. That entry's $1$ could be an untested initial guess. The target $4.6$ happens to match the earlier MC return because the estimated best continuation equals the reward observed on that earlier run. It can be computed as soon as B is reached.

### Exploring while learning

With probability $\epsilon$ choose uniformly from all available actions, otherwise choose a greedy action using a fixed tie rule. At B with $\epsilon=0.1$, the chance of right is $0.1/2=0.05$. If behavior selects right, then from the same initial table we obtain

| Update at $(\mathrm A,\mathrm{go})$ | Continuation read at B | Target | New entry |
|:--|:--|:--|:--|
| SARSA | Selected right, $1$ | $1+0.9(1)=1.9$ | $1.95$ |
| Q-learning | Largest estimate, $4$ | $1+0.9(4)=4.6$ | $3.3$ |

SARSA is on-policy and carries that selected action into the next step. Q-learning is off-policy and can act differently from the greedy continuation used in its target. The update in both rows concerns **go at A**. The next reward is still unknown.

### Information can take several visits to travel

For this trace only, restart all three entries at zero and take $\alpha=1$. The first episode observes go with reward $1$, then left with reward $4$. The next episode starts with the same observed go transition.

| Observation | Target | Table after the update |
|:--|:--|:--|
| First A to B | $1+0.9\max\{0,0\}=1$ | $(1,0,0)$ |
| B to G | $4$ at termination | $(1,4,0)$ |
| Next A to B | $1+0.9\max\{4,0\}=4.6$ | $(4.6,4,0)$ |

The $4$ travels back to A on a later visit. Right is still untested. The [tabular convergence theorem](learning-from-experience.md#tabular-convergence) requires infinitely many visits to each pair and suitable local steps, such as $1/n$ on that pair's $n$-th visit. Choose each step before observing that visit's outcome. For each pair require $\sum_n\alpha_n=\infty$ and $\sum_n\alpha_n^2<\infty$. Each new outcome must follow the MDP law conditional on the visited pair and past. The short trace with $\alpha=1$ illustrates update order. Using that step forever would fail the square-sum condition.

## A shared function in place of a table {#representation}

Let $Q_w(x,a)$ be an action-value predictor with parameters $w\in\mathbb R^d$. For a linear predictor,

$$
Q_w(x,a)=\phi(x,a)^\top w,
$$

where the feature map $\phi$ converts a named pair to a numerical column vector. Compare the following two representations. Each has its own vector of weights.

| Pair | One-hot $\phi^\top$ | Independent prediction | Shared $\phi^\top$ | Shared prediction |
|:--|:--|:--|:--|:--|
| A, go | $(1,0,0)$ | $w_1$ | $(1,0)$ | $w_1$ |
| B, left | $(0,1,0)$ | $w_2$ | $(1,1)$ | $w_1+w_2$ |
| B, right | $(0,0,1)$ | $w_3$ | $(0,1)$ | $w_2$ |

Adding one to the first shared weight raises the predictions for go and left by one each. It also imposes a constraint. At **every** setting of these two weights,

$$
Q_w(\mathrm B,\mathrm{left})
=Q_w(\mathrm A,\mathrm{go})+Q_w(\mathrm B,\mathrm{right}).
$$

Consequently the earlier values $(2,4,1)$ cannot be represented by this particular shared map, since $4\ne2+1$. We first derive a general update, then restart both representations at a common attainable triple.

## Differentiating a fixed target {#semi-gradient}

For a general differentiable predictor, compute a label $y$ using @eq-sampled-q with $Q_w$ in place of the table. **Hold the numerical label fixed for this update.** For example, a predictor currently producing $(2,4,1)$ on the three corridor pairs gives label $4.6$ on $(\mathrm A,\mathrm{go},1,\mathrm B)$. The current prediction is $2$, so the loss is $\frac12(2-4.6)^2=3.38$.

### The derivative and the sign of the update

To make the fixed quantity explicit, let $u$ be the variable being optimized and $w$ the weights at the start of the step. For a single recorded input $(x,a)$, define

$$
e(u)=Q_u(x,a)-y,\qquad
L(u)=\tfrac12 e(u)^2.
$$

For coordinate $u_j$ the chain rule and the constant value of $y$ give

$$
\begin{aligned}
\frac{\partial L}{\partial u_j}
&=\tfrac12\cdot 2e(u)\frac{\partial e}{\partial u_j}\\
&=(Q_u(x,a)-y)\frac{\partial Q_u(x,a)}{\partial u_j}.
\end{aligned}
$$

Stack the partial derivatives into a column and evaluate at $u=w$. Gradient descent subtracts $\alpha>0$ times that gradient. Moving the minus sign inside the scalar error gives

$$
\begin{aligned}
w_{\rm new}
&=w-\alpha\big[Q_w(x,a)-y\big]\nabla_w Q_w(x,a)\\
&=w+\alpha\big[y-Q_w(x,a)\big]\nabla_w Q_w(x,a).
\end{aligned}
$$ {#eq-parameter-step}

All derivatives and predictions on the right use the same pre-update weights. The **recorded action** $a$ determines the prediction being fitted. The next-state actions were consulted when building $y$.

For a nonterminal row, Q-learning with one network uses the same weights to supply the label $y=r+\gamma\max_b Q_w(x',b)$ and the prediction. The update is called a **semi-gradient** because we differentiate through the prediction only. It is the exact gradient step for the fixed-label loss above. If we let the trial vector $u$ also change the bootstrap term during differentiation, we would be differentiating a different objective. When the row is used again, we may recompute its label.

### How much does another prediction move? {#shared-update}

For linear prediction $Q_u(x,a)=\sum_j\phi_j(x,a)u_j$, fixed features give $\partial Q_u/\partial u_j=\phi_j(x,a)$. Denote the recorded pair's feature by $\phi$. Substitution into @eq-parameter-step gives

$$
w_{\rm new}=w+\alpha(y-\phi^\top w)\phi.
$$

For a second pair with feature $\widetilde\phi$, multiply both sides by $\widetilde\phi^\top$ and subtract its old prediction. This gives the exact change

$$
\widetilde\phi^\top w_{\rm new}-\widetilde\phi^\top w
=\alpha(y-\phi^\top w)\,\widetilde\phi^\top\phi.
$$ {#eq-shared-change}

The dot product determines how the update transfers. Orthogonal features give zero change. A negative dot product reverses the direction. At the sampled pair itself, the factor is $\|\phi\|_2^2$, so the same parameter step size need not move all predictions through the same fraction of their gaps. For one-hot vectors this factor is one at the recorded pair and zero at every other pair. This proves that one-hot semi-gradient Q-learning reproduces the tabular update.

### One observed row, two representations

Use the two-feature map above with **new initial weights** $w=(2,2)^\top$. The predictions are $(2,4,2)$. For the row $(\mathrm A,\mathrm{go},1,\mathrm B)$, $\gamma=0.9$ and $\alpha=1/2$, we obtain

$$
\begin{aligned}
y&=1+0.9\max\{4,2\}=4.6,\\
w_{\rm new}
&=\begin{pmatrix}2\\2\end{pmatrix}
 +\tfrac12(4.6-2)\begin{pmatrix}1\\0\end{pmatrix}
 =\begin{pmatrix}3.3\\2\end{pmatrix}.
\end{aligned}
$$

The left prediction is now $3.3+2=5.3$. The right prediction remains $2$. With one-hot weights initialized at the same **predictions** $(2,4,2)$, the increment is $1.3(1,0,0)^\top$.

| Representation | Before | After | Label if the same row is used again |
|:--|:--|:--|:--|
| Shared | $(2,4,2)$ | $(3.3,5.3,2)$ | $1+0.9(5.3)=5.77$ |
| One-hot | $(2,4,2)$ | $(3.3,4,2)$ | $1+0.9(4)=4.6$ |

The first update in both cases used $4.6$. The recomputed label of $5.77$ is for a **later** update. The reward and successor have not changed. The shared weights changed the continuation estimate. In the one-hot case the successor row stays fixed here because the recorded pair belongs to A and the successor is B. A self-loop could change even a tabular target on reuse.

Suppose the behavior policy sometimes takes right at B, even though the current greedy target uses left. This example then displays the interaction called the **deadly triad**. Function approximation couples predictions, bootstrapping feeds updated predictions into future targets, and off-policy learning may use a greedy continuation different from behavior. In combination these ingredients can cause instability or divergence. A changed target in one calculation does not prove divergence. The tabular theorem relied on updating just one independent entry.

## Training a neural action-value function {#neural-q}

A neural network can learn shared features as well as the final prediction weights. For a fixed list of discrete actions, one forward pass on the encoded input $x$ produces a vector of scores. Suppose the Breakout outputs are

| Left | Stay | Right | Launch |
|--:|--:|--:|--:|
| $2$ | $4$ | $-1$ | $0.5$ |

These outputs estimate expected discounted returns. They can be negative and need not sum to one. The greedy action here is stay. When the feasible set varies by state, exclude invalid actions from action choice and target maximization.

Suppose a row records $(x,\mathrm{stay},1,x')$ with nonterminal successor and the largest successor estimate is $4$. With $\gamma=0.9$ the target is $4.6$. The loss for this row is $\frac12(4-4.6)^2=0.18$. The first $4$ in that loss is the current **stay** output at $x$. The $4$ used to construct the target was the maximum at $x'$. Only the current output for the recorded action enters the prediction error directly. The gradient can still change other outputs through shared weights.

## Which experience supplies the training rows? {#replay}

Adjacent frames in a game tend to show similar scenes. Consecutive updates can therefore focus on a narrow part of the experience. A finite **replay buffer** $D$ saves complete transitions. Sampling a minibatch from different times mixes experience, and retaining rows lets us use them again.

A row $(x_i,a_i,r_i,x'_i,d_i)$ records the state, action, observed reward, **that row's own successor**, and a terminal flag. Here $d_i=1$ means genuine termination and $d_i=0$ means continuation. For example, these rows may be in the buffer at the same time.

| Row | State | Action | Reward | Successor | $d_i$ |
|--:|:--|:--|--:|:--|--:|
| 17 | A | go | 1 | B | 0 |
| 18 | B | left | 4 | G | 1 |
| 92 | B | right | 3 | C | 1 |

If a minibatch contains rows 17 and 92, row 17 keeps B as its own stored successor. We do not link the sampled rows into a new trajectory. With successor scores $(4,1)$ at B and $\gamma=0.9$, row 17 has target $4.6$ and row 92 has target $3$. Store the observations and compute labels at training time.

### Why can an older policy supply useful data?

A behavior policy controls how often it reaches each pair. At the moment it selects $(x,a)$, the stationary Markov model fixes the conditional law of the reward and successor at that pair. Choosing right later at B cannot alter the reward and successor already observed on go at A. Q-learning can use that old A row and compute a new greedy continuation from the current estimates.

Uniform sampling from $D$ weights each **row** equally. Pairs that occur often in the buffer consequently receive more weight. Reusing a row supplies no new draw from the environment, and the current weights may already depend on that row. The fresh-sample expectation calculation does not imply independence of replayed targets or exact agreement between the buffer average and the true backup. A buffer that continues to receive transitions is still part of an online learning loop.

## Which weights supply the labels? {#target-network}

The shared-feature example changed the label of a stored transition from $4.6$ to $5.77$ in one step. Replay alone leaves this problem in place. Standard DQN maintains two copies of the same predictor.

- The **online network** $Q_w$ chooses behavior actions and predicts the value of the recorded action for the loss. Gradient steps update $w$.
- The **target network** $Q_{w^-}$ supplies the successor scores. The superscript $-$ names a separate copy of the parameters. The algorithm periodically sets $w^-\leftarrow w$.

For each sampled row define

$$
y_i=\begin{cases}
r_i,& d_i=1,\\
r_i+\gamma\max_b Q_{w^-}(x'_i,b),& d_i=0.
\end{cases}
$$ {#eq-dqn-label}

The maximum uses only feasible actions at that row's successor. A terminal row needs no next-action lookup. With a fixed row and deterministic network evaluations, the standard DQN label stays fixed until the next copy, even while $w$ is changing. This is a longer period of stability than holding one label fixed during differentiation. A stable label can still be inaccurate.

### One gradient for a minibatch {#minibatch-gradient}

For $m$ sampled rows, compute all $y_i$ first. Let $Q_w(x_i,a_i)$ be the online prediction for the recorded action in row $i$. Average the half-squared losses,

$$
L(w)=\frac1{2m}\sum_{i=1}^m[Q_w(x_i,a_i)-y_i]^2.
$$

The gradient of a finite sum is the sum of the gradients. Apply the [fixed-label chain rule](#semi-gradient) to each term. The factor $2$ from differentiating the square cancels the $1/2$.

$$
\begin{aligned}
\nabla_w L(w)
&=\frac1m\sum_{i=1}^m
[Q_w(x_i,a_i)-y_i]\nabla_w Q_w(x_i,a_i),\\
w_{\rm new}&=w-\alpha\nabla_w L(w).
\end{aligned}
$$ {#eq-dqn-gradient}

Use the same initial $w$ for every term, then update **once**. Updating after each row would in general evaluate later gradients at different weights. No gradient step is applied to $w^-$.

### When the label changes {#copy-schedule}

Return to the shared corridor predictor $(w_1,w_1+w_2,w_2)$. Initialize both copies at $(2,2)^\top$, repeat just $(\mathrm A,\mathrm{go},1,\mathrm B,0)$, and use $\gamma=0.9$, $\alpha=1/2$. Let $n$ count **optimizer updates**, and copy after every $C=3$ updates.

The feature at the recorded pair is $(1,0)^\top$, so $w_2=w_2^-=2$ throughout. The initial label is $1+0.9\max\{4,2\}=4.6$. Until the first copy each step applies $w_1\leftarrow w_1+\tfrac12(4.6-w_1)$.

| Completed updates $n$ | Online $w_1$ | Target $w_1^-$ after any copy | Label for the **next** update |
|--:|:--|--:|--:|
| 0 | $2$ | $2$ | $4.6$ |
| 1 | $2+0.5(4.6-2)=3.3$ | $2$ | $4.6$ |
| 2 | $3.3+0.5(4.6-3.3)=3.95$ | $2$ | $4.6$ |
| 3 | $3.95+0.5(4.6-3.95)=4.275$ | $4.275$ | $6.6475$ |

The third update still uses $4.6$. **After** that update copy the new weights. The target scores at B become $(4.275+2,2)=(6.275,2)$, giving the next label $1+0.9(6.275)=6.6475$. Copying is an assignment. It does not perform another gradient step.

## Putting the DQN loop together {#dqn-loop}

Initialize online parameters $w$, copy $w^-\leftarrow w$, start with an empty finite buffer $D$ and set $n=0$. Choose an exploration rate $\epsilon$, step size $\alpha$, minibatch size $m$ no larger than the capacity, and positive integer copy period $C$. Reset the environment to obtain $x$.

For each interaction in the training budget, perform the following steps.

1. Select $a$ uniformly among feasible actions with probability $\epsilon$. Otherwise use a maximizer of $Q_w(x,\cdot)$.
2. Execute $a$. Store $(x,a,r,x',d)$ in $D$, discarding the oldest row if needed.
3. If $|D|\ge m$, sample $m$ whole rows uniformly without replacement within this minibatch. Form labels with @eq-dqn-label and take one online step using @eq-dqn-gradient. Then increment $n$. If $n$ is a multiple of $C$, copy the updated $w$ to $w^-$.
4. If the task terminated, reset to a new starting state. Otherwise continue at $x'$.

The interaction index $t$ counts environment steps, $i$ indexes a sampled row, and $n$ counts gradient steps. While the buffer is filling, $t$ can increase without any change in $n$. The lecture loop takes one learning step per interaction once enough rows are present. After training a greedy policy can select an action maximizing the final **online** scores.

### A complete two-row update {#minibatch-example}

To make the gradient visible, switch to a scalar linear predictor $Q_w(x,a)=w\phi(x,a)$ with features $1,2,1/2$ in the usual corridor pair order. Start with $w=w^-=2$, $\gamma=0.9$, $\alpha=0.1$ and $m=2$.

| Stored row | Online prediction | Fixed label | Derivative of prediction |
|:--|--:|:--|--:|
| $(\mathrm A,\mathrm{go},1,\mathrm B,0)$ | $2$ | $1+0.9\max\{4,1\}=4.6$ | $1$ |
| $(\mathrm B,\mathrm{left},4,\mathrm G,1)$ | $4$ | $4$ | $2$ |

The first row's successor scores are $w^-\cdot2=4$ and $w^-/2=1$. The second row terminates. Substituting the two errors and derivatives gives

$$
\begin{aligned}
\nabla_w L
&=\tfrac12[(2-4.6)\cdot1+(4-4)\cdot2]=-1.3,\\
w_{\rm new}&=2-0.1(-1.3)=2.13.
\end{aligned}
$$

Multiply the updated scalar by each feature to recover all predictions.

| Predictor | A, go | B, left | B, right |
|:--|--:|--:|--:|
| Online before | $2$ | $4$ | $1$ |
| Online after | $2.13$ | $4.26$ | $1.065$ |
| Target before copying | $2$ | $4$ | $1$ |

The left prediction moved even though its own error was zero, and the right prediction moved without a right row in the minibatch. Before a copy, row 1 still has label $4.6$. Copying now would give $1+0.9\max\{4.26,1.065\}=4.834$ on reuse.

### Terminal states and collection cutoffs {#termination}

Restart the scalar model at $w=2$ and take one row $(\mathrm B,\mathrm{right},3,\mathrm C,1)$ with $\alpha=0.2$. The target is $3$, the prediction is $w/2=1$, and its derivative is $1/2$. Hence $\nabla_w L=(1-3)/2=-1$ and $w_{\rm new}=2-0.2(-1)=2.2$.

Now suppose data collection stops after $(\mathrm A,\mathrm{go},1,\mathrm B,0)$ even though the task can continue from B. With target scores $(4,1)$ and $\gamma=0.9$, the label remains $4.6$. Ending a recording does not remove future rewards from the task. Keep the actual successor in the row, even if the next observation in the log comes from a reset. A deadline that is part of a finite-horizon task can instead be a genuine terminal boundary.

## What was learned in the game? {#evaluation}

In the Atari example of Mnih and colleagues (2015), four recent $84\times84$ grayscale frames supply motion cues that a single image can miss. Three convolutional layers apply learned filters to local image patches. A fully connected layer with 512 hidden units combines features. Hidden layers use the rectified linear function $z\mapsto\max\{0,z\}$. A linear output for each valid action predicts a return. A short frame history is a practical input representation and need not make every partially observed task Markov.

**Training loss** measures agreement with the current labels on the sampled rows. **Policy evaluation** measures rewards collected when the learned rule acts. To evaluate the policy, freeze learning, specify how actions are selected, and keep initial states, the reward scale, discounting and episode limits comparable. Report returns over multiple episodes and training runs. A small loss can coexist with poor decisions if the labels are inaccurate or some actions lack observations.

The Breakout experiment in Mnih et al. (2015), Extended Data Table 3, varied replay and the use of a target network. Each entry is the best validation score reported in this comparison with a budget of 10 million training frames. Scores sum the original game rewards without discounting. Training used discounted returns with rewards clipped to $-1,0,+1$.

| Training data | Current-network targets | Separate target network |
|:--|--:|--:|
| No replay | 3.17 | 10.16 |
| Replay | 240.73 | 316.81 |

Compare across a row to change the target mechanism, or down a column to change replay. The combination had the highest reported score in this experiment. This comparison is evidence for a particular game and protocol. It gives no general convergence guarantee.

## Maximization bias and Double DQN {#double-dqn}

A separate target network slows changes to the labels. In standard DQN that same copy both **selects** the largest successor estimate and **evaluates** the selected action. A large positive error can help an action win the comparison and then be passed into the target.

### Why a maximum can be biased {#maximization-bias}

Earlier we fixed the table and averaged over the environment's next outcome. Now fix a successor state and average over the random **estimates** at that state. Suppose two actions have true value $4$ each and their joint estimates follow this distribution.

| Probability | Left | Right | Maximum |
|--:|--:|--:|--:|
| $1/4$ | $3$ | $3$ | $3$ |
| $1/4$ | $3$ | $5$ | $5$ |
| $1/4$ | $5$ | $3$ | $5$ |
| $1/4$ | $5$ | $5$ | $5$ |

Each action has mean estimate $(3+3+5+5)/4=4$. The expected maximum is $(3+5+5+5)/4=4.5$. The maximum has upward bias $0.5$, even though both individual estimates are unbiased.

More generally, consider a finite set of integrable random scores $Z_b$. The maximum is integrable because $|\max_b Z_b|\le\sum_b |Z_b|$. Fix $b_*$ maximizing $\mathbb E[Z_b]$. On every realization the maximum dominates the score of this fixed action. Taking expectations preserves the inequality, so

$$
\mathbb E[\max_b Z_b]\ge\mathbb E[Z_{b_*}]
=\max_b\mathbb E[Z_b].
$$

The identity uses the choice of $b_*$. No independence assumption was needed. When each mean equals the corresponding true value, the right side is the true maximum. The inequality need not be strict, and it does not imply that every realized maximum overestimates the truth.

### Two choices of network for a single row {#double-target}

Double DQN, introduced by van Hasselt, Guez and Silver, uses the existing two networks differently. For a **nonterminal** row, use a fixed tie rule for the maximizing action. The selection is a choice made inside the target calculation.

$$
\begin{aligned}
\text{DQN}\qquad
a^-&\in\arg\max_b Q_{w^-}(x',b),\\
y_{\rm DQN}&=r+\gamma Q_{w^-}(x',a^-),\\[4pt]
\text{Double DQN}\qquad
\widehat a&\in\arg\max_b Q_w(x',b),\\
y_{\rm Double}&=r+\gamma Q_{w^-}(x',\widehat a).
\end{aligned}
$$

Double DQN uses the online network to choose the action and the target copy to read the score of **that same action**. Both methods still fit $Q_w(x,a)$ at the recorded current pair. For a terminal successor both set $y=r$, with no action selection.

Consider a new example with unknown true values, reward $1$ and $\gamma=0.9$.

| Successor scores | Left | Right |
|:--|--:|--:|
| Online $Q_w$ | $4$ | $1$ |
| Target $Q_{w^-}$ | $2$ | $5$ |

- DQN chooses right from the target row and uses its $5$. The label is $1+0.9(5)=5.5$.
- Double DQN chooses left from the online row and reads the left **target** value $2$. The label is $1+0.9(2)=2.8$.

For the same row and copies, $Q_{w^-}(x',\widehat a)\le\max_b Q_{w^-}(x',b)$ by definition. Multiplying by $\gamma\ge0$ and adding the same $r$ shows $y_{\rm Double}\le y_{\rm DQN}$. They coincide when the online-selected action also maximizes the target row. A smaller label need not be closer to the true backup.

Keep each computed label fixed while taking the minibatch gradient. Replay, exploratory actions, the loss and the copy schedule are unchanged. **Between** updates, a change of online ranking can change the Double DQN label even with $w^-$ fixed. For example, if the online scores above become $(4,6)$, the next selection switches to right and the new Double DQN label is $5.5$. Standard DQN's label stays at $5.5$ throughout. Because the two networks share a training history, their errors can be correlated. Double DQN can reduce maximization bias without eliminating it or guaranteeing convergence.

## What replay cannot reveal {#coverage}

Keep the distinction between the recorded action, a greedy next-action calculation and the choice of weights.

| Method | Predict the recorded pair with | Obtain the nonterminal continuation from | Change |
|:--|:--|:--|:--|
| Tabular Q-learning | Table | Maximum in the current successor row | One entry |
| One-network Q-learning | $Q_w$ | Maximum under $Q_w$ | Online weights |
| DQN | $Q_w$ | Maximum under $Q_{w^-}$ | Online weights using a replay batch |
| Double DQN | $Q_w$ | Online choice evaluated by $Q_{w^-}$ | Online weights using a replay batch |

Suppose every recorded transition starts at S, chooses safe, earns $1$ and terminates. A second action, new, has never been tried. Two deterministic environments agree with every record.

| Environment | Safe reward | New reward | Optimal action |
|:--|--:|--:|:--|
| 1 | $1$ | $0$ | Safe |
| 2 | $1$ | $3$ | New |

Both actions terminate, so each listed reward is also its action value. Feed the two learners the same data, initialization and random choices. Their first replay minibatches and labels agree. After the same update their parameters still agree. Repeating this argument shows that every replay-only computation can be identical in the two environments. A single resulting greedy decision cannot be optimal in both.

A shared parameter update may change the prediction for new, as @eq-shared-change shows. That change follows from the representation and observed errors. It supplies no observation of the missing reward. The [next note](linear-bandits.md) studies how uncertainty can guide decisions about which data to collect.

## Check your understanding {#check}

1. For a linear predictor the recorded feature is $(1,2)^\top$, the target minus prediction is $2$, and $\alpha=0.1$. Find the weight increment and the changes in predictions at features $(2,-1)^\top$ and $(0,1)^\top$.
2. A fresh run begins with an empty buffer, batch size $3$ and copy period $2$. With one interaction per step and the lecture loop, when is the first target copy after initialization? Which target parameters are used in that update?
3. For a nonterminal row let $r=0$, $\gamma=0.9$, online scores $(3,2)$ and target scores $(1,4)$. Find both labels. Which can change if only the online scores swap positions?
4. A sampled row has a terminal successor and zero prediction error. Can its prediction change after the minibatch step? Can its label change after copying?

<details>
<summary>Check your answers</summary>

1. The increment is $0.1(2)(1,2)^\top=(0.2,0.4)^\top$. Dotting with the two query features gives $2(0.2)-0.4=0$ and $0.4$. Only the first query is orthogonal to the update.
2. Interactions 1 and 2 only fill the buffer. Interaction 3 gives update 1, and interaction 4 gives update 2. Both use the initial target parameters. The copy occurs immediately after update 2.
3. DQN uses $0.9(4)=3.6$. Double DQN selects the first action and uses $0.9(1)=0.9$. Swapping the online scores switches the Double DQN selection to the second action, giving $3.6$. The DQN label stays fixed.
4. This row contributes zero gradient, but other rows can change shared parameters and hence its prediction. Its terminal label is the observed reward, independent of either network.

</details>

[Lecture 9 slides](../materials/slides/DPRL_lec09_q_learning_to_dqn.pdf) · [Previous: Learning from experience](learning-from-experience.md) · [All course notes](index.md) · [Next: Exploration in linear bandits](linear-bandits.md)
