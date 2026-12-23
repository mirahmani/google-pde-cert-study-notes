# Glossary

Short meanings for words that appear often. Come back here when a note uses a word you do not know.

## Moving and processing data

| Word | Simple meaning |
|---|---|
| **Pipeline** | Steps that move data and change it on the way |
| **Source / sink** | Where data comes from / where it goes |
| **Batch** | Process a pile of data together |
| **Streaming** | Process each event as it arrives |
| **ETL** | Clean first, then load |
| **ELT** | Load first, then clean inside the warehouse |
| **CDC** | Copy only what changed in a database |
| **Orchestration** | Deciding what runs, when and in which order |
| **DAG** | A list of tasks with their order |
| **Idempotent** | Doing it twice gives the same result as once |
| **Dead-letter queue (DLQ)** | A separate place for bad records |
| **Backfill** | Running a pipeline for past dates |

## Time in streaming

| Word | Simple meaning |
|---|---|
| **Event time** | When it happened |
| **Processing time** | When the system received it |
| **Window** | A piece of the stream, such as 5 minutes |
| **Watermark** | "I think everything up to this time has arrived" |
| **Allowed lateness** | Extra time for late events |
| **Trigger** | When to show a result |

## Storing data

| Word | Simple meaning |
|---|---|
| **Data warehouse** | Clean, organized data for analysis |
| **Data lake** | All files in their original form |
| **Lakehouse** | Lake files with warehouse features |
| **Schema** | The columns and their types |
| **Partition** | A table divided into parts, usually by date |
| **Cluster (BigQuery)** | Rows sorted inside each part |
| **Cluster (Dataproc, Bigtable)** | A group of machines |
| **Row key** | The ID used to find a row in Bigtable |
| **Hotspot** | One machine gets too much traffic |
| **Parquet, ORC, Avro** | File formats made for data |

## Reliability

| Word | Simple meaning |
|---|---|
| **Zone / region** | One data center area / a larger geographic area with several zones |
| **High availability** | Another copy takes over automatically |
| **Failover** | The moment the other copy takes over |
| **RPO** | How much data you may lose |
| **RTO** | How long you may be down |
| **ACID** | A change happens completely or not at all |
| **Strong consistency** | You always read the newest value |
| **Eventual consistency** | Copies may differ for a short time |

## Security

| Word | Simple meaning |
|---|---|
| **IAM** | Who can do what |
| **PII** | Personal data, such as names and emails |
| **CMEK** | Encryption key controlled by the customer |
| **Masking** | Showing a hidden version, such as `****1234` |
| **Policy tag** | A label that protects a column |
| **Data residency** | Data must stay in a certain place |

## Cost

| Word | Simple meaning |
|---|---|
| **On-demand** | Pay for data scanned |
| **Slot** | One BigQuery worker |
| **Reservation** | A group of slots kept for a team |
| **Quota** | A limit on how much can be used |
| **Ephemeral** | Temporary: start, use, delete |
