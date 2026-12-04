**English** | [日本語](2026-gke-self-service-5000-node-scaling.ja.md)

# GKE self-service scaling to 5,000 nodes

## Overview

- Google Cloud announced self-service scaling to 5,000 nodes for eligible GKE clusters without a support ticket.
- The documented 1,000–5,000-node tier covers regional Standard and Autopilot clusters using GKE Dataplane V2 and Private Service Connect.
- Google says scale-up can take under five minutes. It credits an eight-day rolling control-plane scale history, high Pod throughput settings, and autoscaler improvements.

## Six practical points

- Verify cluster mode, regional configuration, Dataplane V2, and Private Service Connect.
- For more than 5,000 nodes, check eligible configurations and quota increase procedures in the documentation.
- Estimate Compute Engine quota, zonal capacity, and Pod IP space.
- Measure time from the scale request to Node Ready and time until Pods or jobs can run separately.
- Check the high-throughput setting past 1,000 nodes and control-plane behavior during recurring bursts.
- Measure the effect of inter-Pod anti-affinity on the scheduler and cluster autoscaler.

## Source and review scope

- Bo Fu and Piotr Betkier, Google Cloud Blog, 2026-12-03. Reviewed the announcement and large-cluster documentation on 2026-12-05 JST. No cluster scale test was run.
- [Google Cloud announcement](https://cloud.google.com/blog/products/containers-kubernetes/fast-self-service-gke-scaling-to-5000-nodes)
- [Requirements for large GKE clusters](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/planning-large-clusters)

## Reading the sources

Google’s under-five-minute claim describes node scaling. The announcement does not publish a full reproducible configuration or variability. Measure Pod scheduling, volume mounting, and batch start separately in the intended environment.

## Related notes

[Dynamic slicing on GKE](2026-google-gke-dynamic-slicing.md)
