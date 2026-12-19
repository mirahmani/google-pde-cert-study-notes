# BigQuery views (deep dive)

Exam-heavy topic across **Design (1.1 security)**, **Analysis (4.1 BI / 4.3 sharing)**, and **Maintain (5.1 cost)**. Questions are usually picker problems: *logical vs materialized*, *authorized view vs authorized dataset vs policy tags*, *same-region*, *revoke raw `dataViewer`*.

## Tonight skim — high-yield (2026)

**Two storage mechanics + one sharing pattern:**

| Kind | What it is | Exam “when” |
|------|------------|-------------|
| **Logical (standard) view** | Virtual SQL; re-runs every query; no extra storage | Abstract joins, security subset, flexible SQL |
| **Materialized view (MV)** | Stores precomputed results; auto-refresh; smart tuning | Repeated dashboard aggregates / cost+latency |
| **Authorized view / authorized MV** | Sharing pattern on either view type | Share subset **without** raw table IAM |
| **Authorized dataset** | Authorize *all current+future views* in a dataset | Many curated views / multi-tenant; avoid 2,500 ACL spam |

**Must-know traps:**
1. Grant analysts **`dataViewer` on the view dataset**, **not** on the raw source — or they bypass the view.
2. Source dataset + view dataset must be **same region** for authorized views.
3. Slow BI → **materialized views** and/or **BI Engine** (not “grant more slots” as first answer).
4. Many partner views → **authorized dataset**, not one-by-one authorized views.
5. MV ≠ free: storage + refresh compute; **Standard edition cannot create/refresh** MVs (query existing only).
6. Don’t confuse with **Analytics Hub** (cross-org listings) or **row/column policy tags** (table-level ACL).

---

## 1. Mental model — three axes

Think of every exam question as picking on **one axis**:

```
Axis A — Persistence:   logical (virtual)  vs  materialized (stored)
Axis B — Authorization: ordinary IAM       vs  authorized view/dataset
Axis C — Scope:         one view           vs  whole view dataset
```

Authorized ≠ a third view engine. It is **who may read the base tables**: the *view* (or *view dataset*) is granted access; the *user* is not.

```
[raw_dataset]  ←authorize←  [view in shared_views_dataset]
                                   ↑
                         dataViewer to analysts
                         (NO dataViewer on raw_dataset)
```

---

## 2. Logical (standard) views

### What they are

- Default BigQuery view type.
- Defined by a SQL query; **stores no data**.
- Engine **expands** the view into the underlying query every time.
- Results always reflect current base tables.

### Optimized for (exam language)

- Security / logical abstraction
- Reusable complex joins & calculations
- BI / Analytics Hub *sources* when you need a curated shape without materializing

### Strengths

- No storage or refresh cost
- Full GoogleSQL flexibility (window funcs, UDFs, all join types)
- Always fresh

### Limitations (official)

| Limit | Detail |
|-------|--------|
| Read-only | No INSERT/UPDATE/DELETE through the view |
| Re-executes every query | Cost = bytes scanned in referenced tables/fields |
| Nesting | Create up to **16** nested levels; **query** limited to **15** |
| View SQL length | Defining GoogleSQL query ≤ **256K** characters |
| No query parameters in view body | Can’t parameterize the view definition itself |
| No temp UDFs / temp tables in definition | |
| No wildcard-table query referencing a view | |
| Schema snapshot | Reported schema stored at create time; underlying column adds/drops don’t auto-update the *reported* schema (queries still return accurate data) |
| SQL dialect mix | GoogleSQL query can’t reference a legacy-SQL-defined view |
| TableDataList API | Can’t use `TableDataList` to read a view |
| Qualified refs | References inside the view must be dataset-qualified |

### Pricing reminder

Billed like a normal query: **total data in all fields referenced** (directly or via nested views). A “cheap-looking” `SELECT * FROM expensive_view` still scans what the view expands to.

---

## 3. Materialized views

### What they are

Precomputed views that **periodically store** query results. BigQuery:

- **Auto-refreshes** when base tables change
- Can **merge deltas** so incremental MVs stay fresh at query time
- May **smart-tune** (rewrite) base-table queries to use the MV

