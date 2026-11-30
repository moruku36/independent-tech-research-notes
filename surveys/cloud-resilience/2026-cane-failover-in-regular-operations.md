**English** | [日本語](2026-cane-failover-in-regular-operations.ja.md)

# Practicing failover during ordinary deployments

## Overview

- Benjamin Cane argues for exercising failover during ordinary changes on architectures designed to shift traffic safely.
- Planned shifts expose idle-standby drift and capacity limits, while giving operators practice with routing and restoration.
- The article is operational guidance based on experience. An unplanned outage also exercises detection and automated recovery.

## Six practical takeaways

- A warm standby can pass health checks while real paths to dependencies have drifted or credentials have expired.
- In active-active designs, environments that handle their ordinary shares may have insufficient capacity after a failure.
- Where supported, a rollout can drain one environment, deploy and validate changes, then return traffic.
- Observe replication lag, in-flight requests, retry effects, and the time until traffic and data settle.
- Planned traffic shifts provide evidence about routing and restoration under controlled conditions. Failure detection and automated recovery require separate testing.
- A small drill can track errors, latency, and recovery time against explicit abort and rollback criteria.

## Source and verification scope

- Benjamin Cane, *If you want failover to work well, use it often*, 2026-11-25. Checked 2026-12-01. The author gives operational examples without a comparative evaluation or measured effect size.
- [Original article](https://bencane.com/posts/2026-11-25-failover-often/)

## What a drill measures

Routine shifts put live dependencies and runbooks on the exercised path. A drill can reveal stale connections or a lack of spare capacity while operators can still return traffic. Separate tests can check automated detection, routing under a sudden failure, and acceptable recovery objectives.

## Related note

[Amazon Cognito Plus availability SLA](2026-aws-cognito-plus-availability-sla.md) discusses the difference between a service commitment and application-level availability. A failover drill can measure the latter from the user’s perspective.

## Proposed small check

In a disposable two-backend test environment, use idempotent sample traffic. Measure start-to-recovery time, failed requests, and any loss or duplication during a planned shift. Repeat with a simulated backend failure to observe the detection step. Status is proposed.
