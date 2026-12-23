# Section 2: Ingesting and processing the data (~25%)

## In plain English

This is the largest section. It is about bringing data in and cleaning it. If you remember one thing, remember this line:

**Pub/Sub (receive) → Dataflow (clean and group) → BigQuery (store and analyze)**

## What is inside

| File | The simple question it answers |
|------|--------|
| [2.1 Planning pipelines](2.1-planning-pipelines.md) | Where does data come from, and where does it go? |
| [2.2 Building pipelines](2.2-building-pipelines.md) | How do we clean and group it? |
| [2.3 Deploying and operationalizing](2.3-deploying-operationalizing.md) | How does it run by itself, safely? |

## Quick recap

| Tool | In one line |
|---|---|
| Dataflow | New pipelines, streaming and batch |
| Dataproc | Existing Spark and Hadoop |
| Data Fusion | Drag and drop |
| Scheduler | Alarm clock |
| Workflows | Short to-do list |
| Composer | Project manager for many tasks |

## Related product notes

- [Pub/Sub](../products/pubsub.md)
- [Dataflow / Beam](../products/dataflow-beam.md)
- [Dataproc](../products/dataproc.md)
