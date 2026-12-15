# Agentic root cause analysis of regression failures

A regression investigation asks which change caused previously working behavior to fail, how the change produced the observed symptom, and what evidence would rule out competing explanations. An agent can choose which logs to inspect, which revisions to compare and which experiment to run next. Its most useful output is a diagnosis another engineer can reproduce.

**A passing patch is weak evidence of correct localization.** In one study of 83 historical Python regressions, the same agent configuration repaired 57 cases but identified the exact set of causal lines in only 17. The researchers evaluated the tasks independently. These counts do not reveal how often a successful repair coincided with a correct diagnosis.

## What to measure

| Task | Question | Evidence |
| --- | --- | --- |
| Triage | Which failures likely share a cause? | Failure signatures, affected configurations and confirmed issue links |
| Localization | Where did behavior first change? | A reproducible revision boundary, changed lines or a signal transition |
| Explanation | How did the change cause the failure? | A trace connecting the change to the symptom and a test of a competing hypothesis |
| Repair | Does the proposed change restore behavior? | Independent checks that fail before the patch and pass afterward |
| Confirmation | Does the original failure return? | Later runs with comparable exposure to the triggering conditions |

## Software regression evidence

### Controlled historical replay

[Shi et al., EReg-Factory (October 2026)](https://borowiecki.dev/pdf/2610.25308) selected 83 instances from 11 Python projects. Claude Code 2.1.233 with GPT-5.6 Sol at medium effort achieved **20.5% exact root-line recovery** (17/83) and **68.7% repair success** (57/83). Each task allowed 100 main requests, a 262,144-token context and 8,192 output tokens per request. Localization had two hours plus limited output-format recovery. Repair had four hours and a symptom description.

Exact matching penalizes a diagnosis that includes extra lines or misses part of a multi-line cause. Test-based repair can accept an alternative implementation. The different inputs, time limits and scoring rules make the gap informative about task design, but it does not measure the effect of giving the agent more time.

### Industrial experience

- [Atlow et al. (9 December 2026)](https://arxiv.org/abs/2612.14604) tracked 441 distinct test/error pairs targeted for repair. Engineers merged 186 of 280 proposed pull requests covering 220 failures. By 11 October, the authors' recurrence rule confirmed 154 fixes, 18 failures had recurred and 48 needed more runs. The production pipeline changed diagnosis models from Claude Opus 4.8 to GPT-6 Sol with a Sonnet 4.6 fallback and used a separate commercial coding agent. These are operational outcomes under varying conditions. Counting only merged changes would hide failed attempts and unresolved cases.
- [WhoBrokeMyTest (ACM womENcourage, 2025)](https://womencourage.acm.org/2025/wp-content/uploads/2025/12/WhoBrokeMyTest-_-An-AI-Agent-for-Test-Failure-Analysis.pdf) combines test results, repository access and version history. The authors estimate that cross-team investigations could fall from 2–3 hours to 5–10 minutes. Their baseline came from eight months of time logs for six developers. Treat the estimate as a local projection.
- [Jansson et al., Westermo (18 September 2026)](https://arxiv.org/abs/2609.21843) compared a single agent with an orchestrated team using test metadata and logs. Six practitioners assessed reports from two scenarios. Across 120 executions the single agent was faster and cheaper, with no consistent perceived quality advantage for either architecture. Repeating two cases measures variability over runs while leaving generalization uncertain.

## Hardware verification

A simulation mismatch may originate in the design under test, stimulus, reference model, scoreboard or configuration. A failed SystemVerilog assertion can also expose an incorrect property or missing environmental assumption. Each source supplies different evidence.

| Study | Evidence and method | Interpretation |
| --- | --- | --- |
| [Samsung, Choi et al., DVCon](https://dvcon-proceedings.org/wp-content/uploads/submission_54.pdf) | User, block and central regression tiers share issue records. Failure signatures and similarity checks help identify previously reported issues. | Useful for routing and avoiding duplicate investigations. A signature match still needs causal confirmation. |
| [FVDebug, Bai et al. (2025)](https://arxiv.org/abs/2510.15906) | A causal graph links formal counterexample events to RTL. The system ranks hypotheses and generates candidate fixes. | On 38 SVA-Eval-Human cases with o3-mini, fix pass@1 was **71.1%** and pass@5 was **86.8%**. These measure repair under different candidate budgets. |
| [RTLDetective, Javidnia et al. (23 November 2026)](https://arxiv.org/abs/2611.31709) | A localizer probes predicted intermediate values in simulation using waveform evidence and signal dependencies. A second agent proposes RTL edits. | The authors report **86.1% fixes on MEIC**. The abstract does not establish a comparable model and retry budget. This result cannot rank the method against FVDebug. |
| [HWE-Bench (April 2026)](https://arxiv.org/abs/2604.14709) | The paper evaluates historical bug reports from six Verilog/SystemVerilog and Chisel projects with containerized simulation. | GPT-5.4 xhigh with Codex CLI resolved **295/417 (70.7%)** under a six-hour, 500-iteration cap per task. The aggregate spans languages and measures repair. It gives no SystemVerilog-only RCA rate. |

The [proposed HWE-Bench RCA experiment](hwe-bench.md#proposed-regression-rca-experiment) records the diagnosis before any edits and tests its predictions through replay.

### Domain-specific agent post-training

[OriGent (November 2026)](origent.md) automatically constructs executable environments from historical hardware pull requests and post-trains a compact MoE model on teacher trajectories and test-based RL. It reports 74.2% repair success on HWE-Bench v1.1 versus 40.8% for the base model. The pipeline suggests a possible approach to training agents on historical regression evidence, but the reported reward verifies repair, not diagnosis. RCA training would need separately validated localization and explanations.

### VHDL evidence and gaps

[VHDLSuite (11 June 2026)](https://arxiv.org/abs/2606.13735) evaluates specification-to-VHDL generation against simulation testbenches on over 200 problems. [VGEN](https://github.com/ASU-VGEN/vgen) includes an agent that reads Questa vcom errors, edits source and recompiles. [Wotawa's VHDLDIAG](https://citeseerx.ist.psu.edu/document?doi=fa8bde2d978798a8ca282ffece906e3b4115f7bb&repid=rep1&type=pdf) provides a classical model-based approach to fault localization.

The reviewed sources leave an open question. How often can an LLM agent use a failing functional simulation and repository history to identify the responsible VHDL change and explain its effect? Compilation success alone cannot answer this question.

## Recommended investigation workflow

1. **Freeze the evidence.** Record the last passing and first observed failing builds, tool versions, dependencies, test inputs and seeds. For RTL, preserve the elaborated configuration, clock and reset conditions, assertion settings and simulator options.
2. **Reproduce the difference.** Replay both revisions with the same stimulus. If results vary, estimate recurrence before bisecting. Check for changes to the test and environment alongside product changes.
3. **Find the earliest meaningful divergence.** Compare stack traces and intermediate state for software. For RTL, align transactions and clock edges, then trace backward from the first mismatch through the logic that drives it. In VHDL, compare observations at corresponding delta cycles.
4. **Try to disprove the leading hypothesis.** Predict what should change if a suspect edit is reverted in an isolated checkout. Keep the original checker fixed. Report any competing explanations that remain plausible.
5. **Validate independently.** Run the original reproducer, adjacent cases and held-out tests. For formal checks, inspect assumptions and property coverage to guard against a vacuous pass. Keep diagnosis and patch review separate.

### Example of a delayed mismatch

Suppose a scoreboard reports incorrect output data at cycle 143. The first difference between passing and failing traces occurs at cycle 139, when the new design advances a FIFO read pointer while the receiver is stalled. The interface specification permits a transfer only when both valid and ready are high.

An agent can predict that restoring the transfer condition will keep the pointer stable throughout the stall and eliminate the later mismatch. Replay the original seed with that edit, then vary the stall length and test back-to-back transfers. If the pointer now agrees but the mismatch persists, the explanation is incomplete. This is an illustrative scenario.

### Evaluating a deployment

Start with one tool-enabled agent. Compare it with an orchestrated team on the same historical failures, with identical tool access, time and cost limits. Hide future fixes and issue resolutions. Split cases chronologically and group duplicates by root cause to prevent leakage. Include infrastructure failures and cases where the available evidence is insufficient.

Report top-k localization, engineer-verified explanations, false attributions, abstentions, time to actionable diagnosis and cost per confirmed case. Track repair success and recurrence separately. Preserve the evidence behind every claim so reviewers can distinguish a reproduced cause from a plausible guess.

See also [SystemVerilog](systemverilog.md), [evaluation methods](../evaluation/methods.md) and [multi-agent systems](../architectures/multi-agent.md).

*Sources checked 2026-12-13. Numerical results are author-reported and have not been independently reproduced here.*
