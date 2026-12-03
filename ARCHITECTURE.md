# GenePulse — Architecture

This is the system-design write-up: not what each file does (the README
covers that) but *why* it's built this way, what it costs, what breaks first
under load, and what's deliberately not handled yet.

## 1. Goal and non-goals

**Goal:** detect, cheaply and auditably, which genetic variants changed
classification between ClinVar's monthly releases — specifically the
uncertain-significance-to-pathogenic/benign transitions that matter for
patient re-contact.

**Non-goals, on purpose:**
- Not a sequencing pipeline. GenePulse never touches raw reads, BAM/CRAM
  files, or variant calling — it consumes ClinVar's already-adjudicated
  tabular output. This is why AWS HealthOmics (built for exactly that raw-
  sequencing use case) was considered and deliberately not used: its
  Variant Store expects VCF-formatted calls from an actual sequencing
  pipeline, which this project doesn't have or need.
- Not real-time. ClinVar publishes monthly; there is no reason to poll more
  often, and nothing here is designed to react to a single record changing.
- Not a general-purpose warehouse. The schema, partitioning, and query
  layer are shaped around one question (what changed between releases), not
  arbitrary ad-hoc analytics.

## 2. System overview

```mermaid
flowchart LR
    A[ClinVar monthly release] -->|extract.py| B[data/raw/*.txt.gz<br/>+ manifest]
    B -->|transform.py| C[data/processed/*.parquet<br/>+ manifest]
    C -->|load.py| D[(S3, partitioned by release<br/>+ Glue table)]
    C -.->|query.py --engine duckdb| F[Local dev loop<br/>no AWS, no cost]
    D -->|query.py --engine athena| E[sql/analytics/*.sql]
    F --> E
    E --> G[dashboard/app.py]
```

The dashed line is the important part: every query is written and tested
against DuckDB reading `data/processed/` directly, with no AWS account
involved, and only promoted to Athena once it's proven correct. The same
`.sql` file runs unmodified against either path.

## 3. Design decisions, and why

**Append-only snapshots, not a changelog.** `variant_releases` stores a full
copy of every variant on every release, rather than storing only diffs.
Measured on real data: July→August changed **299 removed + 3,171
reclassified out of 4.49M variants — over 99% unchanged.** Storing that
"wasted" 99% costs about a penny a month at this scale (§6). An
incremental/CDC design would save that penny at the cost of a genuinely
harder system to build, test, and reason about. Not worth it yet — see §8
for where that trade flips.

**S3 + Athena, not a managed warehouse.** This went through three other
designs first — BigQuery, Azure SQL Database, Redshift Serverless — each
discarded for a concrete reason (wrong cloud for the target job market, then
a warehouse product heavier than this project's data volume needs). S3+Athena
won because it has no persistent compute to provision or pay for when idle,
and because it queries the Parquet files this pipeline already produces with
no reshaping beyond partitioning. The failed options weren't wasted effort —
each one is a config diff away from being revived if the trade-offs ever
flip (e.g. if query volume grew enough that Athena's per-query pricing
stopped being the cheap option — see §8).

**DuckDB as a first-class second engine, not a mock.** Most of this
project's correctness bugs were caught here, for free, before any AWS
credential existed: the reclassification diff logic (§8-variant synthetic
fixture) and the dashboard's numbers were both validated entirely offline.
DuckDB and Athena are then proven to agree, not assumed to: the real
July→August run matched exactly on both engines (29,131 / 299 / 3,171).

**Six fixed significance categories, not ClinVar's raw text.** The raw
`ClinicalSignificance` column has 100+ distinct values in a single release
(`"Pathogenic, low penetrance"`, `"Conflicting classifications of
pathogenicity; risk factor"`, ...). Diffing is only meaningful over a small,
stable set of buckets — otherwise a purely cosmetic text change (e.g. added
review-status wording) would be indistinguishable from a real reclassification.
This is precisely what the project's own numbers caught: an earlier "~6,200
reclassified" count (any raw-text change) collapsed to 3,171 once reclassification
meant "the 6-category bucket actually changed" — the more honest number.

**A FULL OUTER JOIN for the diff engine, not LAG().** `LAG()` alone cannot
surface a variant that disappeared between releases — there is no
current-release row for it to attach to. `significance_changes.sql` instead
joins the two most recent releases directly, which yields added/removed/
changed from a single pass with no special-casing.

## 4. Idempotency

All four stages (`extract`, `transform`, `load`, and implicitly `query`,
which has no side effects to repeat) share one rule:

```
if <output>.exists() and <manifest>.exists() and not force:
    return the cached result, reconstructed from the manifest
```

This is checked locally and cheaply (a file-existence check), never by
asking the network or AWS whether work was already done — which is what
keeps every stage runnable, and testable, with zero network or cloud calls.
The trade-off: the check only knows what *this machine's* `data/` directory
remembers. If the local manifest were deleted but the S3 data still existed,
a re-run would re-upload — safely, because `load.py` uses
`mode="overwrite_partitions"`, so a redundant upload replaces rather than
duplicates the partition. Idempotency is therefore guaranteed at the AWS
side independent of what the local cache believes.

## 5. Data-quality gates

Two stages assert before writing anything, rather than letting a corrupted
result reach the next stage silently:

**`transform._assert_quality`** — five checks: `variation_id` is non-null and
unique; row count falls in a sane 3–6M band (catches a truncated or doubled
download); every `significance_category` value is one of the six known
buckets (catches a classification-mapping bug); at least 90% of rows
actually got classified (catches a mapping regression that dumps everything
into "Not classified").

**`load._assert_ready_to_load`** — three checks: the file isn't empty; every
row's `release_label` matches the filename (catches loading the wrong file
under the wrong partition key); `variation_id` is still unique (catches a
dedup regression introduced between Transform and Load).

