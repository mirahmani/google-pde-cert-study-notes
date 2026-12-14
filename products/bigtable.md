# Cloud Bigtable

## Tonight skim — high-yield (2026)

- **Row key design is the exam:** put high-cardinality / distributing prefix first (`device_id#timestamp`), **never** `timestamp#...` alone (hotspot).
- Reverse timestamps / hash prefixes / reverse domain names = anti-hotspot patterns.
- Multi-cluster = **eventual consistency**; strong consistency → **app profile, single-cluster routing**.
- Many tiny columns/cells in one row → **pack into fewer cells**; huge rows hurt.
- ~**70% storage/node** → add nodes; scaling nodes = **no downtime**; wait ~20 min after scale for stable perf.
- HDD→SSD: export → GCS → new SSD instance (can’t just “flip” disk type in place in classic scenarios).
- Node failure: **data not lost**.
- Key Visualizer for hotspot diagnosis.
- Vs Spanner: need SQL/relational strong global tx → Spanner; key-value wide-column mega-scale → Bigtable.

**Exam sections:** Store (3), Design reliability (1.2), Maintain (5)

## When to choose Bigtable

- Massive scale, wide-column, low-latency reads/writes
- Time series / IoT / ad events / operational analytics by key
- **Not** for multi-row SQL joins/ad-hoc BI → use BigQuery
- **Not** for strong global relational transactions → Spanner

## Consistency & replication

- Multi-cluster replication → **eventually consistent** by default.
- Need strong consistency → **app profile with single-cluster routing** (pick a primary cluster).

## Schema & performance (high-yield)

| Problem | Fix / cause |
|---------|-------------|
| Hotspotting | Bad row keys: sequential IDs, plain timestamps, non-reversed domain names |
| Better keys | Reverse timestamps, hash/salt prefixes, reverse domain names |
| Too many cells/columns per row | Combine small metrics into **fewer cells** (e.g. delimited / packed values) |
| Huge rows | Redesign; large rows hurt |
| HDD vs SSD | SSD for serving latency; HDD for cold/throughput-oriented archival-ish use |
| Switch HDD → SSD | Export (e.g. Avro) → GCS → load into **new SSD instance** |
| Storage ~70% per node | **Add nodes** (nodes process storage even though data lives on Colossus) |
| Scale nodes | Edit instance, change node count — **no downtime**; data redistributes |
| Slow after scale | Allow ~20 minutes for rebalancing to settle |
| Node failure | **Data not lost** |
| Bad perf tests | Don’t test with tiny data (<~300 GB) briefly; use realistic load |

## Development vs production

- Development instances are not for production performance expectations.

## Checklist from your mocks

- [ ] Single-cluster routing for strong consistency
- [ ] Hotspotting row-key patterns
- [ ] Pack many small metrics into fewer cells
- [ ] Add nodes at ~70% storage utilization
- [ ] Scale nodes without downtime
- [ ] HDD→SSD via export/reload
- [ ] Performance root causes list (schema, cells, nodes, HDD, network, recent scale)

## References

- [Bigtable overview](https://cloud.google.com/bigtable/docs/overview)
- [Schema design](https://cloud.google.com/bigtable/docs/schema-design)
- [Schema design for time series](https://cloud.google.com/bigtable/docs/schema-design-time-series)
- [Replication & consistency](https://cloud.google.com/bigtable/docs/replication-overview)
- [App profiles](https://cloud.google.com/bigtable/docs/app-profiles)
- [Performance](https://cloud.google.com/bigtable/docs/performance)
- [Modifying an instance](https://cloud.google.com/bigtable/docs/managing-clusters)

## My notes
