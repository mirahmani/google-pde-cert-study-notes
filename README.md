# Google Professional Data Engineer — Study Notes

Personal study notes aligned to the official [Professional Data Engineer exam guide](https://cloud.google.com/learn/certification/guides/data-engineer).

## How this repo is organized

```
google-pde-cert-study-notes/
├── 00-exam-overview/                 # Domains, weights, study strategy
├── 01-designing-data-processing-systems/   (~22%)
├── 02-ingesting-and-processing-data/       (~25%)  ← largest section
├── 03-storing-the-data/                    (~20%)
├── 04-preparing-and-using-data/            (~15%)
├── 05-maintaining-and-automating/          (~18%)
└── products/                         # Cross-cutting service deep dives
```

- **`01`–`05`** mirror the exam guide sections. Each folder has a `README.md` (section map) plus one markdown file per subsection. Fill these as you study.
- **`products/`** holds deeper notes for services that show up across multiple sections (Bigtable, BigQuery, Pub/Sub, Dataflow, etc.). Use these when a mock question is product-specific.

## Suggested study order (based on mock wrong answers)

1. [`products/bigtable.md`](products/bigtable.md) — largest gap
2. [`products/bigquery.md`](products/bigquery.md) — cost, external tables, access
3. Section **02** + [`products/pubsub.md`](products/pubsub.md) + [`products/dataflow-beam.md`](products/dataflow-beam.md)
4. Section **03** (storage selection) and **01** (design/migration)
5. Section **05** (ops, cost, monitoring)
6. Section **04** (viz, AI/ML prep, sharing)

## Sources used for seeding

- Official exam guide (local PDF)
- Wrong answers from `Mock Test - Cloud Guru.pdf` and `WL - MockTest1.pdf`
- Google Cloud documentation links in each note

## Tonight skim — high-yield (2026)

Every note file now has a **Tonight skim — high-yield (2026)** section near the top — start there.

**90-minute path:** `products/bigtable` → `products/bigquery` → `products/dataflow-beam` → `products/pubsub` → `03/.../3.1` + `3.4` (Dataplex/BigLake) → `01/.../1.1` (security) → `02/.../2.2` (streaming) → `04/.../4.2` (BQML/RAG).

## How to use these notes

1. Skim the subsection file (concepts + “exam traps”).
2. Read the linked official docs.
3. Add your own examples, diagrams, and “why wrong” notes under **My notes**.
4. After each mock, append missed questions to the relevant file.
