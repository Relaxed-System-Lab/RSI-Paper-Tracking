# AutoClimb: Recursive Rubric Self-Improvement for Long-Horizon Agents

[Original report at the reviewed GitHub commit](https://github.com/facebookresearch/RAM/blob/83eefc1b411c0cf1f29e4abd802fb74e8ab185bb/projects/autoclimb/README.md) · 2026-12-23 · No verified arXiv ID

A coding agent that always runs tests can satisfy a fixed rubric even when it never fixes the bug. Once both good and bad attempts meet that criterion, it stops telling the learner which behaviors to reinforce. **AutoClimb revises the scoring criteria as the policy changes.** One model executes the task, judges completed attempts and writes new criteria. Verified outcomes provide an independent check on those revisions (Figs. 1–3).

## Two loops sharing one model

| Field | Policy training | Rubric revision |
|---|---|---|
| **Improvement target** | Change the agent’s weights to improve long-horizon decisions. | Change the natural-language criteria used to give partial credit. |
| **Observation** | The actor sees the task and environment, not the rubric. The judge sees the rubric and numbered transcript, plus domain evidence such as tests and a reference patch for coding. | Starting from handwritten criteria, the generator reads the current rubric, task and contrasting attempts. A rolling buffer stores outcomes and rubric scores with each trajectory. |
| **Action space** | Sample several attempts per prompt. The judge awards each whole trajectory a score from 0 to 1. | Add, remove, refine, split or merge criteria, subject to a maximum count. The generator cannot redefine the task verifier. |
| **Reward signal** | Add a weighted rubric score to the externally checked outcome only in groups whose outcomes differ. Auto post-training uses a continuous benchmark score, zeroed for rule violations. | On a balanced buffer sample, compute mean rubric score for successes minus that for failures within each prompt, then average the gaps. |
| **Optimization method** | GRPO normalizes these combined rewards within the prompt group and updates the shared policy. | Every N rollout steps, select the top k groups by outcome variability. Generate one revision per group, then merge the proposals in a second call. Accept only a strictly larger success–failure gap. |
| **Persistent state** | Updated weights serve all three roles and generate the next experiences. | Retain the winning text and rolling history. Rejection leaves the previous rubric in use. |

**Why two different tests?** The generator is asked to spread out rubric scores. Variance alone might reward arbitrary distinctions. The acceptance rule checks the direction of that spread against actual success, without requiring human labels for each intermediate action (pp. 3–4).

## What changed in practice

**Report example (Fig. 5, p. 7).** In computer use, the rubric grew from 401 tokens to 15,754 by version 23. With no instruction to shorten it, the next merge condensed it to 1,922 tokens. It passed the same separation test and replaced the long rubric. Held-out CUA-Gym Avg@8 did not fall at that transition. In four coding runs, new or revised text made up 70–98% of the final rubric (Fig. 8).

## Tests against a fixed rubric

- **Coding:** Qwen3.5-27B averaged 53.57 across four Avg@8 benchmarks, versus 51.12 with a static rubric and 51.49 with outcome-only RL. On held-out SWE-Gym alone, static narrowly led 40.11 to 40.05 (Table 1).
- **Auto post-training:** Qwen3.8-27B scored 38.67 versus 33.96 static and 30.81 outcome-only over 48 ten-hour tasks, half out of domain. Relative to 19.77 before RL, the gains were 18.90 versus 11.04 points. The reported 1.7× compares gains, not final scores (Fig. 6).

**Boundary.** The policy and rubric evolve; the selection rule remains fixed. Better separation on the buffer is a proxy, not a guarantee of improved policy learning. The report does not establish disjoint proposal and gate samples or equal total compute after judging and revision.
