# Pub/Sub

**Exam sections:** Ingest (2), Maintain (5)

## In plain English

Pub/Sub is a **post office for data**. Apps drop messages in, and other systems collect them. The sender does not need to know who reads them, and messages wait safely if a reader is slow.

| Word | Meaning |
|---|---|
| **Publisher** | The sender |
| **Topic** | The mailbox where messages arrive. It is global |
| **Subscription** | A delivery list. Each subscription gets its own copy of every message |
| **Subscriber** | The reader |
| **Ack** (acknowledge) | "I received it, you can remove it" |

## One subscription or many?

This is a very common question.

- **Share the work:** many workers use **one subscription**. Each message goes to one worker. Like several cashiers serving one queue.
- **Everyone gets a copy:** give each system **its own subscription**. Like a newspaper sent to every reader.

## Push or pull?

- **Pull:** the reader asks for messages. Good for high volume.
- **Push:** Pub/Sub sends messages to a web address, such as Cloud Run.

## Things to know

- **At least once:** by default, a message can arrive twice. Readers must handle duplicates safely. Pull subscriptions can also turn on **exactly-once delivery**.
- **Ordering key:** keeps messages in order **for one key**, such as one customer. It does not order everything.
- **Dead-letter topic:** after several failed attempts, the message moves to a separate topic.
- **Schema:** checks that messages have the right format (Avro or Protobuf).
- **BigQuery and Cloud Storage subscriptions:** save messages directly, without Dataflow. Good when little or no transformation is needed.

## Patterns to memorize

| Situation | Answer |
|---|---|
| Events → clean → analyze | Pub/Sub → **Dataflow** → BigQuery |
| Events → store, almost no changes | Pub/Sub → **BigQuery subscription** |
| Many workers share the work | **One shared subscription** |
| Several systems need every message | One topic, **several subscriptions** |
| Producers all over the world | Usually **one topic** |
| Messages keep piling up (`num_outstanding_messages` high) | The reader is too weak. **Give it more power** |
| Replace Kafka with a managed global service | **Pub/Sub** (+ Dataflow to process) |
| Must keep the Kafka API | Managed Service for Apache Kafka |

## Out of date: Pub/Sub Lite

Google scheduled Pub/Sub Lite to shut down on **March 18, 2026**. If an old practice question offers it, treat it as a wrong answer and choose standard Pub/Sub.

## Quick recap

One subscription = share the work. Many subscriptions = everyone gets a copy. Messages piling up = make the reader stronger. Always expect duplicates.

## Checklist from mocks

- [ ] Shared subscription for competing consumers
- [ ] Kafka → Pub/Sub + Dataflow
- [ ] Outstanding messages → scale subscriber

## References

- [Pub/Sub overview](https://cloud.google.com/pubsub/docs/overview)
- [Subscriber overview](https://cloud.google.com/pubsub/docs/subscriber)
- [Monitoring](https://cloud.google.com/pubsub/docs/monitoring)

## My notes
