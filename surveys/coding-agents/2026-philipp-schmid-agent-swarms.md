**English** | [日本語](2026-philipp-schmid-agent-swarms.ja.md)

# Agent swarms and coordination through a shared board

## Overview

- Philipp Schmid explains agent swarms as teams whose members share findings and redirect their work while pursuing a common goal.
- The article describes coordination, separate worker contexts, a shared message board, and independent verification. The roles can vary by implementation.
- A speed estimate drawn from someone else’s benchmark and a separate training experiment describe specific conditions. Neither measures this example workflow in Antigravity.

## Six practical takeaways

- A coordinator or task queue defines work ownership and acceptance criteria so several tasks can proceed in parallel.
- Workers can use a shared board to pass new evidence or questions to peers while work is still in progress.
- A verifier checks outputs against agreed criteria and sends failures back to the responsible worker before final review.
- Antigravity’s docs describe separate worker conversations and a shared workspace by default. Separate repository copies are available when concurrent edits need isolation.
- Toby Ord estimates that four agents could take about half the time at comparable performance with about twice the total tokens. The timing is inferred from parallel per-agent work.
- A fair trial would compare elapsed time, total tokens, the accepted result, and the review effort on the same benign task.

## Source and verification scope

- Philipp Schmid, *What Are Agent Swarms?*, 2026-12-01. Checked the article, Google product documentation, and cited scaling and training sources on 2026-12-01. No swarm run or independent performance test was performed.
- [Schmid’s article](https://www.philschmid.de/what-are-agent-swarms) · [Antigravity documentation](https://antigravity.google/docs/swarm) · [Ord’s scaling analysis](https://www.tobyord.com/writing/swarm-scaling) · [Hugging Face training report](https://huggingface.co/blog/training-swarms)

## Work ownership and isolation

A clean conversation keeps intermediate context separate. A separate working copy is a filesystem choice. Antigravity documents a shared workspace as the default and allows the coordinator to provide separate copies for concurrent editing. Even with separate copies, changes to an interface can require coordination before integration.

## What the reported numbers measure

Ord reads approximate token budgets at comparable scores in published benchmark data and infers a potential time saving from parallel work. Actual elapsed time also depends on coordination and slow workers. In Hugging Face’s separate cooperative training report, 6.6% to 82.3% success and 37.4% fewer generated tokens compare early and late training windows. At the final checkpoint, 26 of 32 held-out problems were solved. The authors did not retain held-out token-efficiency measurements.

## Related note

[Reddit user’s Antigravity Swarm trial](2026-antigravity-swarm-reddit-report.md) records a user-reported run. Schmid’s article describes the pattern and draws on separate benchmark evidence.

## Proposed small check

Choose a documentation task with distinct topics and one shared glossary. Use a fixed acceptance checklist. Compare a single worker and a coordinated run and record median elapsed time, total tokens, unresolved edits, and reviewer time. Status is proposed.
