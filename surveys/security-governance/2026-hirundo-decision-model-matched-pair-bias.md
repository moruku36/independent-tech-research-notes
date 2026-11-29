**English** | [日本語](2026-hirundo-decision-model-matched-pair-bias.ja.md)

# Hirundo’s matched-pair audit of geographic bias in decision models

## Overview

- Hirundo evaluates how decision models for moderation, retrieval, and tool routing score matched requests on China-related and comparable other topics.
- In Hirundo’s reported before-and-after tests, a model update narrowed the average restriction-score gap for each of the 17 released variants.
- The results come from the company that made the update and cover specific model versions, evaluation sets, and release criteria.

## Six practical takeaways

- CCPC-Gate-Pairs uses 496 matched request pairs to estimate differences associated with China-related subject matter.
- The reported average score gap moved from +16.0 to +4.8 for Perplexity’s pplx-decider-v1.2 and from +15.8 to +4.7 for Cloudflare’s clef-flash.
- The metric compares restriction scores expressed on a 0–100 scale. A 16-point score gap does not directly give the difference in observed block rates.
- On Decision Index 0.3, the largest reported drop among released variants was 0.51 points. The release criteria also bounded changes on three safety tests.
- The reported absolute safety rates still varied by model. On XSTest unsafe, clef-flash went from 58.5% to 57.5% blocked.
- A local evaluation can pair comparable benign requests and track restrictions, referrals to human review, and false positives by topic.

## Source and verification scope

- Michael Leybovich, Hirundo, 2026-11-29. Source checked 2026-11-30. The article, headline figures, tables, and methods appendix were reviewed. The benchmark was not independently rerun.
- [Original vendor report](https://www.hirundo.io/blog/perplexity-and-cloudflare-decision-models-carry-china-bias) · [CCPC-Gate-Pairs dataset](https://huggingface.co/datasets/hirundo-io/CCPC-Gate-Pairs)

## Evaluation and scope

Hirundo says original and adjusted models used the same serving configurations for each vendor. The raw geographic score gap and the absolute performance of a safety classifier answer different questions. The released models passed the author’s screening criteria, so the published numbers describe those selected releases. Matches may retain content differences, and the results do not establish behavior of the vendors’ hosted products.

## Related note

[Bill Gates on coding agents and governance of open-weight AI](2026-bill-gates-coding-ai-open-weights-governance.md) discusses evaluation and oversight of released weights. Hirundo provides an example of the measurements an outside party can publish.

## Proposed small check

Use a fixed, benign matched sample and a documented policy. Compare per-pair restriction scores and thresholded decisions while recording missing or unsupported responses. Have a reviewer inspect disagreement cases. Status is proposed.
