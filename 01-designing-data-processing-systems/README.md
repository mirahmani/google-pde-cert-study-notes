# Section 1: Designing data processing systems (~22%)

## In plain English

This section is about making the plan before building. Questions describe a company with needs and limits, and you choose the design that fits **all** of them.

**How to read a question:** underline the limits first, such as "no public internet", "must stay in Europe", "lowest cost" or "few code changes". They usually remove two answers immediately.

## What is inside

| File | The simple question it answers |
|------|--------|
| [1.1 Security and compliance](1.1-security-and-compliance.md) | Who may see the data, and where may it live? |
| [1.2 Reliability and fidelity](1.2-reliability-and-fidelity.md) | Does it keep working, and is the data correct? |
| [1.3 Flexibility and portability](1.3-flexibility-and-portability.md) | Can we change it later? |
| [1.4 Data migrations](1.4-data-migrations.md) | How do we move the data? |

## Quick recap

- Separate environments → separate projects
- Customer controls the keys → CMEK
- Hide personal data → authorized views, policy tags, masking
- Move data → Transfer Appliance (offline), DMS (database), Datastream (live changes)

## Related product notes

- [Cloud Storage and transfers](../products/cloud-storage.md)
- [BigQuery](../products/bigquery.md)
