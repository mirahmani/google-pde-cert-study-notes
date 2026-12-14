# Dataflow & Apache Beam

## Tonight skim — high-yield (2026)

- Default for **custom stream+batch ETL** on GCP.
- Windows + watermarks + allowed lateness + triggers = late-data questions → see deep dive below.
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

## Windows, watermarks & late data (deep dive)

Streaming data is **unbounded** (never “ends”), so you can’t wait forever to aggregate. You slice the stream into **windows in event time**, then use a **watermark** to decide when a slice is probably complete.

### Two clocks (memorize this)

| Clock | Meaning |
|--------|---------|
| **Event time** | When the event *actually happened* (timestamp in the message) |
| **Processing time** | When Dataflow *saw* the event (worker wall clock) |

- **Which window?** → always by **event time**
- **Late or not?** → compare arrival against **watermark + allowed lateness** (processing time only tells you *when it showed up*)

```mermaid
flowchart LR
  E[Event time: 10:04 in payload] --> W[Assign to window by event time]
  P[Processing time: arrives 10:18] --> L[Check watermark + lateness]
```

### Window types

All windows are defined on **event time**, not arrival time.

#### Fixed (tumbling)

- Non-overlapping chunks: `[10:00–10:05)`, `[10:05–10:10)`, …
- Each event falls in **exactly one** window
- Exam cues: “every 5 minutes,” “hourly totals”

#### Sliding

- Fixed **size**, advances by a **period** (windows **overlap**)
- Example: size 5 min, period 1 min → `[10:00–10:05)`, `[10:01–10:06)`, …
- One event can sit in **many** windows
- Exam cues: “rolling,” “last N minutes every M minutes”

#### Session

- Gap-based per **key**: keep extending while events keep coming; close after silence ≥ gap
- Windows differ per key (not a global clock grid)
- Exam cues: “inactivity gap,” “user session”

| Type | Overlap? | Typical cue |
|------|----------|-------------|
| Fixed | No | every N minutes / hourly |
| Sliding | Yes | rolling / last N every M |
| Session | Per key | inactivity gap / session |

### Watermark

The **watermark** is Dataflow’s estimate of event-time progress:

> “I believe I’ve seen (almost) all events with event time **≤ W**.”

- As `W` passes a window’s end, Beam can **close** that window and emit a result (subject to triggers / lateness).
- Watermarks can be **wrong** — data can still arrive late → that’s why **allowed lateness** exists.

### Allowed lateness

How long *after the window ends* (in event time) you’ll still accept stragglers into that **same** window.

- Within lateness + late firings enabled → **late update** to the original window
- Beyond lateness → drop / garbage-collect (not reassigned to a “later” wall-clock window)

### Triggers (when to emit)

| Firing | Meaning |
|--------|---------|
| Early | Speculative result before watermark passes window end |
| On-time | When watermark passes window end |
| Late | After that, if late data arrives within allowed lateness |

### Classic exam scenario

- Window: `10:00–10:05`
- Allowed lateness: **10 minutes**; on-time already fired; **late firings still enabled**
- Watermark: `10:11`
- At wall clock `10:18`, event timestamped **`10:04`** arrives

**What happens?**

1. Event time `10:04` → window `10:00–10:05` (assignment by event time).
2. Late vs watermark, but still within allowed lateness + late triggers on.
3. → **Include in `10:00–10:05` and emit a late update**.

Not discarded. Not moved to `10:15–10:20`. Processing time only explains arrival delay.

```mermaid
flowchart TB
  A["Event timestamp 10:04"] --> B["Which window? → 10:00–10:05"]
  B --> C{"Past watermark?"}
  C -->|No| D[On-time / early pane]
  C -->|Yes| E{"Within allowed lateness?"}
  E -->|Yes + late trigger on| F[Late update to same window]
  E -->|No| G[Drop / garbage-collect]
```

### Memory hook

- **Window = where** (event time)
- **Watermark = how complete we think that where is**
- **Lateness = grace period for stragglers**
- **Trigger = when to emit** (early / on-time / late)

### Quick self-check

1. Sliding vs fixed? → overlapping vs not
2. Session? → gap of inactivity per key
3. Late event: which window? → **event timestamp**, always
4. Dropped? → only if beyond **allowed lateness** (or late firings off / GC’d)

## Ops notes

- Use templates / Flex Templates for deploy repeatability.
- Idempotent sinks matter for retries.

## Checklist from mocks

- [ ] Streaming stack: Pub/Sub → Dataflow → BigQuery
- [ ] Flatten before shared PTransform
- [ ] Conditional/loop logic lives inside transforms / Beam patterns
- [ ] Fixed vs sliding vs session (exam cues)
- [ ] Late data → same event-time window; lateness decides keep vs drop
- [ ] On-time fired + late firings on → late update, not re-window by wall clock

## References

- [Dataflow docs](https://cloud.google.com/dataflow/docs)
- [Beam programming model](https://cloud.google.com/dataflow/docs/concepts/beam-programming-model)
- [Windowing](https://cloud.google.com/dataflow/docs/concepts/windowing)
- [Late data](https://cloud.google.com/dataflow/docs/concepts/streaming-pipelines#late-data)
- [Watermarks](https://cloud.google.com/dataflow/docs/concepts/streaming-pipelines#watermarks)

## My notes
