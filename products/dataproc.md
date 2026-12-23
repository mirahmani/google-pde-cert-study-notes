# Dataproc

**Exam sections:** Ingest (2), Maintain (5.1)

> **New name (2026): Managed Service for Apache Spark.** It covers both the cluster version (old name: Dataproc) and the serverless version. The v4.2 exam guide still says **Dataproc**.

## In plain English

Many companies already have **Spark** or **Hadoop** jobs, tools for processing big data on a group of computers. Dataproc lets them run the same jobs on Google Cloud with few changes.

**If the question says Spark, Hadoop or Hive, and "few code changes", think Dataproc.**

| Word | Meaning |
|---|---|
| **Cluster** | A group of computers working together |
| **HDFS** | Storage on the cluster's own disks. Gone when the cluster is deleted |
| **Hive** | SQL for Hadoop |

## The most important rule

Store data in **Cloud Storage**, not HDFS. The cluster is only for computing. Then you can delete the cluster and keep the data.

## Three ways to run it

| Way | Pick it when |
|---|---|
| **Ephemeral cluster** | Jobs run sometimes. Create → run → delete. Saves money |
| **Persistent cluster** | It is used all day, or nobody can wait for start-up |
| **Serverless Spark** | You want to run Spark and not manage any cluster |

Clusters can also **autoscale**: add workers when busy, remove them when quiet.

## Patterns

| Situation | Answer |
|---|---|
| Move ORC files and Spark jobs to Google Cloud | Dataproc + Cloud Storage |
| The real need is SQL reports | **BigQuery**, not Dataproc |
| Spark must read or write BigQuery | Use the **Spark BigQuery connector** |
| "Spark, but no cluster to manage" | **Serverless Spark** |

**About the connector:** it is already installed on image version **2.1 and later**. Older material says to add it with an initialization action. It may leave temporary files in Cloud Storage when a job fails, so clean them up.

## Quick recap

Existing Spark or Hadoop → Dataproc. Data in Cloud Storage. Delete clusters you do not use.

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
