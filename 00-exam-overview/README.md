# Exam overview

## In plain English

The exam checks whether you can **choose the right Google Cloud tool for a situation**. You do not write code. You read a short story about a company and pick the best answer.

- **Time:** 2 hours
- **Questions:** 40 to 50. Most have one correct answer, some have several
- **New to the words?** Start with the [glossary](glossary.md)

## The five sections

| # | Section | Weight | Folder |
|---|---------|--------|--------|
| 1 | Designing data processing systems | ~22% | [`01-...`](../01-designing-data-processing-systems/) |
| 2 | Ingesting and processing the data | ~25% | [`02-...`](../02-ingesting-and-processing-data/) |
| 3 | Storing the data | ~20% | [`03-...`](../03-storing-the-data/) |
| 4 | Preparing and using data for analysis | ~15% | [`04-...`](../04-preparing-and-using-data/) |
| 5 | Maintaining and automating data workloads | ~18% | [`05-...`](../05-maintaining-and-automating/) |

## Product names changed in 2026

Google renamed several products. The v4.2 exam guide still uses the **old** names, but Google's certification page has said the exam will be updated for the new branding. **Learn both**, and check the official guide shortly before your exam.

These notes use the old name first.

| Name in the v4.2 exam guide or older questions | New name |
|---|---|
| Dataproc | Managed Service for Apache Spark |
| Cloud Composer | Managed Service for Apache Airflow |
| Dataplex, Dataplex Catalog | Knowledge Catalog |
| BigLake | Lakehouse for Apache Iceberg |
| Analytics Hub | BigQuery sharing |
| Looker Studio | Data Studio |
| Vertex AI | Gemini Enterprise Agent Platform |
| Cloud DLP | Sensitive Data Protection |

**Gone:** Pub/Sub Lite was scheduled to shut down on March 18, 2026.

## What to study most

- **BigQuery, Dataflow and Dataproc** come up a lot in exam reports
- **Choosing storage:** BigQuery, Bigtable, Spanner, Cloud SQL, AlloyDB, Cloud Storage, Memorystore
- **Governance:** Dataplex, personal data, column and row security
- **Newer topics:** Dataform, BigLake, Analytics Hub, Datastream
- **The classic path:** Pub/Sub → Dataflow → BigQuery

**Less important than in older mocks:** deep neural network theory, AI Platform machine tiers, memorizing commands, GKE for serving models.

## How to answer a question

1. Find the **limits** in the story: cost, speed, region, "no code changes", "least management".
2. Remove the answers that break a limit. Often two are left.
3. Compare those two on one detail, such as batch or streaming, or how you pay.
4. If both work, prefer the **simpler, more managed** one.

## How to study

- Trust the official docs more than old question banks.
- For each wrong answer, write down **why** it was wrong, and which section and product it belongs to.
- For AI, focus on **preparing data** (BigQuery ML, embeddings, RAG), not on theory.

## Official references

- [Exam guide](https://cloud.google.com/learn/certification/guides/data-engineer)
- [Sample questions](https://cloud.google.com/learn/certification/guides/data-engineer#sample-questions) (if available on the cert page)
- [Google Cloud architecture center — data](https://cloud.google.com/architecture/framework)

## My notes

<!-- Progress, exam date, score goals -->
