# Cloud Storage

## Tonight skim — high-yield (2026)

- Lake landing zone; Dataproc data; BQ export/import; Transfer Appliance destination.
- **Transfer Appliance** when huge + poor/no Internet.
- Storage Transfer Service for online/cloud-to-cloud.
- Lifecycle to colder classes for cost.
- Uniform bucket-level access + IAM; CMEK optional.
- Notifications → Pub/Sub for event-driven file processing.

**Exam sections:** Store/lake (3), Migrations (1.4)

## Role

Object store for lakes, exports/imports, Dataproc data, Transfer Appliance landing, BQ external tables.

## Transfers

| Constraint | Tool |
|------------|------|
| Huge volume + no/poor Internet | **Transfer Appliance** |
| Online cloud-to-cloud / URL / GCS | Storage Transfer Service |
| gsutil / gcloud for smaller online copies | OK when network allows |

## Lifecycle

Standard → Nearline → Coldline → Archive for cost vs access frequency.

## Checklist from mocks

- [ ] ~90 TB archive, no public Internet → Transfer Appliance (~100 TB appliance)

## References

- [Cloud Storage docs](https://cloud.google.com/storage/docs)
- [Storage classes](https://cloud.google.com/storage/docs/storage-classes)
- [Transfer Appliance](https://cloud.google.com/transfer-appliance/docs)
- [Storage Transfer Service](https://cloud.google.com/storage-transfer/docs)

## My notes
