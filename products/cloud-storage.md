# Cloud Storage

**Exam sections:** Store and lake (3), Migrations (1.4), Maintain (5)

## In plain English

Cloud Storage is a **hard drive in the cloud** with no size limit you need to plan for. Files are called **objects** and folders at the top level are called **buckets**.

It is used for data lakes, backups, Dataproc data, and moving files in and out of BigQuery.

Most questions are about four things: **which class** (cost), **automatic rules** (lifecycle), **who has access**, and **protection from deletion**.

## 1. Storage classes: how often do you open the file?

Think about where you keep things at home. Daily clothes are in the closet. Winter clothes are in the attic. The attic is cheaper space, but going up there costs effort.

**Colder class = cheaper to keep, more expensive to read.**

| Class | How often you read it | Minimum time | Reading fee per GiB | Storing, from (per GiB per month) |
|---|---|---|---|---|
| **Standard** | Often | None | $0 | $0.02 |
| **Nearline** | About once a month | 30 days | $0.01 | $0.01 |
| **Coldline** | About once every 3 months | 90 days | $0.02 | $0.004 |
| **Archive** | Less than once a year | 365 days | $0.05 | $0.0012 |

Prices depend on location. For the exam, remember the **order**, not the numbers.

- **Minimum time:** if you delete an Archive file after 10 days, you still pay for 365.
- **All classes open in milliseconds**, even Archive. There is no waiting for hours.
- All classes are equally safe (99.999999999% durability). Colder classes have slightly lower availability.
- Changing a bucket's default class does not change files that are already there.
- You pay the reading fee only for the bytes you read.
- **Rapid** is a special class for very fast AI and analytics work. Just know the name.

### Examples

| Situation | Class |
|---|---|
| Files used by pipelines every day | Standard |
| Backup opened once a month | Nearline |
| Report opened every quarter | Coldline |
| Records kept for 7 years, one audit per year | **Archive, from day one** |
| We do not know how often it is used | **Autoclass** |

**Trap:** a **yearly** audit means Archive. Coldline is for every quarter.

## 2. Lifecycle: automatic rules

You write a rule once: "after 30 days move to Nearline, after 365 days delete". Google does the rest. A longer explanation is in **My notes** below.

- **SetStorageClass** = move to a colder class. You can skip steps, such as Standard → Archive. There is no reading fee or early deletion fee for this move.
- **Delete** = remove the file. If the file is younger than its minimum time, you still pay for the rest.
- **AbortIncompleteMultipartUpload** = clean up uploads that never finished.
- A rule works only when **all** its conditions are true.
- Rules do not run at an exact second. A change can take up to 24 hours.
- `matchesPrefix` and `matchesSuffix` compare exact text. `*` is not a wildcard.
- With millions of tiny files, moving them can cost more than you save. Use `sizeAboveBytes` to skip small files.

**If two rules match at the same time:**

1. **Delete** wins over moving.
2. Between two moves, the class with the **cheapest storage** wins. Nearline and Coldline both at 30 days → **Coldline**. The order of the rules does not matter.

## 3. Autoclass: let Google choose

Autoclass watches each file. Not used → it moves to a colder class. Used again → back to Standard.

- New files always start in **Standard**, even if you ask for another class.
- Files smaller than 128 KiB stay in Standard.
- After 30 days without use → Nearline. By default it **stops there**.
- If you set the last class (**terminal storage class**) to **Archive**: 90 days → Coldline, 365 days → Archive.
- There is a management fee, but no reading or early deletion fees in normal use. Switching it on has its own charge.
- When you switch it on for an existing bucket, files first move to Standard.

**Pick Autoclass** when use is mixed or unknown. **Do not pick it** when you already know the pattern, such as "write once, read once a year".

**Trap:** Autoclass cannot be used together with lifecycle rules that use `SetStorageClass` or `matchesStorageClass`. To save more on an Autoclass bucket, change the terminal class to **Archive**.

## 4. Protecting files from deletion

Three features sound similar. They are not the same.

| Feature | What it says | Like |
|---|---|---|
| **Retention policy** | "Nobody may delete this for 7 years" | A time-locked safe |
| **Object Versioning** | "Keep the old copy when a file is changed or deleted" | Version history in a document |
| **Soft delete** | "Deleted files can be restored for a while" (7 days by default) | The recycle bin |

- **Law says files must not be deleted** → **retention policy**. Versioning is not enough, because someone with permission can still delete.
- **Bucket Lock** makes the retention policy permanent. After that you can make it longer, but never shorter, and you can never remove it.
- Deleting too early gives the error `403 retentionPolicyNotMet`.
- A retention policy also protects files that were already in the bucket.
- **"Keep 7 years, then delete automatically"** → retention policy + lifecycle **Delete**. The delete waits until the retention time is over.
- Google recommends **soft delete** over versioning for protection from accidental deletion. Use versioning when you need to read old versions.

## 5. Who has access?

Cloud Storage has two systems:

- **IAM:** rules for the whole bucket. Simple and recommended.
- **ACLs:** old rules for single files. Easy to lose track of.

A person gets in if **either** system allows it.

**Uniform bucket-level access (UBLA)** switches ACLs off, so only IAM counts.

**Before you switch it on for an old bucket:** check whether somebody still depends on ACLs. Otherwise they lose access **immediately**.

- Look at this metric in Cloud Monitoring: `storage.googleapis.com/authz/acl_operations_count`
- The value to check is `OBJECT_ACCESS_REQUIRED_OBJECT_ACL`. If it is **0**, nobody needed ACLs in that period. If it is higher, give those users IAM access first.
- It looks back up to 24 months.
- **Audit logs** and a list of ACLs do not answer this question. They do not show who really depends on ACLs.
- You can switch UBLA off again only if it has been on for **less than 90 days**.
- If some files need stricter access, put them in a separate bucket.

## 6. Moving files in

| Situation | Tool |
|---|---|
| Very large, slow or no internet | **Transfer Appliance** |
| Online, from another cloud, URL or bucket | **Storage Transfer Service** |
| A small number of files | `gcloud storage` command |

## 7. Start something when a file arrives

Cloud Storage can send a message to **Pub/Sub**, or an event through **Eventarc**, when something happens to a file.

| Event | When |
|---|---|
| `finalized` | A new file, or a new version, is ready |
| `archived` | The current version became an old version (versioning is on) |
| `deleted` | The file was soft-deleted |
| `metadataUpdated` | Only the file's information changed |

"Tell me when a file is replaced or deleted and its old version is kept" → **`archived`**. The name has nothing to do with the Archive class.

## 8. Worked example

> Records must be kept for exactly 7 years, nobody may delete them earlier, they must then be deleted automatically, and they are opened once a year.

1. Nobody may delete → **retention policy** of 7 years. Lock it if the rule itself must not change.
2. Delete automatically → lifecycle **Delete** after 7 years.
3. Opened once a year → **Archive** from the first day.
4. We know the pattern → **no Autoclass**.

**Versioning + Coldline is the wrong answer:** versioning does not stop deletion, and Coldline is for quarterly use.

## Quick recap

Month = Nearline. Quarter = Coldline. Year = Archive. Unknown = Autoclass. Must not delete = retention policy. Delete later = lifecycle. Check ACL use before UBLA.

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
