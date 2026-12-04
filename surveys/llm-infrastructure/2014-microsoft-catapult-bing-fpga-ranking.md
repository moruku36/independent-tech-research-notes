**English** | [日本語](2014-microsoft-catapult-bing-fpga-ranking.ja.md)

# Microsoft Catapult and FPGA acceleration for Bing ranking

## Overview

- The Qiita article explains Project Catapult, Microsoft’s pilot that offloaded part of Bing’s candidate-document ranking to FPGAs.
- The original paper partitions feature extraction, feature composition, compression, and scoring across seven FPGAs attached to separate servers. An eighth FPGA serves as a spare.
- Against the CPU implementation, the paper reports 95% higher ranking throughput per server at the same p95 latency target. At a separate fixed-load comparison point, p95 latency was 29% lower.

## Six practical points

- Define the accelerated ranking stage and its interfaces with candidate selection and result aggregation.
- Measure individual stage time and service-level elapsed time separately.
- Report throughput at a fixed p95 target and p95 latency at a fixed load separately.
- Include PCIe transfers, inter-FPGA links, queues, and the slowest stage in measurement.
- Compare outputs and check spare remapping and the software path during card or link failures.
- Estimate device and energy costs alongside logic updates, model updates, and operational recovery.

## Source and review scope

- Kazunori Sato, Qiita, published 2014-12-08 and updated 2015-01-22. Andrew Putnam et al., ISCA 2014. Reviewed the article and the original paper’s architecture, measurements, and recovery on 2026-12-05 JST. No independent measurements or current Bing architecture verification were conducted.
- [Kazunori Sato’s Qiita article](https://qiita.com/kazunori279/items/6f517648e8a408254a50)
- [Microsoft Research publication record](https://www.microsoft.com/en-us/research/publication/a-reconfigurable-fabric-for-accelerating-large-scale-datacenter-services/)
- [ISCA 2014 paper](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/Catapult_ISCA_2014.pdf)

## Reading the sources

The ISCA study used a 1,632-server testbed, with 672 servers running ranking. The 95% gain refers to scoring throughput at a fixed p95 latency target in Figure 15. Figure 14 reports 29% lower p95 scoring latency at the stated injection rate. These measurements describe the historical ranking pilot. The Qiita article describes customer rollout as a plan at the time.

Choose a stage with well-defined inputs and outputs, such as candidate scoring. Compare outputs and p95 latency under the same load on CPU and accelerator. Record throughput at the same p95 target and the behavior when shifting to a spare.

## Related notes

[NVIDIA on memory and system co-design](2026-nvidia-memory-full-stack-codesign.md)
