# Dataproc

## Tonight skim — high-yield (2026)

- Lift **Spark/Hadoop/Hive** jobs; put data on **GCS** (HDFS on GCS connector patterns).
- Ephemeral clusters for batch jobs; persistent if always-on.
- BigQuery connector for Spark↔BQ; clean temp GCS on failure.
- If requirement is “SQL analytics warehouse,” answer is often **BigQuery**, not Dataproc.
- Autoscale clusters; shut down idle job clusters to save cost.

**Exam sections:** Ingest (2), Maintain (5.1)

## Role

Managed Hadoop/Spark. Best for migrating existing Spark/Hadoop workloads. Prefer **GCS** over HDFS for durable storage.

## Patterns

| Scenario | Approach |
|----------|----------|
| Migrate ORC / Spark jobs | Dataproc + Cloud Storage |
| Need SQL analytics warehouse | Prefer BigQuery (don’t force Dataproc if requirement is SQL BI) |
| Read/write BigQuery | BigQuery connector (init action); may stage temp files in GCS — clean up on failure |
| Occasional jobs | Ephemeral / job-scoped clusters |
| Always-on Spark | Persistent cluster |

## References

- [Dataproc docs](https://cloud.google.com/dataproc/docs)
- [Dataproc on GCS](https://cloud.google.com/dataproc/docs/concepts/data/cloud-storage)
- [Spark BigQuery connector](https://cloud.google.com/dataproc/docs/tutorials/bigquery-connector-spark-example)

## My notes
