**English** | [日本語](2026-aws-reinvent-agent-data-foundation.ja.md)

# AWS re:Invent 2026 on data foundations for agents

## Overview

- AWS announced Aurora features for development and operations, a DuckDB-based query engine for Athena, and an AWS Context graph for shared business knowledge.
- Aurora PostgreSQL database branching, integration with S3 Tables, and Athena powered by DuckDB were in preview at announcement.
- AWS Context is generally available. It maps business terms, metric definitions, and data relationships into a graph that agents can access through MCP.

## Six practical points

- For Aurora database branches, verify that test changes stay off the production database and that parent roles and masking are inherited.
- Aurora integration continuously replicates to Iceberg tables in S3 Tables. Check lag and the handling of updates, deletes, and schema changes.
- The DuckDB-based Athena preview includes Tokyo. Test SQL compatibility, result consistency, cost, and query time on representative workloads.
- AWS reports up to twice the query speed and up to 50% lower cost than Athena engine version 3 on large datasets. Treat those figures as vendor-reported upper bounds.
- AWS Context launched in two US Regions and Ireland. Ontologies and the Snowflake and Databricks connections have distinct preview conditions.
- Make business terms and metric definitions traceable. Check access permissions independently of the policy that reviews updates to the graph.

## Source and review scope

- Matt Wood, AWS News Blog, 2026-12-02. Reviewed the official English article, individual availability notices, and the AWS Context access documentation on 2026-12-03 JST. No services were deployed or benchmarked.
- [Japanese URL supplied](https://aws.amazon.com/jp/blogs/aws/aws-helps-agents-do-more-with-your-data/)
- [AWS News Blog article reviewed](https://aws.amazon.com/blogs/aws/aws-helps-agents-do-more-with-your-data/)
- [Aurora PostgreSQL database branching announcement](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-postgresql-branching-preview/)
- [Aurora PostgreSQL integration with S3 Tables announcement](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-postgresql-s3-tables-preview/)
- [Athena powered by DuckDB announcement](https://aws.amazon.com/jp/about-aws/whats-new/2026/12/amazon-athena-now-powered-by-duckdb/)
- [AWS Context general availability announcement](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-context-is-now-generally-available/)
- [AWS Context access governance](https://docs.aws.amazon.com/context/latest/userguide/governing-access.html)

## Availability at announcement

Aurora PostgreSQL branching requires version 17 or later in Ohio, Frankfurt, or Mumbai. S3 Tables integration starts at 16.4, 17.4, and 18.3 in their respective supported version lines, in commercial Regions where both services are available. Aurora MySQL database cluster groups were in preview, with PostgreSQL support announced for later. AWS Context launched in Northern Virginia, Oregon, and Ireland.

## Related notes

[AWS re:Invent 2026 on infrastructure and controls for agents](2026-aws-reinvent-agent-infrastructure.md)

## A small proposed check

Use a test sales table and metric definition. Change the Aurora table, verify when the update appears on the analytics side, and compare Athena results with a known aggregate. In AWS Context, check which definitions and sources appear for roles with different access.