### Two MV subtypes

| | **Incremental MV** (default) | **Non-incremental MV** (`allow_non_incremental_definition = true`) |
|--|------------------------------|---------------------------------------------------------------------|
| SQL support | Restricted subset | Most GoogleSQL |
| Refresh | Incremental deltas | Full query each refresh |
| Smart tuning | Yes (most queries) | No |
| Always-fresh results | Yes (merge with base deltas) | No — bounded by `max_staleness` |
| Use when | Repeated aggregates / filters / inner joins | Window funcs, complex joins that incremental can’t express |

`max_staleness` (when used): **30 minutes – 3 days**.

### Optimized for (exam language)

- Dashboard acceleration (Looker / Looker Studio repeated aggregates)
- Cost control on repetitive large scans
- Near-real-time analytics on high-velocity streams (with incremental MVs)

### Key limitations (high-yield)

**SQL / lifecycle**
- GoogleSQL only
- Restricted aggregation set for incremental MVs
- Incremental: no window functions; limited joins (historically INNER; LEFT OUTER / UNION ALL have extra caveats; no RIGHT/FULL OUTER; no self-joins)
- Aggregates must be *outputs* — can’t filter/join on an aggregate expression inside the MV
- **Cannot alter** the MV query after create → drop/recreate
- No DML / COPY / EXPORT / LOAD directly on MV data
- No system variables; no per-column descriptions on MV columns

**Base tables / nesting**
- **Cannot nest** MV over another MV
- Cannot use `INFORMATION_SCHEMA` as base
- Cannot use ordinary **external tables**, **wildcard tables**, or **snapshots** (BigLake metadata-cache tables are the main external exception; logical-view bases are limited / preview)
- Delete base table without deleting MV → MV queries/refreshes fail; recreate base **and** recreate MV

**Quotas**
- ≤ **100** MVs per base table (same project)
- ≤ **500** MVs per base table (org-wide)
- Refresh job time limit: **12 hours**

**Editions / pricing (exam trap)**

| Pricing / edition | Create + refresh MV | Smart tuning |
|-------------------|---------------------|--------------|
| On-demand | Yes | Yes |
| **Standard** | **No** (query existing only) | **No** |
| Enterprise / Enterprise Plus | Yes | Yes |

Costs: **query** + **refresh compute** + **storage**. Prefer MV when query savings >> refresh+storage.

### MV vs logical vs scheduled query (picker)

| Need | Pick |
|------|------|
| Abstract / secure / flexible SQL, infrequent | Logical view |
| Same aggregate hit constantly; want smart tuning | Incremental MV |
| Complex SQL OK with bounded staleness | Non-incremental MV **or** scheduled query → table |
| Just prune scans by date/key | Partition + cluster the **base table** |

Often combine: **incremental MV for raw aggregates** → **logical view on top** for ratios / window math.

---

## 4. Authorized views & authorized materialized views

### What they are

A **sharing / least-privilege pattern**, not a separate engine:

1. Put the view in a **separate dataset** from the raw tables (best practice).
2. Authorize the **view** (or its dataset — see §5) on the **source dataset**.
3. Grant users `roles/bigquery.dataViewer` on the **view dataset**.
4. Grant users `roles/bigquery.jobUser` (or `user`) on the **project where the query runs**.
5. **Do not** grant them `dataViewer` on the raw source dataset.

Works for both logical views and MVs → “authorized materialized view” when the object is an MV.

### Classic exam setup (memorize steps)

1. Source dataset with sensitive tables  
2. New dataset for curated views (same region)  
3. Create view that projects/filters columns (exclude PII)  
4. Authorize view → source dataset  
5. Share **view dataset** with analysts  
6. Confirm analysts **cannot** browse/query raw tables  

### Limitations

- Source dataset and authorized-view dataset must be in the **same regional location**
- Deleted authorized views can linger up to **~24h** in ACL lists and still count toward the **2,500 authorized resources** limit
- Can’t create authorized view on a **secondary replica** (dataset replication)

### Authorized view vs row/column security vs separate tables

Official framing (approximate exam mapping):

