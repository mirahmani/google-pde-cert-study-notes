# Cloud Storage

## Tonight skim — high-yield (2026)

- Lake landing zone; Dataproc data; BQ export/import; Transfer Appliance destination.
- **Transfer Appliance** when huge + poor/no Internet.
- Storage Transfer Service for online/cloud-to-cloud.
- Lifecycle to colder classes for cost. Access cue: Standard = frequent; Nearline ≈ monthly; Coldline ≈ quarterly; Archive ≈ yearly or rarer.
- Uniform bucket-level access + IAM; CMEK optional.
- Notifications → Pub/Sub for event-driven file processing.
- **Retention policy** blocks delete/replace until age is met. Object Versioning keeps old generations; it does not freeze deletion.
- Write-once + yearly audit → write **Archive** directly. Autoclass is for mixed or unknown access.
- Autoclass default terminal class is **Nearline**. Set terminal class to **Archive** when deeper savings and higher retrieval cost are acceptable.
- Autoclass + lifecycle `SetStorageClass` (or `matchesStorageClass`) is invalid.
- Two `SetStorageClass` rules with the same condition: Cloud Storage applies the class with the **lowest at-rest storage price**.
- Before enabling uniform bucket-level access on a legacy bucket, check **`storage.googleapis.com/authz/acl_operations_count`**.

**Exam sections:** Store/lake (3), Migrations (1.4), Maintain (5)

## Role

Object store for lakes, exports/imports, Dataproc data, Transfer Appliance landing, BQ external tables.

## Transfers

| Constraint | Tool |
|------------|------|
| Huge volume + no/poor Internet | **Transfer Appliance** |
| Online cloud-to-cloud / URL / GCS | Storage Transfer Service |
| gsutil / gcloud for smaller online copies | OK when network allows |

## Storage classes

Storage class is object metadata. It sets **at-rest price**, **retrieval fees**, **operation rates**, **availability**, and a **minimum storage duration**. Objects inherit the bucket default class unless you set a class at upload. Changing the bucket default class later leaves existing objects unchanged. Billing follows each object’s current class.

All four main classes are online. Reads come back in milliseconds. Colder classes trade a lower monthly storage bill for retrieval fees, a minimum duration, and slightly lower availability. Google’s storage-class docs (updated 2026-12-14) put typical monthly availability at:

| Location | Standard | Nearline / Coldline / Archive |
|----------|----------|-------------------------------|
| Multi-region / dual-region | >99.99% | 99.95% |
| Region | 99.99% | 99.9% |

Durability is the same across classes: 99.999999999% annual durability. Location type (region vs dual-region vs multi-region) is a separate choice from storage class.

### How the cost tradeoff works

Colder class → cheaper to keep, more expensive to read.

Google Cloud Storage product page “starting at” at-rest rates (USD / GiB-month; exact price depends on location):

| Class | Starting at-rest rate |
|-------|------------------------|
| Standard | $0.02 |
| Nearline | $0.01 |
| Coldline | $0.004 |
| Archive | $0.0012 |

Retrieval fees on the official pricing page (USD / GiB read, copied, moved, or rewritten):

| Class | Retrieval fee |
|-------|----------------|
| Standard | $0 |
| Nearline | $0.01 |
| Coldline | $0.02 |
| Archive | $0.05 |

Retrieval is charged on the bytes actually read. Reading 8 MB of a 100 MB Nearline object bills retrieval on 8 MB. Autoclass-enabled buckets skip retrieval fees except as part of Autoclass enablement.

**Minimum storage duration** is the other cost rule. You can delete or rewrite a Nearline / Coldline / Archive object early, and you still pay at-rest charges as if it had lived for the full minimum. Lifecycle `Delete` before that minimum also incurs early-deletion charges.

`SetStorageClass` via lifecycle is cheaper than rewriting the object: the class change itself has no retrieval fee and no early-deletion fee. Time already spent in the old class counts toward the new class’s minimum duration. Google’s lifecycle example: a Nearline object is moved to Coldline after 20 days by lifecycle, then deleted 60 days later. Total age is 80 days against Coldline’s 90-day minimum, so early deletion is 10 days. A rewrite to Coldline would have charged Nearline retrieval plus early deletion on those first 20 days.

