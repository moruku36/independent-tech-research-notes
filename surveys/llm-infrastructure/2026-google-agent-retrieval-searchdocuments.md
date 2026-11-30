**English** | [日本語](2026-google-agent-retrieval-searchdocuments.ja.md)

# Google Agent Retrieval’s managed ingestion and source-linked search

## Overview

- Google introduces Preview features for managed ingestion and `SearchDocuments` in Agent Retrieval.
- The service processes Cloud Storage files and returns matching segments with a source URI and document pages or video timestamps.
- The API supplies retrieval results for downstream citation. Reported import and query times come from Google’s sample workloads.

## Six practical takeaways

- Managed ingestion handles parsing, segmentation, embedding, and indexing of supported files from Cloud Storage.
- SearchDocuments combines semantic and text retrieval and returns segments rather than a completed prose answer.
- A segment gives the source URI and a page span or video start and end times so an application can verify the location.
- Document queries can use filters and optional reranking. The blog says reranking is unsupported for video data stores.
- Google reports about nine minutes to ingest 18 sample PDFs. Queries against about 19 minutes of sample video took 0.3–0.5 seconds in its test.
- For a trial, measure ingestion separately from query latency and check whether retrieved locations support each intended citation.

## Source and verification scope

- Yingxin Jiang and Kaz Sato, Google Developers Blog, 2026-11-24. Checked 2026-12-01 against official API documentation. The post describes REST v1beta in Public Preview. No service call or independent timing run was performed.
- [Google Developers Blog](https://developers.googleblog.com/from-files-to-cited-answers-in-one-api-call-managed-ingestion-and-searchdocuments-in-agent-retrieval/) · [SearchDocuments documentation](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/vector-search-2/query-search/searchdocuments-api)

## Workflow and evidence

Import starts before search. Once segments are indexed, SearchDocuments returns matching excerpts with location metadata. Downstream software still needs to construct a response and judge whether the selected excerpt supports it. The post lists Preview locations `us-east4` and `europe-west4` and notes standard backing-collection charges.

## Related note

[Raw RAG and agentic memory](2026-raw-rag-agentic-memory.md) discusses tradeoffs in how much of the underlying material to retrieve for an agent.

## Proposed small check

Use a benign public corpus or a local fixture of expected search results. Check which source spans answer the test questions and whether the application cites them correctly. In an approved service trial, time import and search separately. Status is proposed.
