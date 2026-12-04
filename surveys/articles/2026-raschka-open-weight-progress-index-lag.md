**English** | [日本語](2026-raschka-open-weight-progress-index-lag.ja.md)

# Measuring open-weight model release lags with Progress Index v1

## Overview

- Using Progress Index v1, the analysis looks for the first publicly available proprietary model to reach an open-weight model’s score and counts the days to the reference date.
- Kimi K3.1 Pro scored 337. The lag was 64 days when its weights went public on November 4 and 93 days at the December 3 snapshot.
- Amazon Ergo scored 323 and led US open-weight models in the article’s snapshot. Its lag was 175 days on its December 1 weight release and 177 days on December 3.

## Six practical points

- Record both the weight release date and the date of comparison.
- Distinguish hosted API release from downloadable weight release.
- Use the same index version and identify the score and reasoning settings.
- Check the reference dates for the chart and table. A snapshot lag can grow for a fixed model as time passes.
- State that coverage is limited to publicly available models represented in the index.
- Compare quality, cost, and latency on the intended tasks when choosing a model.

## Source and review scope

- Sebastian Raschka’s December 3, 2026 analysis. Reviewed the article’s comparison rule and Artificial Analysis’s description of the index on 2026-12-05 JST. Models were not reevaluated and the index was not independently estimated.
- [Sebastian Raschka’s analysis](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html)
- [Artificial Analysis Progress Index v1](https://artificialanalysis.ai/evaluations/artificial-analysis-progress-index)

## Reading the sources

Progress Index v1 applies item response theory to put results from current and retired evaluations on the same scale. Straight comparisons across Intelligence Index versions use different evaluation sets. In Raschka’s example, 29 days passed between Kimi’s 64-day release lag and the 93-day snapshot. Private models are outside the observation.

## Related notes

[Amazon Ergo on Bedrock and as an open-weight model](2026-amazon-ergo-model-release.md)
