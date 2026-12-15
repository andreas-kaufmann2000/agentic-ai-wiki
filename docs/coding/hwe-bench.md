# HWE-Bench

HWE-Bench measures whether a coding agent can repair a historical hardware bug in a full repository. The agent receives a problem statement and a working environment. A hidden test checks the resulting patch. **A passing patch answers a repair question.** Establishing that the agent can explain the cause of a regression requires a separate evaluation.

Fan Cui, Hongyuan Hou, Zizhang Luo, Chenyun Yin and Yun Liang introduced the benchmark in April 2026. Their [paper](https://arxiv.org/abs/2604.14709) reports **v1.0** results. The [November revision](#what-changed-in-v11) changed how many patches are judged.

## Tasks and verification

The authors selected 417 historical pull requests across six projects. Verilog and SystemVerilog projects account for 331 tasks (79.4%). OpenTitan alone contributes 245 (58.8%), so its bug distribution strongly influences the overall score. The dataset contains no VHDL projects.

| Project | Design | Language | Simulator | Tasks | Repository lines |
| --- | --- | --- | --- | ---: | ---: |
| OpenTitan | Security SoC | Verilog/SystemVerilog | VCS | 245 | 1,540,000 |
| Ibex | RISC-V core | Verilog/SystemVerilog | Verilator | 35 | 551,000 |
| CVA6 | RISC-V core | Verilog/SystemVerilog | Verilator | 35 | 403,000 |
| Caliptra | Hardware root of trust | Verilog/SystemVerilog | Verilator | 16 | 364,000 |
| XiangShan | Out-of-order processor | Chisel | Verilator | 54 | 117,000 |
| Rocket Chip | RISC-V SoC generator | Chisel | Verilator | 32 | 47,000 |

Line counts cover all repository code excluding submodules (paper, Table 2). A task can involve register specifications, generated files and verification code alongside register-transfer level (RTL) logic.

During construction, agents prepare setup scripts, verification tests and self-contained descriptions. Docker images capture tool dependencies and the pre-fix checkout. The authors check each test against both revisions and review surviving tasks manually.

```mermaid
flowchart TD
    A[Historical bug fix] --> B[Run test on original code]
    B -->|Fails| C[Run test with human patch]
    B -->|Passes| D[Revise or exclude task]
    C -->|Fails| D
    C -->|Passes| E[Review task]
    E -->|Accepted| F[Give agent original checkout and bug report]
    F --> G[Inspect code, edit and simulate]
    G --> H[Run hidden test on final patch]
```

The agent works without the human patch. A task counts as resolved when the submitted change turns the failing test into a pass. That check can accept alternative implementations, but it establishes only the behavior exercised by the test.

## Original study results

The authors evaluated each system on all 417 v1.0 tasks with limits of six hours and 500 iterations per task. The following tables use the May 5, 2026 revision of the paper (Tables 3 and 4). Differences in tool use and agent frameworks make these comparisons specific to each model and harness combination.

| Model and effort | Harness | Resolved | Rate | File precision |
| --- | --- | ---: | ---: | ---: |
| GPT-5.4 xhigh | Codex CLI | 295 | 70.7% | 61.9% |
| Claude Opus 4.6 high | Claude Code | 284 | 68.1% | 92.8% |
| Claude Sonnet 4.6 high | Claude Code | 278 | 66.7% | 91.6% |
| GLM 5.1 | OpenHands | 263 | 63.1% | 89.2% |
| Qwen3.6 Plus | OpenHands | 219 | 52.5% | 87.8% |
| DeepSeek V3.2 | OpenHands | 217 | 52.0% | 86.5% |
| Kimi K2.5 | Kimi CLI | 199 | 47.7% | 85.9% |

**File precision** is the fraction of files edited by the agent that the human patch also changed. If two of three edited files overlap, precision is 66.7%. The metric does not penalize missing reference files. It can also penalize justified extra edits. The authors found that GPT-5.4 often touched related templates, generated files and verification infrastructure. Reviewers should inspect those changes before attributing low precision to poor diagnosis.

### Project differences

| Project | GPT-5.4 xhigh | Opus 4.6 high | Sonnet 4.6 high |
| --- | ---: | ---: | ---: |
| OpenTitan | 64.1% | 63.7% | 62.0% |
| Ibex | 91.4% | 82.9% | 82.9% |
| CVA6 | 97.1% | 85.7% | 85.7% |
| Caliptra | 93.8% | 87.5% | 81.3% |
| XiangShan | 68.5% | 66.7% | 66.7% |
| Rocket Chip | 62.5% | 59.4% | 56.3% |

GPT-5.4 solved 34 of 35 CVA6 tasks and 20 of 32 Rocket Chip tasks, even though CVA6 has over eight times as many lines. The authors point to project scope and bug mix. These comparisons cannot isolate the effect of HDL choice because the projects and tasks also differ.

### Cost and tool use

| System | Mean input tokens | Cached | Mean output tokens | Mean tool calls | Estimated cost per attempt | Estimated cost per success |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| GPT-5.4 xhigh | 4,201k | 95.5% | 22.3k | 77.7 | $1.81 | $2.56 |
| Opus 4.6 high | 756k | 99.7% | 4.9k | 20.0 | $0.51 | $0.75 |
| Sonnet 4.6 high | 714k | 99.7% | 2.3k | 18.6 | $0.26 | $0.39 |

The final column divides the paper's estimated mean API cost by the resolved fraction, including spending on failures. In this experiment GPT-5.4 resolved 17 more tasks than Sonnet at about seven times the estimated cost per attempt. These historical estimates exclude simulator licensing, compute infrastructure and engineering review.

## Why repairs fail

The authors' qualitative analysis in [Section 4.4](https://arxiv.org/html/2604.14709v3#S4.SS4) identifies three recurring patterns.

1. **Fault localization.** In Ibex, the controller reported an illegal instruction using incorrect data forwarded by the fetch stage. Agents changed the controller where the symptom appeared. Tracing the reported value upstream would reveal where it first became incorrect.
2. **Hardware reasoning.** In XiangShan, agents found the dependency check but changed a store-queue index condition when the ordering rule depended on the reorder-buffer index. Compilation alone could not expose the error.
3. **Coordinated changes.** In OpenTitan, agents repaired peripheral logic but left the HJSON register description and generated mirrors inconsistent. A reviewer needs to identify the authoritative specification and check which outputs must be regenerated.

### Example of a priority error

This illustrative SystemVerilog example assumes a synchronous active-low reset and a flush that must clear the valid bit even when the receiver is ready. It is independent of the benchmark tasks.

```systemverilog
always_ff @(posedge clk) begin
    if (!rst_n)
        valid_q <= 1'b0;
    else if (ready_i)
        valid_q <= valid_i;
    else if (flush_i)
        valid_q <= 1'b0;
end
```

With reset inactive and `ready_i`, `valid_i` and `flush_i` all high, the ready branch wins and the register captures a one. A directed test should drive that combination and check the registered value after the clock edge. Giving flush priority implements the stated contract.

```systemverilog
always_ff @(posedge clk) begin
    if (!rst_n || flush_i)
        valid_q <= 1'b0;
    else if (ready_i)
        valid_q <= valid_i;
end
```

## What changed in v1.1

On November 10, 2026, the maintainers released v1.1 with the same 417 tasks. They revised 188 hidden tests, 50 descriptions and one reference patch across 208 distinct tasks. Some v1.0 tests rejected correct implementations by depending on specific internal signal names. Others missed the faulty behavior or used testbench files an agent had edited. In v1.1, 91 tests restore the testbench files they control before evaluation.

The [release notes](https://pku-liang.github.io/hwe-bench/v1.1.html) report 413/417 (99.0%) for Claude Opus 5.5 max with Claude Code. The [project updates](https://github.com/pku-liang/hwe-bench) report 363/417 (87.1%) for Kimi K3 max with Kimi Code and a three-run mean of 74.2% for OriGent-RL with OpenCode. See [OriGent results and training comparisons](origent.md#hwe-bench-v11-results) for the base and intermediate models. Inference budgets may differ. Use the dataset's `v1.0` tag to reproduce the original paper.

A near-ceiling result leaves little room to distinguish strong systems on these tasks. The revised tests and descriptions also prevent attributing changes across versions solely to model improvements. Public bug histories make prior exposure possible. Reproducible, described bugs offer limited evidence about intermittent failures, unfamiliar private designs or diagnosis from raw logs.

## Proposed regression RCA experiment

A separate experiment could reuse the containers to measure [regression root cause analysis](regression-analysis.md). The following protocol is a proposal, separate from the published repair scores.

1. Replay a failing seed and collect logs, a passing trace where available, and the changes preceding the failure. Withhold the fix and any description that reveals the cause.
2. Ask the agent to rank suspect modules, identify the earliest relevant signal divergence and explain how it propagates to the observed failure.
3. Record the diagnosis before allowing edits. Test a prediction with a targeted rerun, then score any repair separately.

For the flush example, the prediction is that a transaction survives the edge only when the ready branch captures a valid input during flush. A trace showing the bit already cleared at that edge would challenge the hypothesis.

Report top-k module localization, signal accuracy and cycle error where expert labels exist. Review causal explanations against replay evidence and allow equivalent diagnoses. A historical patch alone rarely establishes a unique causal cycle.

## Sources

- Cui et al., [HWE-Bench](https://arxiv.org/abs/2604.14709), first submitted April 16, 2026. [Full paper, revision 3](https://arxiv.org/html/2604.14709v3), May 5, 2026.
- [Project repository](https://github.com/pku-liang/hwe-bench), [v1.1 release notes](https://pku-liang.github.io/hwe-bench/v1.1.html) and [interactive leaderboard](https://pku-liang.github.io/hwe-bench/).

*Sources checked December 15, 2026. Scores are author-reported. No benchmark runs were independently reproduced.*