### Standard

- **Use when:** frequent reads/writes, or data kept only a short time.
- **Examples:** active lake landing files, Dataflow temp/output that jobs reread, website or app assets, objects that analytics queries every day.
- **Min duration:** none. **Retrieval fee:** none.
- Highest at-rest price of the four main classes. Highest availability.
- Default class if you create a bucket and skip the class setting.

### Nearline

- **Use when:** you plan to read or modify the data about **once a month or less**.
- **Examples:** monthly analysis dumps, backups you restore rarely, long-tail media, files you keep adding and scan once a month.
- **Min duration:** 30 days. **Retrieval fee:** yes.
- Cheaper at rest than Standard. Slightly lower availability.
- Google’s docs: if access is rarer than once a quarter, Coldline or Archive is more cost-effective.

### Coldline

- **Use when:** you plan to read or modify the data **at most once a quarter**.
- **Examples:** quarterly reports, disaster-recovery copies you hope not to touch, data kept mainly for infrequent audit.
- **Min duration:** 90 days. **Retrieval fee:** higher than Nearline.
- Cheaper at rest than Nearline. Same typical availability as Nearline/Archive.
- Google’s docs: if the data exists entirely for backup or archive, Archive is more cost-effective.
- Practice trap: Coldline is the quarterly class. A **yearly** audit is an Archive pattern.

### Archive

- **Use when:** you plan to access the data **less than once a year**, including legal/regulatory archives and DR copies where you still need fast restore if you do read it.
- **Examples:** 7-year transaction records opened for an annual audit, cold compliance archives.
- **Min duration:** 365 days. **Retrieval fee:** highest of the four.
- Lowest at-rest price. Archive is still online; restore does not wait hours or days the way some other clouds’ coldest tiers do.
- A 7-year retain-then-delete rule is longer than the 365-day minimum, so a lifecycle Delete at year 7 does not trigger Archive early-deletion charges.

### Rapid (know it exists)

Rapid is a zonal, high-throughput class for I/O-heavy AI/ML and analytics next to compute. It is only for Rapid Buckets. PDE lake/cost questions still center on Standard / Nearline / Coldline / Archive.

### Exam picker

| Cue in the question | Class |
|---------------------|--------|
| Daily pipelines, frequent analytics, hot serving | **Standard** |
| About once a month | **Nearline** |
| About once a quarter | **Coldline** |
| Once a year or less; legal archive; lowest at-rest cost | **Archive** |
| Mixed or unknown access across many objects | **Autoclass** (see Autoclass section) |
| Known write-once + yearly read | Write **Archive** on day one |

Starting in Standard and transitioning later is correct when early life is hot (ingest, transform, first analytics) and later life is cold. It is wasteful when the object is cold from the first write.

Lifecycle path when access cools over time: **Standard → Nearline → Coldline → Archive**. You can skip steps (Standard → Archive is a valid `SetStorageClass` transition).

If a Delete rule removes Nearline / Coldline / Archive objects before the minimum duration, **early deletion charges** apply. A 7-year Archive lifecycle delete is well past the 365-day minimum.

## Retention policy and Bucket Lock

A **bucket retention policy** sets a minimum age. Until an object reaches that age, delete and replace fail with `403 retentionPolicyNotMet`.

- Applies to objects already in the bucket and to new objects.
- Unlocked policy: you can increase, decrease, or remove it.
- **Bucket Lock** permanently locks the policy. After lock you cannot remove it or shorten the period. You can still increase it. Locking is irreversible.
- Lifecycle `Delete` waits until the object has met the retention period (and any object hold). After that, Cloud Storage deletes the object if the Delete rule still matches.
- Object Versioning: a live version can still become noncurrent during retention. Retention still protects versions that have not reached the period.
- Retention periods are stored in seconds. Console/CLI “year” conversions use 365.25 days. Practice items often use `2555` days as 7 × 365.

