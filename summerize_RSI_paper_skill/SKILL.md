---
name: summarize-rsi-paper
description: Explain the key innovations of recursive self-improvement (RSI) papers, how they are implemented, and what evidence supports them. Use for contribution summaries, mechanism walkthroughs, and comparisons of self-improving agents, models, harnesses, infrastructure, and RSI benchmarks.
---

# Summarize an RSI paper

Lead with **what is new and why it works**. Use the RSI fields to explain the contribution, not as a substitute for it. A reader should be able to distinguish this paper from its closest alternative and sketch a minimal implementation.

## Identify the innovations

Read the contribution claims against the method, figures, algorithms, evaluation protocol, ablations, and relevant appendices. Cite the most useful sections, figures, or tables. If only an excerpt is available, bound the claims to it.

Open with the closest approach's limitation, the paper's central insight, and what the evidence establishes. Identify whether the contribution is a method, system, benchmark, finding, or proposal. Scope the headline to the measured outcome: if only one participant or artifact improved, do not claim the whole team or the improver itself got better.

For each major innovation, connect **limitation → new idea → implementation → evidence**. Ask what would revert to ordinary practice if that change were removed. Separate inherited tools from the new decision rule, representation, or way of combining them. Explain a novel interaction between components even when neither is new alone.

## Show how it runs

Reconstruct the shortest end-to-end path in execution order. Start from the seed or parent; identify who reads which artifact, proposes what change, executes and checks it, and decides what to retain, retry, or discard. Show which output becomes the next input, when the process stops, and where humans intervene. Explain the mechanism behind algorithm names. Include implementation details that change the interpretation:

- **Search, memory, or harnesses:** How are parents or memories retrieved? What is edited, written back, or pruned? When does a later run consume it?
- **Training, data, or evaluators:** Separate data construction, training, and deployment. Which turns or parameters receive updates? Which checkpoints reset? If a judge evolves, what independent check remains?
- **Systems or agent teams:** Who assigns work, what runs concurrently, how are conflicts resolved, and what state can actually be restored? Distinguish faster experiments from a faster final system.
- **Autonomous research:** How are hypotheses generated, experiments prioritized, and results used to choose the next investigation? Separate novelty judgments from empirical validation.

Use only the relevant questions. For extended reports, explain the major innovations in each study or module and how they interact, if they do. Do not turn separate studies into one pipeline.

## Account for actual improvement loops

Identify a loop by tracing feedback to a subsequent decision or update. Separate nested loops with different actors, targets, or update rules and explain their handoff. Memory stores, schedulers, runtimes, and verifiers can be central innovations without being independent optimizers. Describe them where they affect the procedure.

Make these six labels visible for each consequential loop, using compact bullets or a table. Describe **the act of improving the system**, not merely solving its task.

| Field | What the reader should learn |
|---|---|
| **Improvement target** | Who is the improver? Which artifact, behavior, or improvement procedure is it trying to change, and to what end? |
| **Observation** | What does this actor see before acting, in what form and from whom? Separate current inputs, retrieved history, private evaluator information, and logs the actor never receives. |
| **Action space** | Which operations are allowed and what stays fixed? Give a representative move. Distinguish calling a tool from editing the tool-selection rule. For central operators, give inputs, outputs, and whether learned, prompted, or hand-coded. |
| **Reward signal** | Who scores what, and how is it used? Separate training losses, selection criteria, hard constraints, diagnostic feedback, and reporting-only metrics. A score becomes an observation only if returned. Preserve multiple objectives; do not invent a scalar reward. |
| **Optimization method** | How are proposals generated, compared, and accepted or rejected? Explain credit assignment, the actual update rule, and any rollback. An LLM proposer is not a selection rule; an inner training algorithm need not be the outer optimizer. |
| **Persistent state** | What survives, where, and for how long? Say how the next round uses the retained artifact, what resets, and whether failures remain available as evidence even when rejected as parents. |

For a **benchmark**, explain the protocol, allowed edits, visible feedback, hidden evaluation, and which optimizer choices belong to entrants. Distinguish researcher interventions from autonomous updates. For a study or proposal without an implemented loop, explain the intervention or proposed mechanism instead of forcing a table. Use “not prescribed,” “not reported,” or “not applicable” as appropriate. For ambiguous cases, consult [contrast cases](references/contrast-cases.md).

## Demonstrate and test the claim

- **Trace one concrete change.** Prefer a paper-reported example: starting state or failure → diagnosis → edit → check → accept/reject → effect on the next decision. For a benchmark, trace an attempt through its evaluator. Label adapted or hypothetical illustrations and never invent measured outcomes.
- **Match evidence to each innovation.** Give the closest comparison, metric, baseline, split, and relevant budget. Prefer a frozen component, first-round result, or matched continuation over a headline gain. Check whether later rounds beat the first useful edit, whether evaluation tasks guided selection, and whether costs include rejected trials. If only the whole system was tested, say which effects remain unisolated.
- **Close with the boundary.** State whether the system improves a target, changes its own improvement procedure, or only refines the current answer. Identify the most consequential constraint on further improvement. Repeated calls alone do not demonstrate recursion.

Keep the answer proportional. Let one worked trace explain the procedure when possible. Use a diagram, equation, or pseudocode only if it clarifies a decision or handoff. Avoid repeating the same mechanism in prose, a table, and a diagram.

**Final check:** Can the reader explain what is new, why it matters, how to implement the key change, what the next round inherits, and which evidence supports that specific claim? If a necessary detail is absent from the paper, name the gap instead of guessing.
