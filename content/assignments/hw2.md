---
title: "Assignment 2: Reinforcement learning"
subtitle: Is it worth calibrating the machine?
body-classes: course-assignments
sidebar: false
toc: true
---

[Back to assignments](../assignments.md)

A workshop can start production immediately or spend time calibrating a machine to try a new process on the next shift. What can the operator learn from past orders if no one has tried the new process yet? You will use the same workshop to compare learning methods, decide when to explore, and work through two PPO updates by hand. The PDF gives all the workshop rules on page 2. You can start without Assignment 1.

## Download {#materials}

- **[Download the student materials (ZIP)](../materials/assignments/assignment-02/student-materials.zip)** — the English assignment PDF, optional Lean starter project, and README.
- **[Read the assignment PDF](../materials/assignments/assignment-02/assignment_en.pdf)** — all required questions, hints, course-note links, and the optional Lean appendix.

## Deadline and submission {#submission}

| Item | Requirement |
|:--|:--|
| Released | December 15, 2026 |
| Deadline | **Tuesday, December 29, 2026, 09:50, before class (China Standard Time, UTC+8)** |
| Submission | Upload **one PDF** to [网络学堂 (Web Learning)](https://learn.tsinghua.edu.cn/) |
| Required work | Problems 1–5 (18 subquestions, 100 points). No programming is required. |
| Format | Typed answers or clear handwritten scans, with problem and subpart labels |
| Estimated work | About 7–10 hours, including review and writing |
| Optional Lean activity | Ungraded, with no submission required. Allow extra time for setup and practice. |

Show your equations, intermediate calculations, and the reasons for each proof step. Try each part yourself before reading its purple hint or consulting notes or tools. Acknowledge substantial assistance and write explanations you can reproduce independently. The PDF gives the full instructions.

## Topics {#learning-goals}

| Problem | Points | What you will work on |
|:----------------|----:|:-------------------------------|
| 1. Evaluating a fixed policy | 18 | Compare Monte Carlo and temporal-difference estimates and work out when each target becomes available. |
| 2. Learning which action to take | 20 | Compare SARSA, Q-learning, DQN, and Double DQN on the same transition. Explain what replay can tell you about an untried action. |
| 3. Is it worth trying the new process? | 27 | Derive a regret bound for LinUCB and use LSVI-UCB to decide whether to calibrate the machine. |
| 4. Improving a policy directly | 16 | Derive the policy gradient and compare three ways to assign credit to actions in a single order. |
| 5. Reusing a batch with PPO | 19 | Analyze the clipped objective, calculate two policy updates, and identify which quantities should stay fixed. |

In the **first week**, complete Problems 1 and 2 and parts 3(a)–(c). In the **second week**, start with the workshop calculation in 3(d), then complete Problems 4 and 5. To prepare for the closed-book written final examination, try reconstructing the hardest step of each proof with your notes closed. Lean is not part of the exam.

For assignment questions, contact [Zhengyu Ye](mailto:zy-ye20@mails.tsinghua.edu.cn).