**Exam picker:** “must be retained for exactly N years and cannot be deleted before then, then must be deleted automatically” → **retention policy of N years** + **lifecycle Delete after N years**. If the item also says the policy itself must be immutable, lock the policy.

## Object Versioning

Versioning keeps a noncurrent generation when a live object is overwritten or deleted (unless you delete by generation number). Noncurrent versions stay readable until you delete them by generation or with a lifecycle rule.

Versioning is the recovery and history feature. A caller with delete permission can still remove the live object; the old generation becomes noncurrent, and a generation-specific delete can still remove it. Compliance wording that says records **cannot be deleted** before year N is a **retention policy** requirement.

Google currently recommends **soft delete** (default 7 days) over Object Versioning when the goal is protection from accidental or malicious permanent deletion. Versioning is the better fit when you need to read prior generations or keep a fixed number of versions with lifecycle rules.

## Lifecycle

A bucket lifecycle config is a set of rules. Each rule has one action (`Delete`, `SetStorageClass`, or `AbortIncompleteMultipartUpload`) and one or more conditions (`age`, `matchesStorageClass`, `matchesPrefix`, `isLive`, `numNewerVersions`, and others). An object must match **all** conditions in a rule.

Useful conditions for the exam:
- `age`: days since object creation.
- `matchesStorageClass`: only objects currently in that class.
- `matchesPrefix` / `matchesSuffix`: exact prefix or suffix. `*` and `?` are literal characters.
- Versioning cleanup: `isLive: false`, `daysSinceNoncurrentTime`, `numNewerVersions`.

`SetStorageClass` can move objects colder (Standard → Nearline → Coldline → Archive). Each transition is a Class A operation. For millions of tiny objects, that operation cost can exceed the storage savings; `sizeAboveBytes` excludes small objects.

Configuration changes can take up to 24 hours. Large buckets can take longer for actions to finish. Do not design an app that needs a lifecycle delete to happen at an exact second.

### When two rules match at the same time

Cloud Storage performs **one** action.

1. `Delete` wins over `SetStorageClass`.
2. If two `SetStorageClass` rules match, the class with the **lowest at-rest storage price** wins.

Example from the practice item: one rule sets Nearline at 30 days, another sets Coldline at 30 days, same conditions → objects go to **Coldline**. Rule order in the config does not decide the winner. Conflicting rules are valid; the save does not fail.

## Autoclass

Autoclass moves objects colder when they are unused and back to Standard when object **data** is read. Metadata reads do not promote an object.

Behavior to memorize:
- New objects start in **Standard**, even if the upload asks for another class.
- Objects smaller than **128 KiB** stay in Standard.
- Unused ≥ 30 days → Nearline.
- Default **terminal storage class = Nearline**. Objects stay there until accessed.
- Optional terminal class = **Archive**. Then unused 90 days → Coldline, unused 365 days → Archive.
- Autoclass has a management fee and an enablement charge. Retrieval and early-deletion fees are waived except as part of enablement.
- Enable on an existing bucket: objects (except soft-deleted ones) move to Standard; allow up to a day for the change.

**When Autoclass is the right exam answer:** access frequency varies across objects, or the pattern is unknown.

**When a fixed class + lifecycle is the right exam answer:** you already know the pattern. Example: write-once regulatory files, yearly audit. Autoclass would keep new writes in Standard, add a management fee, and is documented as a poor fit when most data already matches one class.

### Autoclass restriction (practice miss)

A bucket cannot have Autoclass enabled together with either:
- a lifecycle rule that uses `SetStorageClass`, or
- a lifecycle rule that uses `matchesStorageClass`.

A request that would create that combination fails. To get Archive-level savings on an Autoclass bucket, change the Autoclass **terminal storage class** from Nearline to Archive.

## Uniform bucket-level access and ACLs

Cloud Storage has two permission systems: **IAM** (Google Cloud-wide, bucket/project scope) and **ACLs** (Cloud Storage only, can be per object). Access succeeds if either system allows it.