Both use plain `assert` with a descriptive message, not custom exception
classes — a deliberate match to the project's own style (small, readable,
no framework), not a scale decision.

## 6. Observability and audit trail

There's no metrics dashboard or alerting (see §9) — the audit trail is the
manifest files. Every artifact (`data/raw/*.manifest.json`,
`data/processed/*.transform_manifest.json`,
`data/processed/*.load_manifest.json`) records its source, a checksum or row
counts, a timestamp, and the code version that produced it
(`genepulse.__version__`). Given any file in this pipeline, its manifest
answers "where did this come from, and was it corrupted."

Every stage also follows one convention: human-readable progress goes to
stderr, and a single machine-readable JSON summary goes to stdout. This is
what let the Load stage's own output double as its own proof of success when
run manually (each CLI invocation prints exactly the fields now sitting in
its manifest) — and it's what the planned Automation stage (§9) would parse
instead of scraping logs.

## 7. Cost, measured

The real AWS run (two releases, ~4.47M rows / ~230MB each, loaded into S3 +
Glue, then queried via Athena) cost a few cents total: S3 storage for ~450MB
is about a penny a month; the Athena query scanning both partitions was a
fraction of a cent (Athena bills $5/TB scanned); Glue's Data Catalog is free
at this scale (one table, two partitions, nowhere near the 1M-object free
tier). This is a direct consequence of §3's engine choice — nothing in this
architecture has a baseline cost while idle.

## 8. At 1000x scale

Current scale: ~4.5M rows and ~230MB per release, two releases loaded,
monthly cadence, one person querying occasionally. At 1000x — roughly 4.5B
rows and ~230GB per release — several design decisions stop being free:

- **Transform's single-process pandas read stops fitting.** Chunked reading
  keeps memory bounded, but 4.5B rows on one machine is a runtime problem,
  not just a memory one. This is where the pipeline would move from a local
  script to a distributed job — AWS Glue's own Spark-based ETL jobs are the
  natural next step, since they read/write the same S3 Parquet layout this
  project already uses.
- **The append-only snapshot model stops being "a rounding error."** At
  ~230GB/release, a few years of monthly snapshots is tens of terabytes,
  which is real money (S3 Standard: roughly $0.023/GB-month, so ~$230/month
  per 10TB) even though it's still cheap by enterprise standards. This is
  the point where switching to storing only diffs, or tiering old releases
  to S3 Glacier, starts to pay for itself — not before.
- **`significance_changes.sql`'s full-snapshot JOIN gets expensive per
  run.** Scanning two full ~230GB partitions is ~460GB per query, or
  roughly $2.30 at Athena's per-TB rate — fine occasionally, not fine if
  triggered on every dashboard page load. At this scale the diff would need
  to be pre-computed on a schedule (written back to its own small table)
  rather than queried live.
- **The dashboard stops being a single Streamlit process.** Streamlit is a
  single-process app with no built-in multi-user query caching; many
  concurrent viewers would need a real backend with a caching/materialized
  layer in front of Athena, not repeated live queries.
- **A monthly Lambda stops being enough.** Lambda's 15-minute execution
  limit works fine for one release at today's size; it would not survive a
  Spark-scale Transform job. At that point the orchestration itself (not
  just the compute) needs to move to something built for long-running,
  multi-step jobs — Step Functions coordinating Glue jobs, not a single
  function.

None of this is needed today — it's listed here because knowing *where* a
design stops scaling is more useful than pretending it scales indefinitely.

## 9. Known limitations (not built, on purpose, for now)

- **No scheduling.** Every stage is run by hand. The planned Automation
  stage (a monthly Lambda or EventBridge-triggered job) is the next item on
  the roadmap, not yet built.
- **No alerting.** If a monthly run failed silently, nothing would notice
  but a human checking.
- **Broad IAM permissions, not least-privilege.** The AWS setup used full-
  access managed policies (`AmazonS3FullAccess`, `AWSGlueConsoleFullAccess`,
  `AmazonAthenaFullAccess`) to get a personal project running quickly. A
  shared or production deployment would scope these down to exactly the
  actions `load.py`/`query.py` actually perform.
- **No schema evolution handling.** `transform.py`'s column map is a
  hard-coded list of ClinVar's current column names. If NCBI renames or
  restructures the source file, Transform fails loudly (good) but needs a
  manual code update (not automatic).
- **Single-tenant dashboard.** No auth, no per-user views — appropriate for
  a personal project, not for the diagnostic-lab use case it's modeled on.
