# BigQuery views

Appears in security (1.1), dashboards (4.1), sharing (4.3) and cost (5.1).

## In plain English

A **view** is a saved question. You give it a name and use it like a table.

| Type | Like | In short |
|---|---|---|
| **Logical view** | A recipe | Cooked fresh each time. Nothing is stored |
| **Materialized view (MV)** | A meal prepared in advance | Stored and kept updated. Faster and often cheaper |
| **Authorized view** | A shop window | Lets people see part of the data without entering the stock room |
| **Authorized dataset** | A whole street of shop windows | The same idea for many views at once |

The first two are about **how the result is made**. The last two are about **who may see it**. You can combine them: a materialized view can also be an authorized view.

## 1. Logical view

- Stores only the SQL. It runs again at every query.
- Always shows current data.
- You pay for the data it scans **each time**. A short `SELECT * FROM my_view` can still be expensive if the view reads big tables.

**Pick it for:** hiding complex SQL, giving a clean version of data, or queries that do not run often.

## 2. Materialized view

- BigQuery stores the result and refreshes it automatically when the source table changes.
- **Smart tuning:** BigQuery can use the MV even if your query asks the original table.
- You pay for storage and for refreshing. It is worth it when many people ask for the same totals.

**Pick it for:** dashboards that repeat the same sums and counts.

### Two kinds of materialized view

| | Incremental (normal) | Non-incremental |
|---|---|---|
| Refresh | Only the changes | Everything again |
| SQL allowed | Limited | Almost everything |
| Smart tuning | Yes, for most queries | No |
| How fresh | Always current | Can be old, up to the limit you set (`max_staleness`, 30 minutes to 3 days) |

**Edition trap:** the **Standard** edition cannot create or refresh MVs. It can only query existing ones. On-demand, Enterprise and Enterprise Plus can.

### Which one for speed?

| Need | Pick |
|---|---|
| Flexible SQL, not often used | Logical view |
| The same totals again and again | Incremental MV |
| Complicated SQL, slightly old data is fine | Non-incremental MV, or a scheduled query that writes a table |
| Queries only need some dates | Partition and cluster the table. No view needed |

A good combination: an MV for the totals, and a logical view on top for the final calculations.

## 3. Authorized view

**Problem:** analysts need sales numbers but must not see customer emails.

**Solution:**

1. Keep the raw table in dataset `raw_sales`.
2. Create a second dataset, `shared_views`, in the **same region**.
3. Create a view there without the email column.
4. On `raw_sales`, **authorize the view**.
5. Give analysts `dataViewer` on `shared_views`.
6. Give analysts `jobUser` on the project where they run queries.
7. Check that they have **no** access to `raw_sales`.

```
raw_sales  ← the VIEW may read this
    ↑
shared_views  ← ANALYSTS may read this
```

The view has permission to read the raw data. The person does not. **If you give analysts access to `raw_sales`, the protection is gone.**

### Other ways to hide data

| Method | Hides | Good for |
|---|---|---|
| Authorized view | Whatever the SQL leaves out | A clean version for a group |
| Row access policy | Rows | "Each manager sees only their region" |
| Policy tags | Columns | Sensitive columns in many tables |
| Separate table | Everything | The strictest separation, the least flexible |

## 4. Authorized dataset

You authorize a whole dataset of views. Every view in it, **now and in the future**, can read the source.

**Pick it when:** you have many views, or partners keep asking for new ones.

**Be careful:** anyone who can create a view in that dataset can expose the source data. If you need strict control, authorize views one by one.

**Example answer:** create `partner_views` in the same region → authorize that dataset on the source → give partners `dataViewer` on `partner_views` and permission to run jobs in their own project → give them nothing on the source.

## 5. Which one? Decide quickly

```
Who may see it?
  Other companies, with a catalog   → Analytics Hub (new name: BigQuery sharing)
  Many views                        → Authorized dataset
  One or a few views                → Authorized view
  Only some rows                    → Row access policy
  Only some columns                 → Policy tags (or authorized view)

How to make it faster or cheaper?
  Same totals again and again       → Materialized view (+ BI Engine for dashboards)
  Complicated SQL, may be a bit old → Non-incremental MV or scheduled query
  Only certain dates needed         → Partition and cluster
  Rarely used                       → Logical view is fine
```