**Uniform bucket-level access (UBLA)** turns ACLs off. After that, only IAM grants access to the bucket and its objects. UBLA is required for managed folders, hierarchical namespace, bucket IAM Conditions, and Workforce/Workload Identity Federation access.

Migration trap:
- Enabling UBLA on an existing bucket **immediately** revokes access that exists only through object ACLs.
- You can disable UBLA only if it has been on for **fewer than 90 consecutive days** (and a few other conditions). Enabling it “to test,” then turning it off before day 90, still breaks ACL-only workflows on day one.
- Check **usage** before you enable UBLA. Exporting ACLs shows configuration. It does not show which principals actually depend on ACLs.

Monitoring metric:

`storage.googleapis.com/authz/acl_operations_count`

This counts ACL operations that UBLA would disable, by operation type and bucket, for the past **24 months**. The operation to watch is `OBJECT_ACCESS_REQUIRED_OBJECT_ACL`:
- `0` → no object access in that window needed object ACLs.
- `> 0` → some access needed object ACLs. Grant equivalent IAM first.

Cloud Audit Logs record data-access events. They do not tell you whether the allow decision came from an ACL or from IAM, so they are the wrong primary check for this migration.

If some objects must stay more tightly scoped than others, split them into separate buckets before you rely on bucket-level IAM. IAM on a bucket applies to every object in that bucket.

## Event-driven GCS (short)

Existing skim line: notifications → Pub/Sub. Eventarc direct Cloud Storage events:

| Event | When it fires |
|-------|----------------|
| `google.cloud.storage.object.v1.finalized` | New object created, or overwrite creates a new generation |
| `google.cloud.storage.object.v1.archived` | Live version becomes noncurrent (overwrite or delete) on a versioned bucket |
| `google.cloud.storage.object.v1.deleted` | Object is soft-deleted |
| `google.cloud.storage.object.v1.metadataUpdated` | Metadata on an existing object changes |

Track “this file was overwritten or deleted and the previous live version became noncurrent” → **`archived`**.

## Exam traps (from this practice sitting)

- 7-year immutable retain, then auto-delete, yearly audit → retention policy + Archive + lifecycle Delete. Versioning + Coldline does not meet mandatory retention, and Coldline is aimed at quarterly access.
- Autoclass bucket, deeper savings OK, higher latency OK → set terminal storage class to Archive. A lifecycle `SetStorageClass` rule cannot be added while Autoclass is on.
- Two `SetStorageClass` rules, same age → lowest at-rest class (Coldline over Nearline).
- Identify live ACL dependence before UBLA → Monitoring `acl_operations_count`. Audit Logs, ACL dumps, and “enable UBLA for 89 days” do not answer that check.

Worked pattern for Q8-style items:

1. Retention requirement → retention policy (lock it if the policy must be immutable).
2. Auto-delete after the same period → lifecycle `Delete` with `age` equal to that period. Retention still blocks Delete until the period is met.
3. Access about once a year, cost-sensitive → Archive at write time.
4. Known, stable access pattern → skip Autoclass.

## Checklist from mocks

- [ ] ~90 TB archive, no public Internet → Transfer Appliance (~100 TB appliance)
- [ ] Mandatory retain-then-delete → retention policy + lifecycle Delete
- [ ] Annual audit / regulatory archive → Archive
- [ ] Autoclass terminal class Nearline vs Archive
- [ ] Autoclass cannot coexist with `SetStorageClass`
- [ ] Conflicting `SetStorageClass` → lowest at-rest price
- [ ] UBLA migration → `acl_operations_count` first

## References

