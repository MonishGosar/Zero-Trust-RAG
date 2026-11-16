# Folio roadmap

[Back to the README](../README.md)

These are proposed improvements and evaluation goals. The app currently uses local accounts, document policies, SQLite, and embedded or server Qdrant.

## Product direction and priorities

The proposed customer is a SaaS team embedding document answers into its own application. The goal is an **embeddable permission and evidence layer with measurable source-permission freshness and replayable access decisions**. A preview Python SDK is available; a stable production SDK contract, external identity integration and source ACL synchronization are planned. The current reference app uses its local accounts and document policies. The optional numeric evidence guard is an initial consistency check; full claim-level support remains planned.

Permission-aware search and revocation testing already exist in enterprise products; [Glean documents tests for identity changes, source permissions, caches, citations and sync timing](https://www.glean.com/perspectives/how-do-you-test-ai-search-permissions-after-an-employee-changes-teams). Our hypothesis is that application teams will value easier embedding into their own stack and independently inspectable evidence. Integration effort and customer outcomes must be measured before claiming an advantage.

| Priority | Planned improvement | Proof that it helps |
| --- | --- | --- |
| 1 | Harden the preview SDK's production contract and add managed identity integration plus one real source connector, starting with SharePoint/Entra ID. Preserve inherited ACLs, direct shares, groups, guests and deletion events. | A pilot team embeds it without manually recreating document permissions; compare integration time with its current approach. |
| 2 | Track source permission versions, policy observation times, cache invalidation and decision reasons. Export access-decision records that a customer can replay. | Measure source-change-to-enforcement p50/p95/p99 and worst observed delay; exercise stale ACLs, outages, in-flight revocation and deletion. Publish the supported freshness contract and test authorized access alongside denials. |
| 3 | Check support for individual answer claims, especially amounts, percentages and dates. Abstain or remove unsupported claims. | Human-reviewed held-out questions show better supported-claim precision while preserving useful answers; measure false abstentions separately. A valid citation number alone is insufficient. |
| 4 | Compare dense retrieval, lexical+dense hybrid search and reranking. Apply tenant/ACL checks before every retrieval branch and before any external reranker receives passages. | Improve retrieval on training data, then evaluate untouched SciFact and a second corpus, while preserving the permission gate. Report answer quality, latency and cost as well as nDCG/Recall. |
| 5 | Add production metadata storage, managed vector storage, durable ingestion workers, retries and deletion propagation. | Restart/load/connector-failure tests demonstrate recovery, bounded policy staleness and continued tenant isolation. |

The next useful demo is an employee losing access in SharePoint while a question is running: show when the source change is observed, which policy version each gate used, what context was sent while authorized, and why the response was withheld. Pair it with an authorized user who still gets a supported answer.

The next evaluation should use a larger independently reviewed user/tenant/source matrix and held-out answer questions, including unanswerable and malicious-document cases. Compare against the same model with a standard RAG pipeline and any commercial option actually available to the pilot team, under comparable permissions, data and budgets. Report leaks, false denials, supported claims, integration effort, latency and cost separately. [RAGBench](https://github.com/rungalileo/ragbench) and [BIPIA](https://github.com/microsoft/BIPIA) are planned evaluation inputs; neither score is claimed here.