| Method | Flexibility | Notes |
|--------|-------------|-------|
| **Authorized view** | High + good performance | Best for curated SQL products / column subsetting via SELECT |
| **Row-level access policies** | Flexible + secure | Filter rows by principal; pair with views when needed |
| **Column policy tags** | Column ACL / masking | Taxonomy + IAM on tags |
| **Separate sensitive table** | Most secure, least flexible | Isolates PII; no “row count leakage” of sensitive table |

Exam: “analysts need a subset of columns, no raw access” → **authorized view** (or policy tags). “Grant `dataViewer` on whole dataset” is the wrong distractor.

### IAM checklist (consumers)

| Grant | Where |
|-------|--------|
| `bigquery.dataViewer` | Dataset **containing the view** |
| `bigquery.jobUser` | Project that **runs** the query (billing/execution project) |
| Nothing | Raw source dataset |

Cross-project query: Job User on **execution** project; Data Viewer on **view** dataset — not necessarily Job User on the view’s host project.

---

## 5. Authorized datasets

### What they are

Authorize an entire **view dataset** so **all current and future views** in it can read a **shared (source) dataset** — without authorizing each view.

- **Authorized dataset** = dataset of views that receives access  
- **Shared dataset** = source data that grants that access  

### When the exam wants this

- Dozens of curated views / partner feed / data-mesh publisher  
- Minimize admin overhead of per-view authorization  
- Approaching **2,500 authorized resources** ACL ceiling → group into authorized datasets  

### Limits / caveats

- Same **2,500** authorized-resources ACL budget (views + datasets + functions)
- Prefer **same region** as source (cross-region auth exists but cross-region query isn’t supported)
- All **future** views in that dataset inherit access — trust who can create/update views there
- If you need stricter control over SQL changes (update requires source ACL permission), prefer **individual authorized views**

### Exam answer shape (partner / PII)

> Create `partner_views` in the **same region** as `source_sales` → authorize `partner_views` on `source_sales` → grant partners `dataViewer` on `partner_views` + job permission on their project → **no** `dataViewer` on `source_sales`.

---

## 6. Decision tree (exam speed)

```
Share / restrict access?
  ├─ Cross-org marketplace listing → Analytics Hub
  ├─ Many curated views, low admin → Authorized DATASET
  ├─ One/few curated SQL products → Authorized VIEW (or authorized MV)
  ├─ Row predicates by user/group → Row access policies (± view)
  └─ Column hide/mask → Policy tags (± authorized view)

Performance / cost on repeated query?
  ├─ Flexible SQL, rare → Logical view
  ├─ Same aggregates constantly → Incremental MV (+ BI Engine if dashboards)
  ├─ Complex SQL, staleness OK → Non-incremental MV or scheduled query
  └─ Scan pruning only → Partition + cluster base tables
```

---

## 7. Exam traps (from your mocks + official edge cases)

| Prompt smell | Correct instinct |
|--------------|------------------|
| “Analysts see only non-PII columns” | Authorized view (or policy tags); **revoke** raw `dataViewer` |
| “Partner needs many current+future views” | Authorized **dataset**, same region |
| “Dashboard slow / expensive” | Materialized views ± BI Engine ± partition filter |
| “Need window functions in an MV” | Non-incremental MV **or** MV aggregates + logical view on top |
| “Standard edition + create MV” | Not supported — need Enterprise+ or on-demand |
| “Export the view with TableDataList” | Not supported for views |
| “Put authorized view in another region” | Same region required |
| “Grant dataViewer on source so the view works” | Wrong — authorize the **view**, not the user on source |

---

## 8. Quick checklist

- [ ] Logical = virtual, full SQL, pay per scan every time  
- [ ] MV = stored, limited (incremental) SQL, refresh+storage cost, smart tuning  
- [ ] Authorized view = share subset; users on view dataset only  
- [ ] Authorized dataset = scale sharing; future views inherit  
- [ ] Same region for authorized patterns  
- [ ] ACL budget 2,500 authorized resources  
- [ ] Nesting: logical ≤15 queryable levels; MV cannot nest on MV  
- [ ] MV editions: Standard cannot create/refresh  
- [ ] Don’t confuse with Analytics Hub / DLP / policy tags  

---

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
