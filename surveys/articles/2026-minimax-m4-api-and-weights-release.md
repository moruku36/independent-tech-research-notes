**English** | [日本語](2026-minimax-m4-api-and-weights-release.ja.md)

# MiniMax M4 API availability, planned weights, and inference hardware

## Overview

- MiniMax M4 is a mixture-of-experts model with 2.74 trillion total parameters and 66 billion active per token. The API documentation lists a one-million-token context window.
- The API is available. At review time the official repository said the weights would follow.
- MiniMax describes inference measurements on Ascend 950DT. VentureBeat also covers the key–value cache and storage design.

## Six practical points

- Track API availability and downloadable weight availability separately.
- For self-hosting, verify the published weights, license, and serving runtime.
- Listed API rates per million tokens were $0.80 input, $3.10 output, and $0.05 cached input reads.
- Compare successful task cost with reasoning effort, retries, and cache rates recorded.
- For accelerator comparisons, record aggregate throughput under concurrency and per-user generation speed separately.
- Report the evaluated models, harness, and task conditions when using vendor figures.

## Source and review scope

- Carl Franzen, VentureBeat, 2026-12-03 PT. Reviewed the article and MiniMax’s official repository, API documentation, and pricing on 2026-12-04 JST. No hosted inference or self-hosting tests were run.
- [VentureBeat reporting](https://venturebeat.com/technology/minimax-m4-is-here-a-new-frontier-model-optimized-for-non-nvidia-chips-with-open-weights-to-come)
- [MiniMax’s official repository](https://github.com/MiniMax-AI/MiniMax-M4)
- [MiniMax API model guide](https://platform.minimax.io/docs/guides/models-intro)
- [MiniMax API pricing](https://platform.minimax.io/docs/pricing/overview)

## Reading the results or announcement

The official repository compares Ascend 950DT inference throughput and latency with other models. Read the numbers in their stated measurement conditions. The prior model license discussed in the article does not establish M4’s terms.

## Related notes

[Amazon Ergo on Bedrock and as an open-weight model](2026-amazon-ergo-model-release.md)
