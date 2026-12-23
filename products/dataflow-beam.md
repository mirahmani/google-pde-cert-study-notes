# Dataflow & Apache Beam

**Exam sections:** Ingest (2), Design reliability (1.2)

## In plain English

Dataflow is a **factory line for data**. Data comes in at one end, passes through several stations, and comes out clean at the other end.

- **Apache Beam** = the instructions you write.
- **Dataflow** = the factory that runs them. Google adds and removes workers for you.

The same code can handle **batch** (a finished pile of data) and **streaming** (data that never stops).

Typical use: **Pub/Sub → Dataflow → BigQuery**, Cloud Storage or Bigtable.

## When to pick it

| Situation | Pick |
|---|---|
| New pipeline, especially streaming | **Dataflow** |
| You already have Spark or Hadoop code | **Dataproc** |
| The team wants drag and drop | **Cloud Data Fusion** |
| Data is already in BigQuery and SQL is enough | **Dataform** |

## Part 1: Building blocks

| Beam word | Simple meaning |
|---|---|
| **PCollection** | A pile of data |
| **PTransform** | A station that changes the pile |
| **Pipeline** | All stations connected |

### Work on one record at a time

| Transform | What it does | Example |
|---|---|---|
| **Map** | One in, one out | Change a date format |
| **FlatMap** | One in, many out | Split a sentence into words |
| **Filter** | Keep or remove | Remove test orders |
| **ParDo** (with a **DoFn**) | Your own code, any number of results | Complicated rules, `if`/`else` |

You do not write a normal `for` loop over the whole pile. The logic goes **inside** a ParDo, and Beam runs it for each record.

### Group and add up

| Transform | What it does |
|---|---|
| **GroupByKey** | Puts records with the same key together |
| **Combine** / **CombinePerKey** | Sum, count or average. Better than GroupByKey for large totals |

### Put piles together or split them

| Transform | What it does | Exam cue |
|---|---|---|
| **Flatten** | Stacks piles with the **same format** into one | "Same step for two CSV files" |
| **CoGroupByKey** | Matches records from different piles by key | "Join orders with customers" |
| **Partition** | Splits one pile into a fixed number of piles | "Split by region" |

**Classic trap:** two CSV files with the same columns need the same step → **Flatten**, then one transform. Not CoGroupByKey.

### Extra inputs and outputs

- **Side input:** a small lookup list every worker can read, such as country codes.
- **Side output:** a second exit. Use it for bad records (**dead-letter**), so the main line keeps moving.

**Memory help:** ParDo = your own code · Flatten = stack · CoGroupByKey = match · Combine = add up · side input = lookup list · side output = exit for bad data.

## Part 2: Time in streaming

### Two clocks

Imagine a postcard. It has the date it was **written**, and the date it **arrived**.

| Clock | Meaning |
|---|---|
| **Event time** | When it really happened (written) |
| **Processing time** | When Dataflow received it (arrived) |

**Rule: an event belongs to the window of its event time.** When it arrived does not change that.

### Windows: cutting the stream into pieces

| Window | How it works | Exam words |
|---|---|---|
| **Fixed** (tumbling) | 10:00–10:05, 10:05–10:10. No overlap. Each event is in one window | "every 5 minutes", "hourly" |
| **Sliding** | 10:00–10:05, 10:01–10:06. Overlap. One event can be in many windows | "rolling", "last 5 minutes, every minute" |
| **Session** | Continues while events keep coming. Ends after a quiet gap. Separate for each user (key) | "inactivity", "user session" |

### Watermark: "I think everything has arrived"

A teacher collects homework. At some point she says, "I think everyone has handed it in up to Monday." That is the **watermark**. It is a good guess, but it can be wrong.

When the watermark passes the end of a window, Dataflow can give the result for that window.

### Allowed lateness: extra time

The teacher accepts late homework for a short time after the deadline. That is **allowed lateness**.

- Late, but inside the extra time → the **original** window is updated.
- Later than that → dropped.

### Triggers: when to show a result

| Trigger | When |
|---|---|
| **Early** | A first estimate, before the window is complete |
| **On time** | When the watermark passes the end of the window |
| **Late** | Again, when late data arrives inside the extra time |

### Example exam question

- Window: 10:00–10:05
- Allowed lateness: 10 minutes, late results are switched on
- The watermark is at 10:11
- At 10:18 on the clock, an event arrives. It happened at **10:04**

**What happens?**

1. It happened at 10:04, so it belongs to window **10:00–10:05**.
2. The window ended at 10:05. With 10 extra minutes, it accepts late data until the **watermark** reaches 10:15.
3. The watermark is only at 10:11, so the event is accepted.
4. Dataflow sends an **updated result for 10:00–10:05**.

It is not dropped, and it does not go into a 10:15 window. The trick in the question is the wall clock time 10:18. Compare with the **watermark**, not the wall clock.

```mermaid
flowchart TB
  A["Event happened at 10:04"] --> B["Belongs to window 10:00–10:05"]
  B --> C{"Has the watermark passed 10:05?"}
  C -->|No| D["Normal result"]
  C -->|Yes| E{"Still inside allowed lateness?"}
  E -->|"Yes, late results on"| F["Update the same window"]
  E -->|No| G["Drop it"]
```

## Part 3: Running it well

- **Duplicates:** Dataflow can process each record exactly once, but the sender may send the same event twice. Remove duplicates with a **business key**, such as an order ID. The place you write to must also be safe for retries.
- **Watch the lag:** set alerts on **system lag** and **data freshness**. High numbers mean the pipeline is falling behind.
- **Flex Templates:** package the pipeline once and run it many times. Good for CI/CD and for starting jobs with Scheduler.

## Quick recap

- Window = which group (event time)
- Watermark = "I think everything has arrived"
- Lateness = extra time
- Trigger = when to show the result
- Same format → Flatten. Match by ID → CoGroupByKey. Bad data → side output.

## Checklist from mocks

- [ ] Streaming stack: Pub/Sub → Dataflow → BigQuery
- [ ] Flatten before shared PTransform (not CoGroupByKey for same-schema merge)
- [ ] Conditional/loop logic lives inside ParDo / DoFn
- [ ] Side outputs for dead-letter; side inputs for lookup enrichment
- [ ] Combine vs GroupByKey for aggregations
- [ ] Fixed vs sliding vs session (exam cues)
- [ ] Late data → same event-time window; lateness decides keep vs drop
- [ ] On-time fired + late firings on → late update, not re-window by wall clock

## References

- [Dataflow docs](https://cloud.google.com/dataflow/docs)
- [Beam programming model](https://cloud.google.com/dataflow/docs/concepts/beam-programming-model)
- [Pipeline transforms](https://cloud.google.com/dataflow/docs/guides/transforms)
- [Windowing](https://cloud.google.com/dataflow/docs/concepts/windowing)
- [Late data](https://cloud.google.com/dataflow/docs/concepts/streaming-pipelines#late-data)
- [Watermarks](https://cloud.google.com/dataflow/docs/concepts/streaming-pipelines#watermarks)

## My notes
