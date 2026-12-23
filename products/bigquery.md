# BigQuery

**Exam sections:** Store (3), Analysis (4), Design (1), Maintain (5)

**Deep dive on views:** [bigquery-views.md](bigquery-views.md)

## In plain English

BigQuery is like a giant spreadsheet that answers SQL questions about billions of rows, often in seconds. There are no servers to manage. You bring data and questions, and Google brings the computers.

Most questions are about one of three things: **cost, speed or access**.

## How you pay

- **On-demand:** pay for the **data scanned**. Like a taxi, pay per trip.
- **Editions:** pay for **slots** (workers) over time. Like renting a car.

Storage is paid separately. Edition comparison: [5.3](../05-maintaining-and-automating/5.3-organizing-workloads.md)

## Make it cheaper and faster

1. Choose columns. Avoid `SELECT *`.
2. **Partition** the table, usually by date, and filter on it.
3. **Cluster** by the columns you often filter.
4. Let the **cache** help. An identical query is free for about **24 hours**, unless the table changed or the query uses something like `CURRENT_TIMESTAMP()`.
5. Use **materialized views** for repeated totals, and **BI Engine** for dashboards.
6. Set **custom quotas** so one user cannot scan too much.

**Partition vs cluster:** partitions are drawers labelled by date. Clustering sorts the papers inside each drawer.

## Leave files outside or load them?

| | External / BigLake table | Native table |
|---|---|---|
| Where is the data? | In Cloud Storage | Inside BigQuery |
| Speed | Slower | Faster |
| Pick it for | Looking at new files | Daily analysis and heavy work |

Typical path: external table → transform → native table.

## Who can see what?

From wide to narrow:

1. **Dataset access (IAM):** see everything in the dataset
2. **Authorized view:** see only what the view shows
3. **Policy tags:** hide certain columns
4. **Row access policies:** hide certain rows
5. **Masking:** show changed values, such as `****1234`

**Trap:** with an authorized view, users must **not** have `dataViewer` on the raw dataset, or they can skip the view.

Many views? Use an **authorized dataset** (same region). One dataset can list up to **2,500** authorized resources.

## Moving data

| Need | Tool |
|---|---|
| BigQuery → files in Cloud Storage | **Export table** (Avro, Parquet, CSV, JSON) |
| SaaS or scheduled loads → BigQuery | **BigQuery Data Transfer Service** |
| Share with other companies, no copy | **Analytics Hub** (new name: BigQuery sharing) |

## Also good to know

- **BigQuery ML:** build models with SQL. **Vector search:** find similar text, used for RAG.
- Automatic schema looks wrong → the file is probably not **UTF-8**.
- Use separate **projects** for dev, staging and production.

## Quick recap

Pay for data scanned. Choose columns, partition, cluster. External to explore, native to work. Share the view, not the raw table.

## Quick checklist

- [ ] Cost: SELECT *, cache killers, custom quotas
- [ ] External tables for GCS landing; native for warehouse
- [ ] UTF-8 for schema detect
- [ ] Authorized views for column subsetting
- [ ] Export vs Transfer Service
- [ ] Editions / reservations / batch vs interactive

## References

- [BigQuery docs](https://cloud.google.com/bigquery/docs)
- [Custom quotas](https://cloud.google.com/bigquery/docs/custom-quotas)
- [External tables](https://cloud.google.com/bigquery/docs/external-tables)
- [Exporting table data](https://cloud.google.com/bigquery/docs/exporting-data)
- [Authorized views](https://cloud.google.com/bigquery/docs/authorized-views)
- [Logical vs materialized views](https://cloud.google.com/bigquery/docs/logical-materialized-view-overview)
- [Query cache](https://cloud.google.com/bigquery/docs/cached-results)
- [Best practices — cost](https://cloud.google.com/bigquery/docs/best-practices-costs)
- Deep dive notes: [bigquery-views.md](bigquery-views.md)

## My notes
