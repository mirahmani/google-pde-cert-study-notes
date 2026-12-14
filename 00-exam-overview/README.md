# Exam overview

## Tonight skim — high-yield (2026)

**Format:** 2 hours, ~40–50 questions (mostly single-select; a few multi-select).

**What shows up a lot (recent exam reports + current guide):**
- **BigQuery + Dataflow + Dataproc** dominate (>half of questions in many sittings)
- **Governance:** Dataplex, lake+warehouse visibility, PII / column+row security
- **Dataform**, **BigLake**, **Analytics Hub**, **Datastream** (newer guide items)
- **Storage pickers:** BigQuery vs Bigtable vs Spanner vs Cloud SQL vs AlloyDB vs GCS vs Memorystore
- Classic stack: **Pub/Sub → Dataflow → BigQuery**

**De-emphasize vs older mocks:** deep neural-net trivia, AI Platform scaling tiers, CLI memorization, GKE-as-default for ML serving.

**Answer style tip:** two options often share a product — discard the other two, then pick the finer distinction (auth scope, consistency, cost model, batch vs stream).

## Role (from the guide)

A Professional Data Engineer designs and builds data infrastructure: collect → transform → store → deliver. Focus areas: performance, security, governance, processing/enrichment, and operating complex workloads.

## Domains & weights

| # | Section | Weight | Folder |
|---|---------|--------|--------|
| 1 | Designing data processing systems | ~22% | [`01-...`](../01-designing-data-processing-systems/) |
| 2 | Ingesting and processing the data | ~25% | [`02-...`](../02-ingesting-and-processing-data/) |
| 3 | Storing the data | ~20% | [`03-...`](../03-storing-the-data/) |
| 4 | Preparing and using data for analysis | ~15% | [`04-...`](../04-preparing-and-using-data/) |
| 5 | Maintaining and automating data workloads | ~18% | [`05-...`](../05-maintaining-and-automating/) |

## Study strategy

- Prefer **official docs + architecture patterns** over memorizing outdated quiz banks.
- Treat older mock ML items (classic AI Platform scaling tiers, deep neural-net trivia) carefully — current guide stresses **preparing data for AI/ML** (BigQuery ML, embeddings/RAG) more than classic ML theory.
- Map every wrong answer to: **exam section + product file**.

## Official references

- [Exam guide](https://cloud.google.com/learn/certification/guides/data-engineer)
- [Sample questions](https://cloud.google.com/learn/certification/guides/data-engineer#sample-questions) (if available on the cert page)
- [Google Cloud architecture center — data](https://cloud.google.com/architecture/framework)

## My notes

<!-- Progress, exam date, score goals -->