- [Cloud Storage docs](https://cloud.google.com/storage/docs)
- [Storage classes](https://cloud.google.com/storage/docs/storage-classes)
- [Cloud Storage pricing](https://cloud.google.com/storage/pricing)
- [Object Lifecycle Management](https://cloud.google.com/storage/docs/lifecycle)
- [Bucket Lock / retention policies](https://cloud.google.com/storage/docs/bucket-lock)
- [Autoclass](https://cloud.google.com/storage/docs/autoclass)
- [Uniform bucket-level access](https://cloud.google.com/storage/docs/uniform-bucket-level-access)
- [Using uniform bucket-level access](https://cloud.google.com/storage/docs/using-uniform-bucket-level-access)
- [Object Versioning](https://cloud.google.com/storage/docs/object-versioning)
- [Eventarc Cloud Storage events](https://cloud.google.com/eventarc/standard/docs/run/route-trigger-cloud-storage)
- [Transfer Appliance](https://cloud.google.com/transfer-appliance/docs)
- [Storage Transfer Service](https://cloud.google.com/storage-transfer/docs)

## My notes

### Object lifecycle, in plain language

Object lifecycle is a set of **automatic house rules** you attach to a Cloud Storage bucket. You write the rules once. After that, Google checks the objects on a schedule and does the action for you. You do not delete or move each file by hand.

Every rule has two parts:

1. **When** — a condition, such as “this object is 30 days old.”
2. **What** — an action, such as “move it to colder storage” or “delete it.”

If the object matches every condition in the rule, Cloud Storage performs that one action.

A simple rule in everyday language:

> After 30 days, move this object to Nearline. After 365 days, delete it.

That is lifecycle. Age is counted from when the upload finished.

**Why people use it**

New files often need to be cheap and fast to read, so they start in Standard. After a few weeks nobody opens them, but you still have to keep them. Lifecycle **downgrades** those files to Nearline, Coldline, or Archive so the monthly bill drops. Later, when the keep period ends, lifecycle **deletes** them so you stop paying.

You can also use it with versioning: “keep only the 3 newest copies of each file.”

**A concrete story**

A shop uploads daily sales files.

- Day 0: file lands in Standard. Analysts query it this week.
- Day 30: almost nobody opens it. A rule says “if age is 30 days, change class to Nearline.”
- Day 90: another rule says “if age is 90 days, change class to Coldline.”
- Day 2555: a rule says “if age is 2555 days, delete.”

The files sit there. The bucket applies the rules. Staff do not run a cleanup job.

**Two actions you will see on the exam**

**SetStorageClass** means “change the storage class.” Example: Standard → Archive. The file stays. Only the class changes.

**Delete** means “remove the object.” If versioning is on, deleting the live copy first turns it into an old version. A later rule can delete that old version.

There is a third action, aborting unfinished multipart uploads. The exam cares more about the first two.

**Conditions besides age**

Age is the common one. Other useful conditions:

- **matchesPrefix**: only files whose name starts with `logs/`
- **matchesStorageClass**: only files that are currently Standard
- **isLive: false**: only old versions, used when versioning is on

A rule fires only when **all** of its conditions are true. “Age 30 **and** prefix `logs/`” means a 30-day file named `sales.csv` is left alone.

**If two rules both match**

Cloud Storage does **one** thing.

- Delete beats a class change. If one rule says delete and another says move to Nearline, the object is deleted.
- If two rules both want to change class, the **cheapest storage class wins**. Nearline at 30 days and Coldline at 30 days, same condition → the object goes to **Coldline**. Order in the config does not matter. The save does not fail.

**What lifecycle does not do**

Lifecycle does **not** replace a retention policy.

- Retention says: “you are not allowed to delete this for 7 years.”
- Lifecycle Delete says: “please delete this after 7 years.”

If both exist, Delete waits until the retention period is over, then deletes.

Lifecycle also does **not** run the instant the condition becomes true. A config change can take up to 24 hours. Large buckets can take longer. Treat it as “soon, automatically,” not “at 00:00:00 on day 30.”

**How this showed up in the practice items**

- Yearly-audit archive: lifecycle Delete after 7 years, plus a retention policy so nobody can delete early.
- Autoclass bucket: you cannot also add a lifecycle rule that changes storage class. Autoclass already owns class changes.
- Two class-change rules at day 30: Coldline wins because it has the lower at-rest price.

The short version: **lifecycle is the bucket’s automatic “later, make this cheaper or throw it away” schedule.**
