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

### Ephemeral vs persistent (layman)

- **Ephemeral** = temporary. Spin up a cluster for a job (or short burst), run it, shut down → stop paying for VMs.
  - Analogy: food truck for one event — cook, then leave. Don’t keep a restaurant open 24/7 for Saturday-only work.
- **Persistent** = leave the cluster running. Always ready / low startup lag, but you pay even when idle.
- Exam cue: occasional / batch / cost-sensitive → **job/ephemeral**. Always-on / interactive / minimize wait → **persistent**.

### When Dataproc is preferable

- Prefer Dataproc when the point is **keeping / migrating Spark, Hadoop, Hive** (lift-and-shift, ORC/Parquet lake jobs, existing Spark libs).
- Put durable data on **GCS**, not HDFS.
- Prefer something else when:
  - New stream+batch ETL (Beam) → **Dataflow**
  - SQL analytics warehouse / BI → **BigQuery**
  - GUI / low-code ETL → **Data Fusion**
  - Schedule many dependent jobs → **Composer/Workflows** (Dataproc can still be the compute)

**One-liner:** Dataproc = “keep Spark/Hadoop.” Dataflow = “new managed pipelines.” BigQuery = “SQL warehouse.”

### Vs Dataflow (cluster management)

| | Dataproc | Dataflow |
|---|----------|----------|
| Mental model | You manage a **Spark/Hadoop cluster** lifecycle | You submit a **Beam pipeline**; Google runs workers |
| Ephemeral idea | Create → run → delete the cluster (or job-scoped) | Workers appear for the job and go away — you never “own” a cluster |
| Cost trap | Idle **persistent** cluster still bills | Pay while the job runs (batch ends → workers stop; streaming = pay while job is live) |
| Pick when | Existing Spark/Hadoop stack | Pub/Sub → transform → BQ without Spark baggage |

**One-liner:** Dataproc makes cluster lifecycle a product decision; Dataflow hides the cluster and leaves you with the pipeline.
