# Section 1 — Designing data processing systems (~22%)

## Tonight skim — high-yield (2026)

Design questions are usually **“pick the architecture that satisfies security + reliability + constraints.”**
Memorize: separate projects for env isolation; CMEK for compliance; authorized views / policy tags for PII; Datastream/DMS/Transfer Appliance for migrations; Dataform/Dataflow/Data Fusion for cleaning.

## Subsections

| File | Topic |
|------|--------|
| [1.1-security-and-compliance.md](1.1-security-and-compliance.md) | IAM, encryption, PII, sovereignty, governance |
| [1.2-reliability-and-fidelity.md](1.2-reliability-and-fidelity.md) | Cleaning, validation, DR, ACID vs availability |
| [1.3-flexibility-and-portability.md](1.3-flexibility-and-portability.md) | Requirements mapping, multi-cloud, cataloging |
| [1.4-data-migrations.md](1.4-data-migrations.md) | Migration planning, Transfer Appliance, DMS, Datastream |

## Related product deep dives

- [Cloud Storage / transfers](../products/cloud-storage.md)
- [BigQuery](../products/bigquery.md) (governance, projects/datasets)
