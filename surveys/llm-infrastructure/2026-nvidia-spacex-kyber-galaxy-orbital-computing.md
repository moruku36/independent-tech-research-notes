**English** | [日本語](2026-nvidia-spacex-kyber-galaxy-orbital-computing.ja.md)

# NVIDIA and SpaceX’s Kyber Galaxy orbital computing design

## Overview

- NVIDIA and SpaceX codesigned Kyber Galaxy, an adaptation of Vera Rubin NVL72 for low-Earth-orbit data centers.
- NVIDIA’s announcement and technical article list 72 Rubin GPUs and 36 Vera CPUs. The Next Platform lists 32 CPUs.
- The launch is planned for 2027. NVIDIA’s figure of up to 3.6 exaflops per satellite is a design claim for NVFP4 inference.

## Six practical points

- Track announcement, launch, and demonstrated operation in orbit as separate milestones.
- Record conflicting specifications with their sources.
- Compare throughput figures at the stated precision and per-satellite scope.
- Check solar generation and radiator design against the sustained operating conditions.
- Look for hardware evidence on radiation tolerance and recovery from single-event upsets.
- Compare end-to-end latency and cost across sensor acquisition, processing, transmission, and delivery.

## Source and review scope

- The Next Platform, 2026-12-02 UTC. Reviewed it against the NVIDIA release, technical article, and keynote recap on 2026-12-04 JST. Orbital operation and performance were not independently verified.
- [The Next Platform reporting](https://www.nextplatform.com/compute/2026/12/02/nvidia-partners-with-spacex-to-launch-datacenters-into-space/5313880)
- [NVIDIA announcement](https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Launches-Vera-Rubin-NVL72-Space-Computing-Platform-in-Partnership-With-SpaceX/default.aspx)
- [NVIDIA technical article](https://developer.nvidia.com/blog/nvidia-space-computing-platform-expands-computing-in-orbit-and-accelerates-geospatial-agents)
- [NVIDIA keynote recap](https://blogs.nvidia.com/blog/ian-buck-gtc-dc-26/)

## Reading the results or announcement

Both sources list 72 Rubin GPUs. NVIDIA’s materials list 36 Vera CPUs, compared with 32 in the reporting, so this note uses the official value for the design. The published architecture describes solar power, liquid-cooling loops, and deployable radiators.

## Related notes

[NVIDIA GeoNeMo for Earth-observation agents](2026-nvidia-geonemo-earth-observation.md)
