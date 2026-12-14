# Pub/Sub

## Tonight skim — high-yield (2026)

- Global ingest buffer; **at-least-once** by default → consumers must be idempotent.
- Competing workers → **one shared subscription**; fan-out → multiple subscriptions.
- Push backlog / outstanding messages → **scale the subscriber**.
- Dead-letter topic after N delivery attempts.
- Ordering keys = per-key order (not global order).
- Schemas (Avro/Protobuf) on topics for quality.
- Optional: BigQuery/GCS subscriptions for light no-code landing.
- Kafka migrate → Pub/Sub (+ Dataflow for processing).
- Note: Pub/Sub Lite is niche/cost-capacity; standard Pub/Sub is the usual exam answer (Lite also approaching EOL messaging in industry notes — prefer standard unless question is explicitly Lite).

**Exam sections:** Ingest (2), Maintain (5)

## Role

Global, managed ingest/buffer. Common Kafka replacement for scalable pub/sub messaging.

## Patterns to memorize

| Scenario | Pattern |
|----------|---------|
| Stream ingest → transform → warehouse | Topic → **Dataflow** subscription → BigQuery |
| Work queue to many workers | **One shared subscription**; workers compete for messages |
| Fan-out to many systems | One topic, **multiple subscriptions** |
| Global producers | Usually **one topic** (global) — don’t over-shard by region unless required |

## Push vs pull

- Push: Pub/Sub POSTs to endpoint (e.g. GCE/GKE/Cloud Run).
- If `num_outstanding_messages` stays high with spikes → subscriber **underpowered**; scale the consumer.

## Checklist from mocks

- [ ] Shared subscription for competing consumers
- [ ] Kafka → Pub/Sub + Dataflow
- [ ] Outstanding messages → scale subscriber

## References

- [Pub/Sub overview](https://cloud.google.com/pubsub/docs/overview)
- [Subscriber overview](https://cloud.google.com/pubsub/docs/subscriber)
- [Monitoring](https://cloud.google.com/pubsub/docs/monitoring)

## My notes
