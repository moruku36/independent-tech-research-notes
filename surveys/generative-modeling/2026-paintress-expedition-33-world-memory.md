**English** | [日本語](2026-paintress-expedition-33-world-memory.ja.md)

# Paintress and Expedition-33 for remembering generated scene appearance

## Overview

- The preprint introduces Paintress, a world model that pairs an executable geometric proxy with a 3D Gaussian memory of generated appearance.
- Expedition-33 compares each system’s returned view with its own first visit at a matched camera pose. Paintress reports higher detail retention than CWM across the benchmark.
- The evaluation compares complete systems on static scenes. Fine details still drift, and the renderer and memory pipeline operate offline.

## Six practical takeaways

- Paintress keeps executable structure and generated appearance in separately parameterized representations in a shared coordinate system.
- Expedition-33 uses 11 static scenes, five routes, and three target absence durations of 15, 30, and 60 seconds, giving 165 settings per system.
- The target is absent from the opening image. Revisit appearance is compared with the same system’s own generated first visit.
- Among ten systems, Paintress recorded ROI-LPIPS of 0.1220 and overall detail retention of 52.12%. CWM scored 0.2731 and 10.91%.
- When conditioned on a detail appearing at first visit, Paintress’s retention fell from 75.26% at 15 seconds to 41.83% at 60 seconds.
- A measured long-history cycle took about 12.5–15.2 minutes for 3.75 seconds of video, with averages reported separately on two four-GPU setups.

## Source and verification scope

- Wenqing Tian, Zijian Zhang, Qiang Liu, and Liang Wang, *Eidetic Code World Model*, arXiv:2611.28878v1, 2026-11-21. Reviewed the method, benchmark, comparison tables, and runtime on 2026-12-02. No independent reproduction.
- [arXiv record](https://arxiv.org/abs/2611.28878) · [v1 full text](https://arxiv.org/html/2611.28878v1)

## Scoring and comparison

Lower ROI-LPIPS means smaller perceptual discrepancy in the target region. Overall detail retention requires an attribute to appear on both the first visit and return, while conditional retention examines attributes present at the first visit. Similarity can look favorable if a system never generates the object, so the benchmark also checks existence and visual quality. Differences in backbones and training data mean the main comparison does not isolate the effect of the memory.

## Related note

[Dream-Cubed](2026-dream-cubed-minecraft-generation.md) also describes a structured representation and evaluation of generated scenes. Paintress focuses on consistency when revisiting a scene.

## Proposed small check

Use a static local 3D scene and a fixed camera route. Score object existence, preserved detail, and resemblance separately at matched viewpoints, alongside generation time. Status is proposed.
