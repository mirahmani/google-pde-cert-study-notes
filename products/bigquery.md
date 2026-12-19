# BigQuery

## Tonight skim — high-yield (2026)

- Cost = **bytes scanned** (on-demand) or **slots** (editions/reservations).
- Always: **partition + cluster**, select needed columns, filter partitions.
- `SELECT *` and non-deterministic funcs (`CURRENT_TIMESTAMP`) → cost/cache pain.
- **Custom quotas** to cap users.
- External/BigLake over GCS for lake query; native tables for heavy warehouse work.
- Security ladder: dataset IAM → authorized views → **column policy tags** → **row access policies** → DLP de-id.
- Authorized view trap: remove raw `dataViewer` or users bypass the view.
- Export table → GCS; Data Transfer Service → into BQ from SaaS/schedules.
- BI: **materialized views**, **BI Engine**.
- ML: **BQML** in place; vector search / embeddings for RAG-ish workloads.
- Sharing: **Analytics Hub**.
- Editions (Standard / Enterprise / Enterprise Plus) + reservations for capacity governance.

**Deep dive:** [bigquery-views.md](bigquery-views.md) — logical vs MV, authorized views/datasets, limits, exam pickers.

**Exam sections:** Store (3), Analysis (4), Design (1), Maintain (5)

## Mental model

Serverless analytical warehouse. Cost ≈ **bytes scanned** (+ slots if reserved). Optimize with partition/cluster, selective columns, and caching.

## High-yield topics from your mocks

### Cost control

- Avoid `SELECT *`
- Non-deterministic functions (`CURRENT_TIMESTAMP`, `NOW`, etc.) can prevent cache reuse → higher cost
- **Custom quotas** at user level to cap bytes/query cost
- Partition filters, clustered tables, materialized views, BI Engine for dashboards

### External vs native tables

- JSON/Parquet/etc. in GCS → **external tables** for query-in-place
- Serious ETL / repeated analytics → external explore → load/transform into **native** tables

### Schema detection

- Auto-detect skew → often **non–UTF-8** encoding

### Security / sharing

- Restrict columns → **authorized views** (and/or policy tags), not broad `dataViewer` on the base dataset alone
- Many curated views → **authorized dataset** (same region); ACL budget **2,500** authorized resources
- Analytics Hub for cross-org sharing
- Details: [bigquery-views.md](bigquery-views.md)

### Export / transfer (don’t confuse)

| Need | Tool |
|------|------|
| BQ table → GCS (Avro/Parquet/CSV/JSON) | **Export table** |
| SaaS / scheduled transfers into BQ | **Data Transfer Service** |

### Environments

- Separate **projects** for dev/stage/prod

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
