# Google Professional Data Engineer — Study Notes

Personal study notes aligned to the official [Professional Data Engineer exam guide](https://cloud.google.com/learn/certification/guides/data-engineer).

## How this repo is organized

```
google-pde-cert-study-notes/
├── 00-exam-overview/                 # Exam format, name changes, glossary
├── 01-designing-data-processing-systems/   (~22%)
├── 02-ingesting-and-processing-data/       (~25%)  ← largest section
├── 03-storing-the-data/                    (~20%)
├── 04-preparing-and-using-data/            (~15%)
├── 05-maintaining-and-automating/          (~18%)
└── products/                         # Cross-cutting service deep dives
```

- **`01`–`05`** mirror the exam guide sections. Each folder has a `README.md` (section map) plus one markdown file per subsection.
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

## How to use these notes

Every topic file has the same shape:

1. **In plain English:** the idea, with an everyday example. Start here.
2. **The main part:** tables that help you choose.
3. **Exam traps or cues:** what questions try to confuse.
4. **Quick recap:** a few lines for the night before the exam.
5. **Checklist, References, My notes.**

New to a word? Look in the [glossary](00-exam-overview/glossary.md). Product name looks different in the docs? See the [2026 name changes](00-exam-overview/README.md#product-names-changed-in-2026).

After each mock test, add the questions you missed under **My notes**, with the reason.

## Only 90 minutes?

Read only **In plain English** and **Quick recap** in this order:

`products/bigtable` → `products/bigquery` → `products/dataflow-beam` → `products/pubsub` → `3.1` + `3.4` → `1.1` → `2.2` → `4.2` → `5.3`
