**English** | [日本語](2026-ultrasim-gpu-packet-level-cluster-simulation.ja.md)

# UltraSim for GPU-based packet-level AI cluster simulation

## Overview

- UltraSim builds communication dependencies from compute and collective traces and runs packet-level network simulation on a GPU.
- Simulating a Qwen3-32B step on 2,048 virtual GPUs took 7.2 minutes on one physical GPU with UltraSim and 13 hours on 32 CPU threads with SimAI.
- For synchronous reinforcement learning on eight physical GPUs, predicted step time was 95.1 seconds versus 99.9 seconds measured, a 4.7% gap.

## Six practical points

- Report physical and simulated GPU counts together.
- Track simulator execution time excluding setup separately from the predicted workload time.
- Mean relative error for packet round-trip times and flow completion times was within 0.1% against ns-3. Deployment comparisons cover separate workloads and scales.
- Supply data-dependent routing and response lengths as inputs. State any assumptions about skew when comparing communication patterns.
- Record routes, links, congestion control, and flow control. Check measured results before transferring conclusions to different conditions.
- Use simulation to narrow the parallelism configurations, then validate selected candidates on hardware with the same metrics.

## Source and review scope

- Man-Kit Sit, Matej Sandor, Yi-Chieh Wang, Guangming Sheng, Nick Lau, and Luo Mai. arXiv:2612.00096v1, 2026-11-30 UTC. Reviewed the design, baselines, and real-deployment comparisons on 2026-12-03 JST. No experiments were reproduced.
- [arXiv record](https://arxiv.org/abs/2612.00096)
- [arXiv v1 full text](https://arxiv.org/html/2612.00096v1)

## Comparison conditions

The host CPU prepares the trace and dependency graph. The GPU runs the network simulation. The paper evaluates static routes and models DCQCN congestion control and PFC flow control. Simulation runtimes exclude setup. The real-deployment comparisons cover eight-GPU inference and synchronous reinforcement learning. Large training steps are mainly checked against other simulators.

## Related notes

[AdaOffload for multi-GPU MoE inference](2026-adaoffload-multi-gpu-moe.md)

## A small proposed check

Measure a repeated collective on a small cluster while recording the workload and network conditions. Compare the observed and predicted times under those conditions, and log trace preparation and simulation runtime separately.
