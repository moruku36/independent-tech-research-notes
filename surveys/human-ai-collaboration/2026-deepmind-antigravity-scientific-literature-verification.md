**English** | [日本語](2026-deepmind-antigravity-scientific-literature-verification.ja.md)

# Google Antigravity for scientific data curation and citation verification

## Overview

- Google DeepMind introduces Antigravity tools for retrieving papers, extracting data, and auditing citations with human review.
- Dataset Curator connects values to source locations. Citation Checker separates bibliographic checks from judging whether a source supports a specific claim.
- Google’s reported metrics come from distinct evaluation sets and models. Source links support review, and missed errors and unresolved claims remain possible.

## Six practical takeaways

- Dataset Curator helps researchers define a schema and extract structured records from papers and supplements.
- A viewer opens the underlying source location for a selected value so a person can check its context.
- On 12 expert-curated benchmarks with 1,036 papers, the vendor reports mean F1 of 0.65 for Gemini 4 Carbon and 0.63 for Neon.
- The reported API estimates are about US$1.05 and US$0.38 per paper, respectively. The calculation excludes harness pricing.
- For detecting problematic references, Gemini 4 Argon achieved 90.2% precision and 70.1% recall on 969 references from 17 papers.
- Claim support is a separate test. Gemini 4 Carbon achieved 95.1% precision, 76.2% recall, and 86.0% accuracy on that subtask.

## Source and verification scope

- Anoushka Mazumdar, Lindsay Willmore, Taylan Cemgil, and Johannes Welbl, Google DeepMind, 2026-12-01. Checked on 2026-12-02. Reviewed the release and reported evaluations without running the tools or reproducing the results.
- [Google DeepMind release](https://deepmind.google/blog/scientific-data-curation-citation-verification-with-google-antigravity/)

## What was measured

The curation evaluation uses programmatic comparisons with expert-curated fields. Reference auditing used a mixed sample of flagged papers and published controls. The claim evaluation separates identifying an attributable claim from deciding whether evidence supports it. Costs use listed API prices, including thinking and cached input as applicable, and exclude the harness price.

## Human review

Source locations help reviewers verify extraction and distinguish full-text evidence from a nearby citation. A missing or inaccessible source can leave a claim inconclusive. The reported recall shows why reviewers still need to inspect relevant cases.

## Related note

[PROVE and evidence-grounded peer verification](../agent-safety/2026-prove-evidence-grounded-peer-verification.md) also treats inspectable evidence as part of evaluating a review.

## Proposed small check

Use a short set of public forestry papers with annotated table cells and deliberately mismatched citations. Score extraction completeness, reference matching, and claim support separately. Record the source location used for each judgment. Status is proposed.
