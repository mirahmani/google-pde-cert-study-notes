# Cloud Bigtable

**Exam sections:** Store (3), Design reliability (1.2), Maintain (5)

## In plain English

Bigtable is a huge, very fast phone book. If you know the name (the **row key**), you find the entry in milliseconds, even with billions of entries. But it is bad at questions like "how many people live on this street?"

**Good for:** sensor data, time series, ad events, anything read by key at very high speed.

**Not good for:**

- Reports and joins with SQL → **BigQuery**
- Transactions across many rows, worldwide → **Spanner**

## The row key matters most

Bigtable stores rows **sorted by row key**, and splits them between machines called **nodes**. Rows with similar keys sit on the same node.

A **hotspot** happens when most traffic goes to one node. Imagine a supermarket where every customer stands in the same queue while the other cashiers have nothing to do.

| Row key | Result |
|---|---|
| `timestamp` first | **Bad.** All new data goes to the same node |
| 1, 2, 3, 4… | **Bad.** Same reason |
| `device_id#timestamp` | **Good.** Many devices, so the work is spread |
| `com.google.maps` (reversed domain) | **Good.** Keeps one company's pages together |

**Rule:** start with something that has many different values, such as a device or user ID. Put the time after it.

### Two ideas that are often misunderstood

- **Reversed timestamp:** use it when you want the **newest rows first**, such as `device_id#reversed_timestamp`. It does **not** prevent hotspots, and it should not be at the start of the key.
- **Hashed keys:** Google recommends **against** them. A hash spreads the data, but you lose the useful sorting, and problems become harder to investigate. Older practice questions may still show a hash or "salt" as a fix. Prefer a better real key if it is offered.

To see hotspots, use **Key Visualizer**.

## More than one cluster

With several clusters, copies can differ for a moment (**eventually consistent**). If you must always read the latest write, use an **app profile with single-cluster routing**.

## Common problems

| Problem | What to do |
|---|---|
| Too many small cells in one row | Combine small values into fewer cells |
| Very large rows | Change the design |
| Storage near **70%** of the limit | Add nodes. Stay below **60%** if speed is critical |
| Need more power | Change the number of nodes. **No downtime** |
| Still slow right after adding nodes | Wait about **20 minutes** while data is redistributed |
| A node fails | **No data is lost.** Data is stored separately from the nodes |
| Need SSD but you have HDD | You cannot switch. Export → Cloud Storage → new SSD instance |
| Test results look bad | Test with enough data (about 300 GB or more) and for long enough |

**SSD or HDD?** SSD for fast apps, which is the usual answer. HDD only for very large data that is rarely read.

**Autoscaling** can add and remove nodes automatically.

Older mocks mention "development instances". They are not for measuring production speed.

## Quick recap

Fast lookup by key. Never start with a timestamp. `device_id#timestamp`. 70% storage → add nodes. Latest read needed → single-cluster routing.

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
