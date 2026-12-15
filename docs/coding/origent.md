# OriGent: post-training hardware engineering agents

OriGent is an open-weight hardware engineering agent and a framework for constructing executable training tasks from historical hardware repository changes. Cui, Zhou and Zhuo describe the method in [*OriGent: Post-Training Hardware Engineering Agents through Scalable Environment Synthesis*](https://arxiv.org/abs/2611.38637) (28 November 2026; release 1 December 2026).

Its central contribution is the scalable construction of environments in which an agent can investigate a real defect, modify files, run builds and simulations, and receive test-based feedback. The authors post-train Qwen3.6-35B-A3B without increasing its parameter count.

## Environment synthesis

The pipeline starts with roughly 25,000 candidate merged pull requests from 90 public repositories spanning RTL design and IP, verification, hardware DSLs, EDA software and firmware. It produces 18,257 executable tasks. Of these, 11,024 task definitions are released: 8,861 for supervised fine-tuning (SFT) and 2,163 for reinforcement learning (RL).

The framework separates reusable toolchain configuration (148 profiles) from the setup required for a particular historical revision. Codex agents assist with profile construction, task configuration and problem-statement generation. For each accepted task:

1. Restore the pre-fix repository revision and prepare the build and simulation dependencies.
2. Separate the reference repair from test changes and construct a reproducer.
3. Identify regression checks that already pass at the baseline.
4. Execute both sets of checks on the baseline and the reference repair in fresh containers.
5. Produce and review a problem description grounded in the verified behavior.

| Verification | Pre-fix revision | Reference repair |
| --- | --- | --- |
| Target test | Fail with expected signature | Pass |
| Regression tests | Pass | Pass |

A candidate agent patch can differ from the original developer's patch, provided it satisfies the verifier. These checks are stronger than text matching but do not establish exhaustive functional correctness.

```mermaid
flowchart TD
    A[Historical merged pull requests] --> B[Reusable toolchain profiles]
    A --> C[Pre-fix snapshots and reference repairs]
    B --> D[Executable task environments]
    C --> D
    D --> E[Independent target and regression checks]
    E --> F[Verified problem statements]
    F --> G[SFT repositories]
    F --> H[Separate RL repositories]
    G --> I[Teacher trajectories and SFT]
    I --> J[Online GRPO]
    H --> J
    J --> K[Evaluation on held-out HWE-Bench repositories]
```

See the [environment synthesis guide](https://github.com/Henry-Jessie/origent/blob/main/docs/environment-synthesis.md) for the validation contract and repository onboarding process.

## Supervised fine-tuning

DeepSeek-V4.1 Flash acts as the teacher in OpenCode. Successful trajectories include the problem, model actions, tool calls, observations, edits and iterative debugging steps. Attempts are retained only if their final patch passes the required checks and satisfies trajectory-quality filters.

The student learns an engineering workflow, not merely a mapping from a bug description to a final patch. Long-context training also teaches it to manage lengthy sessions: OpenCode context-compaction summaries are supervised separately in the original training run. Ordinary compilation or simulation failures can remain in successful trajectories because learning to recover from them is valuable.

| SFT setting | Reported value |
| --- | --- |
| Student | Qwen3.6-35B-A3B |
| Teacher | DeepSeek-V4.1 Flash |
| Released trajectories | 8,447 |
| Maximum sequence length | 262,144 tokens |
| Original training | 3 epochs, 906 updates |
| Learning rate | Cosine decay from 1e-5 to 1e-6 |

The public SFT data omit raw pre-compaction databases needed to reconstruct the original standalone summary samples, so direct training on the released JSONL is not identical to the original run. See the [SFT guide](https://github.com/Henry-Jessie/origent/blob/main/docs/sft-training.md).

## Online reinforcement learning

Starting from OriGent-SFT, the authors apply synchronous Group Relative Policy Optimization (GRPO) to a separate pool of 2,163 tasks from 23 repositories. The tasks are difficulty-screened using Qwen3.6-27B and GLM-5.3 so that the agent receives useful learning signals.

The current model repeatedly solves the same engineering task through OpenCode in isolated execution environments. The verifier assigns a binary reward based on the submitted patch. The training algorithm compares the outcomes within a group of eight rollouts and adjusts model weights to favor relatively successful behavior.

For example, if three of eight attempts pass, the mean reward is 0.375. In the simplified mean-centered advantage used to illustrate the reported no-standard-deviation-normalization configuration, a passing attempt has advantage +0.625 and a failing one -0.375. Groups with uniform outcomes are discarded and resampled. This example omits the token-level policy loss, clipping and masking used in actual training.

| RL setting | Reported value |
| --- | --- |
| Training tasks | 2,163 |
| Rollouts per group | 8 |
| Mixed-outcome groups per optimization update | 64 |
| Retained trajectories per update | 512 |
| Updates | 51 |
| Learning rate | 1e-6 |
| Training hardware | 64 NVIDIA H100 GPUs |
| Concurrent execution sandboxes | 256 |

Miles manages training, SGLang serves inference and Harbor manages agent environments and verification. Synchronous execution limits policy staleness. The implementation also freezes the MoE router and replays expert routing during training. See the [online RL guide](https://github.com/Henry-Jessie/origent/blob/main/docs/rl-training.md).

## HWE-Bench v1.1 results

See [HWE-Bench](hwe-bench.md) for the evaluation protocol, changes to hidden tests and the original study’s failure analysis.

The evaluation comprises 417 historical repair tasks from six repositories. SFT, RL and evaluation repositories are mutually disjoint. The base, SFT and RL variants use OpenCode 1.18.22, a 256K context window, up to 64K output tokens per turn and a six-hour wall-clock limit per task. SFT and RL are three-run means; the base result is not a three-run mean.

| Model | Resolved tasks | Resolve rate |
| --- | ---: | ---: |
| Qwen3.6-35B-A3B | 170/417 | 40.8% |
| OriGent-SFT | 278.7/417 | 66.8% |
| OriGent-RL | 309.3/417 | 74.2% |

SFT contributes +26.0 percentage points; RL adds +7.4 points, for +33.4 points overall (approximately 81.9% relative improvement over the rounded base rate). SFT runs resolve 272, 285 and 279 tasks; RL runs resolve 311, 312 and 305.

### Results by repository

| Repository | Tasks | Base | SFT | RL |
| --- | ---: | ---: | ---: | ---: |
| Ibex | 35 | 40.0% | 70.5% | 77.1% |
| CVA6 | 35 | 68.6% | 85.7% | 85.7% |
| Caliptra | 16 | 43.8% | 87.5% | 85.4% |
| Rocket Chip | 32 | 34.4% | 65.6% | 70.8% |
| XiangShan | 54 | 31.5% | 66.0% | 71.6% |
| OpenTitan | 245 | 39.6% | 62.6% | 72.4% |
| Overall | 417 | 40.8% | 66.8% | 74.2% |

### Frontier reference results (December 2026 snapshot)

| Model | HWE-Bench v1.1 resolve rate |
| --- | ---: |
| Claude Opus 5.5 Max | 99.0% |
| GPT-6.1 Sol Max | 97.1% |
| GPT-6 Astra Max | 97.1% |
| GPT-6 Sol Max | 93.5% |
| Kimi K3.1 Pro | 92.6% |
| DeepSeek-V4.1 Flash | 92.6% |
| GLM-5.3 | 90.4% |
| OriGent-RL | 74.2% |

These are complete agent-system comparisons, not a controlled comparison of model weights: frontier systems use their respective harnesses (Claude Code, Codex CLI, Kimi Code, DeepSeek Harness or OpenCode), and their inference budgets need not match. The source is paper Table 2 and the [HWE-Bench v1.1 release notes](https://pku-liang.github.io/hwe-bench/v1.1.html). Do not combine these scores with v1.0 results or treat them as SystemVerilog-only scores.

## Deployment and limitations

Qwen3.6-35B-A3B uses a mixture-of-experts architecture with approximately 35 billion total and three billion active parameters per token. Each released BF16 checkpoint occupies about 67 GiB. Active parameter count is not total storage or runtime-memory demand; context caches and inference infrastructure require additional memory. The compact active model makes private deployment worth investigating, but no cost or latency advantage over frontier systems is established by these results.

- The benchmark is dominated by OpenTitan (245 of 417 cases), and covers real hardware-related repairs rather than a representative sample of all industrial RTL work.
- Passing finite tests does not prove complete correctness or correct identification of the original cause.
- Repository-disjoint post-training evaluation reduces direct training-task overlap but does not rule out prior exposure in foundation-model pretraining.
- Repeated checkpoint evaluation on the same benchmark is not an independent final test of generalization.
- Evaluation allows long sessions; score alone does not establish practical turnaround times or costs.
- The released code is adapted from the original internal infrastructure. Some training artifacts and orchestration are unavailable, and full reproduction may require substantial compute and licensed EDA infrastructure.

## Relevance to regression root cause analysis

The mechanism suggests a way to develop private agents using historical regression logs, simulation traces, confirmed diagnoses, relevant code revisions, developer fixes and replayable checks. For RTL, waveform and assertion evidence could support experiments that distinguish competing explanations. This is a proposed adaptation, not a validated OriGent capability.

A diagnosis-oriented verifier should separately assess causal localization, consistency with observed evidence, reproducibility of the causal explanation and patch correctness. A fix that passes tests can still be based on an incorrect diagnosis. See [Regression failure analysis](regression-analysis.md) and [SystemVerilog](systemverilog.md).

## References and artifacts

- [Cui, Zhou and Zhuo, OriGent (arXiv:2611.38637)](https://arxiv.org/abs/2611.38637) — submitted 28 November 2026.
- [OriGent source code and release documentation](https://github.com/Henry-Jessie/origent) — release 1 December 2026.
- [OriGent project site](https://henry-jessie.github.io/origent/).
- [OriGent-RL model weights](https://huggingface.co/henryen/OriGent-RL) and [OriGent-SFT model weights](https://huggingface.co/henryen/OriGent-SFT).
- [SFT data](https://huggingface.co/datasets/henryen/OriGent-SFT-Data) and [RL data and environments](https://huggingface.co/datasets/henryen/OriGent-RL-Data).
- [HWE-Bench repository](https://github.com/pku-liang/hwe-bench) and [original HWE-Bench paper](https://arxiv.org/abs/2604.14709).

*Sources checked 2026-12-15. All empirical results are author-reported and have not been independently reproduced here.*
