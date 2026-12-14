---
title: Course notes
sidebar: notes
body-classes: course-notes
toc: false
---

Start with the question you want to answer. Each chapter follows a lecture and includes the assumptions, derivations and examples needed to reconstruct the argument on paper. Lectures 7 and 12 were labs. The numbering below follows the classroom sequence.

**Where to start when reviewing**

- **What is random, and what am I conditioning on?** Trace a reward from the [Bellman expectation equation](value-functions.md#deriving-the-bellman-expectation-equations) to the [mean of a TD target](learning-from-experience.md#td-target-mean) and the [conditional score identity](reinforce-and-ppo.md#zero-score).
- **Why is a policy optimal?** Compare the [fixed-point argument](bellman-operators.md#optimality) to [backward induction with a deadline](finite-horizon-dp-and-online-planning.md#thm-finite-optimality). Then ask which comparison has to survive in a proof of [optimism](linear-mdps-and-policy-gradients.md#optimism).
- **What changes when we fit a function?** Compare [fitting errors](function-approximation-and-lsvi.md#error-bounds), [a fixed target in Q-learning](q-learning-to-dqn.md#semi-gradient) and [a frozen PPO batch](reinforce-and-ppo.md#frozen-batch).

## Dynamic programming

- **[Sequential decisions and Markov decision processes](sequential-decisions.md)** · Lecture 1

   How actions affect future choices; states, transitions, rewards, and policies; the distinction between planning and learning.

- **[Returns, value functions, and Bellman equations](value-functions.md)** · Lecture 2

   How to evaluate long-term consequences, derive the policy Bellman equations, and interpret state and action values through a worked example.

- **[Bellman operators, fixed points, and optimal policies](bellman-operators.md)** · Lecture 3

   How monotonicity and contraction give unique solutions, why a greedy policy attains the optimal return, and how residuals bound value error.

- **[Value iteration and policy iteration](value-and-policy-iteration.md)** · Lecture 4

   How to compute values and policies with a known model, certify the accuracy of a result, and understand the guarantees of exact policy iteration.

- **[Finite-horizon DP and online planning](finite-horizon-dp-and-online-planning.md)** · Lecture 5

   How a deadline leads to backward induction, how online search focuses computation on the current decision, and how simulated returns support Monte Carlo tree search.

- **[Function approximation and least-squares value iteration](function-approximation-and-lsvi.md)** · Lecture 6

   How features replace value tables, how least squares fits Bellman targets, and how representation, data coverage, and Bellman completeness affect the resulting values and policies.

## Reinforcement learning

- **[Learning from experience](learning-from-experience.md)** · Lecture 8

   Trace first-visit and every-visit returns. Compare Monte Carlo with TD, then follow SARSA and Q-learning through the same observations.

- **[From Q-learning to DQN](q-learning-to-dqn.md)** · Lecture 9

   Differentiate one squared error, track changes to shared predictions and identify which network selects and evaluates the next action.

- **[Exploration in linear bandits](linear-bandits.md)** · Lecture 10

    Turn uncertainty about a parameter into an upper bound for one arm. Follow the chosen arms from a one-round comparison to a cumulative regret bound.

- **[Linear MDPs and policy gradients](linear-mdps-and-policy-gradients.md)** · Lecture 11

    Carry uncertainty back through several decisions with LSVI-UCB. Then change the object being learned and differentiate the return of a parameterized policy.

- **[REINFORCE and PPO](reinforce-and-ppo.md)** · Lecture 13

    Explain why past rewards can be removed, distinguish a sampled weight from a true advantage, and trace two updates on the same batch. Locate the approximation in the performance argument.

The [schedule](../schedule.md) lists each session and its available materials. See [resources](../resources.md) for complementary readings.
