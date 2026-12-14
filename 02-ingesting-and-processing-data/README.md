# Section 2 — Ingesting and processing the data (~25%)

## Tonight skim — high-yield (2026)

**Default streaming answer:** Pub/Sub → Dataflow (windows/watermarks/lateness) → BigQuery.

**Tool picker:** Dataflow = managed Beam stream+batch · Dataproc = Spark/Hadoop migrate · Data Fusion = GUI · Composer = complex DAGs · Scheduler = simple cron · Workflows = light API orchestration.

Largest exam section. Classic pattern to know cold:

**Pub/Sub (ingest/buffer) → Dataflow/Beam (transform) → BigQuery (warehouse)**

## Subsections

| File | Topic |
|------|--------|
| [2.1-planning-pipelines.md](2.1-planning-pipelines.md) | Sources/sinks, orchestration logic, networking, encryption |
| [2.2-building-pipelines.md](2.2-building-pipelines.md) | Batch vs streaming, service choice, cleansing, AI enrichment |
| [2.3-deploying-operationalizing.md](2.3-deploying-operationalizing.md) | Composer, Workflows, CI/CD |

## Related product deep dives

- [Pub/Sub](../products/pubsub.md)
- [Dataflow / Beam](../products/dataflow-beam.md)
- [Dataproc](../products/dataproc.md)
