# Dataflow & Apache Beam

## Tonight skim — high-yield (2026)

- Default for **custom stream+batch ETL** on GCP.
- Windows + watermarks + allowed lateness + triggers = late-data questions.
- Exactly-once with supporting sinks; still dedupe on **business keys** when publishers retry.
- Dead-letter via **side outputs**.
- Flatten vs join (CoGroupByKey).
- Autoscaling workers; alert on **data freshness / system lag**.
- Flex Templates for CI/CD & Scheduler kicks.
- Vs Dataproc: prefer Dataflow unless Spark/Hadoop ecosystem migration is the point.
- Vs Data Fusion: prefer Fusion for UI/low-code; Dataflow for code-heavy/streaming-first.

**Exam sections:** Ingest (2), Design reliability (1.2)

## Role

Unified **batch + streaming** processing. Typical middle tier: Pub/Sub → Dataflow → BigQuery/GCS/Bigtable.

## Beam concepts

| Concept | Meaning |
|---------|---------|
| `PCollection` | Distributed dataset |
| `PTransform` | Processing step |
| **Flatten** | Merge same-type collections into one before a shared transform |
| **CoGroupByKey / Join** | Combine by related keys (not for “same transform twice”) |
| Windows | Fixed / sliding / session for unbounded data |
| Watermark / lateness | Completeness of event-time data |

## Ops notes

- Use templates / Flex Templates for deploy repeatability.
- Idempotent sinks matter for retries.

## Checklist from mocks

- [ ] Streaming stack: Pub/Sub + Dataflow + BigQuery
- [ ] Flatten before shared PTransform
- [ ] Conditional/loop logic lives inside transforms / Beam patterns

## References

- [Dataflow docs](https://cloud.google.com/dataflow/docs)
- [Beam programming model](https://cloud.google.com/dataflow/docs/concepts/beam-programming-model)
- [Windowing](https://cloud.google.com/dataflow/docs/concepts/windowing)

## My notes