## 6. Exam traps

| The question says | Answer |
|---|---|
| "Analysts see only non-personal columns" | Authorized view or policy tags, and **remove** raw access |
| "Partner needs many current and future views" | Authorized **dataset**, same region |
| "Dashboard is slow and expensive" | Materialized view, BI Engine, partition filter |
| "Window functions in a materialized view" | Non-incremental MV, or an MV with a logical view on top |
| "Standard edition, create an MV" | Not possible |
| "Read a view with TableDataList" | Not possible for views |
| "Put the authorized view in another region" | No, same region |
| "Give users access to the source so the view works" | Wrong. Authorize the **view**, not the user |

## 7. Fine print (read only if you have time)

**Logical views**

- Read only. You cannot insert, update or delete through a view.
- Views inside views: you can create up to 16 levels, but query only 15.
- The SQL can have up to 256K characters.
- No query parameters, temporary functions or temporary tables inside the view.
- You cannot query a view as part of a wildcard table query.
- If source columns change later, the listed schema of the view does not update by itself.
- GoogleSQL queries cannot use a view written in legacy SQL.
- Table names inside the view must include the dataset name.

**Materialized views**

- GoogleSQL only. No system variables, and no descriptions on single columns.
- You cannot build an MV on top of another MV.
- You cannot change its SQL. Delete it and create it again.
- You cannot insert, copy, export or load data directly in an MV.
- Incremental MVs: no window functions, no self-joins, no RIGHT or FULL OUTER joins. LEFT OUTER and UNION ALL have extra rules. You cannot filter or join on a calculated total inside the MV.
- The source cannot be `INFORMATION_SCHEMA`, a normal external table, a wildcard table or a snapshot. BigLake tables with metadata cache are the main exception. Support for logical views as a source is limited.
- If you delete the source table, create both the table and the MV again.
- Up to 100 MVs per source table in one project, 500 in the organization.
- One refresh can run for at most 12 hours.

**Authorized views and datasets**

- One dataset can list up to **2,500** authorized resources (views, datasets and functions together).
- A deleted authorized view can stay in the list for about 24 hours and still counts.
- You cannot create an authorized view on a secondary replica.

## Quick recap

Logical = recipe. Materialized = prepared meal. Authorized view = shop window. Authorized dataset = many shop windows. Never give users the raw dataset.

## Quick checklist

- [ ] Logical = virtual, full SQL, pay per scan every time  
- [ ] MV = stored, limited (incremental) SQL, refresh+storage cost, smart tuning  
- [ ] Authorized view = share subset; users on view dataset only  
- [ ] Authorized dataset = scale sharing; future views inherit  
- [ ] Same region for authorized patterns  
- [ ] ACL budget 2,500 authorized resources  
- [ ] Nesting: logical ≤15 queryable levels; MV cannot nest on MV  
- [ ] MV editions: Standard cannot create/refresh  
- [ ] Don’t confuse with Analytics Hub / DLP / policy tags  


## References (official)

- [Overview — logical vs materialized](https://cloud.google.com/bigquery/docs/logical-materialized-view-overview)
- [Logical views intro](https://cloud.google.com/bigquery/docs/views-intro)
- [Materialized views intro](https://cloud.google.com/bigquery/docs/materialized-views-intro)
- [Create materialized views](https://cloud.google.com/bigquery/docs/materialized-views-create)
- [Authorized views](https://cloud.google.com/bigquery/docs/authorized-views)
- [Authorized datasets](https://cloud.google.com/bigquery/docs/authorized-datasets)
- [Quotas — views](https://cloud.google.com/bigquery/quotas#views)
- [BI Engine](https://cloud.google.com/bi-engine/docs)
- [Analytics Hub](https://cloud.google.com/bigquery/docs/analytics-hub-introduction)

## My notes

<!-- Wrong-answer writeups from mocks go here -->
