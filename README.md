# GenePulse — ClinVar Variant Reclassification Tracker

GenePulse ingests every monthly release of [ClinVar](https://www.ncbi.nlm.nih.gov/clinvar/)
(the public archive of "is this genetic variant disease-causing?" verdicts),
keeps every version, and detects exactly what changed release to release.

This file covers what the project does and how to run it. For the design
rationale — why it's built this way, what it costs, and where it stops
scaling — see [`ARCHITECTURE.md`](ARCHITECTURE.md).

## Why this exists

ClinVar verdicts change as evidence accumulates — a variant labeled
"uncertain significance" can later be reclassified "pathogenic" or "benign."
Patients tested years earlier are rarely re-contacted when this happens,
because few clinics systematically watch ClinVar's monthly updates. GenePulse
is a small, automatable version of the monitoring that diagnostic labs
already do internally: download each release, clean it, and flag exactly
which variants moved between categories.

## Status

| Stage | Status | What it does |
|---|---|---|
| Extract | ✅ Built, tested | Streams one ClinVar release into `data/raw/`, with a SHA-256 manifest |
| Transform | ✅ Built, tested | Cleans ~9M raw rows into ~4.5M deduped, typed, classified variants |
| Load | ✅ Built, tested | Idempotently publishes a cleaned release into an S3 + Athena data lake |
| Query / change-detection | ✅ Built, tested | SQL that flags variants added, removed, or reclassified between releases |
| Validation against real data | ✅ Done | `significance_changes.sql` run against the real July→August 2026 releases, matched the known numbers exactly |
| Real AWS run | ✅ Done | Both real releases loaded into S3 + Glue; Athena reproduced the DuckDB numbers exactly |
| Dashboard | ✅ Built, tested | Streamlit app over the query layer |
| Automation | 🔲 Not started | Scheduled monthly run (Lambda-equivalent) |
| System design write-up | ✅ Done | See [`ARCHITECTURE.md`](ARCHITECTURE.md) |

"Built, tested" means: real code, a real test suite, passing locally. Every
AWS-calling function is also mocked in the test suite itself — the tests
never touch a real cloud account — but `load.py` and the Athena engine have
now additionally been run for real, against a real S3 bucket and Glue/Athena
database, not just tested offline.

## Architecture

```
ClinVar (NCBI)
     │  genepulse.extract
     ▼
data/raw/variant_summary_<label>.txt.gz        (untouched source + manifest)
     │  genepulse.transform
     ▼
data/processed/variant_summary_<label>.parquet (cleaned, deduped, classified)
     │  genepulse.load
     ▼
s3://<bucket>/variant_releases/release_label=<label>/   (partitioned data lake)
     │  genepulse.query  +  sql/analytics/*.sql
     ▼
"what changed between releases" (added / removed / reclassified)
```

`genepulse.query` can point the exact same SQL at two different places:

- **DuckDB** — queries the Parquet files in `data/processed/` directly, no
  AWS account, no network. This is how the SQL gets written and tested.
- **Amazon Athena** — queries the real S3 + Glue data lake that `load.py`
  publishes to. Same SQL, same answer, for real.

## Repository layout

```
genepulse/
├── config.py       all paths, URLs, and cloud settings in one place
├── extract.py      Stage 1 — download a raw ClinVar release
├── transform.py    Stage 2 — clean it into a typed, deduped Parquet table
├── classify.py     maps ClinVar's free-text labels to 6 fixed categories
├── load.py         Stage 3 — publish a cleaned release to the S3 data lake
└── query.py        Stage 4 — run analytics SQL against DuckDB or Athena

sql/analytics/
├── latest_significance.sql    each variant's most recent classification
└── significance_changes.sql   the diff engine: added / removed / reclassified

dashboard/
├── app.py          the Streamlit UI — thin, no logic of its own
└── data.py         everything the UI shows, as plain tested functions

tests/              65+ tests, all offline — no network or AWS calls
data/               gitignored — everything here is reproducible by rerunning the stages
legacy/             pre-pivot code (an earlier synthetic-data version of this project), kept for reference
```

## The six significance categories

ClinVar's `ClinicalSignificance` column is semi-free text (100+ distinct
values in a single release). Every raw label is mapped to exactly one of:

`Pathogenic | Benign | Uncertain significance | Conflicting | Other | Not classified`

## Setup

```bash
pip install -r requirements.txt
```

Extract and Transform work with no further setup. Load and the Athena side
of Query need an AWS account:

```bash
aws configure                                  # or: aws sso login
export GENEPULSE_S3_BUCKET=your-bucket-name
export GENEPULSE_ATHENA_DATABASE=genepulse     # optional, defaults to "genepulse"
```

Nothing above creates any AWS resource — the S3 bucket and Athena/Glue
database have to exist already (created separately, deliberately, not by
this repo).

## Usage

```bash
# 1. Download a release (current, or an archived month)
python -m genepulse.extract
python -m genepulse.extract --release 2026-07

# 2. Clean it
python -m genepulse.transform

# 3. Publish it to the data lake (needs AWS credentials)
python -m genepulse.load

# 4. Run the change-detection SQL — locally, for free
python -m genepulse.query sql/analytics/significance_changes.sql --engine duckdb

# ...or for real, against Athena
python -m genepulse.query sql/analytics/significance_changes.sql --engine athena
```

Every stage is idempotent: re-running it is a no-op unless the input changed
or you pass `--force`.

## Dashboard

```bash
streamlit run dashboard/app.py
```

Shows the current classification breakdown and, once at least two releases
are loaded, the added/removed/reclassified counts and a ranked breakdown of
every reclassification type between the two most recent releases. Defaults
to the DuckDB engine (`GENEPULSE_QUERY_ENGINE`), switchable to Athena from
the sidebar.

## Testing

```bash
pytest tests/ -q
ruff check genepulse/ dashboard/ tests/ sql/
```

The entire suite runs offline — no network access, no AWS account, no cost.
`tests/test_sql_analytics.py` validates the change-detection SQL against a
small, hand-verified synthetic dataset where every expected answer is known
in advance; `tests/test_dashboard_data.py` checks the dashboard's numbers
against the same fixture.

## Key numbers

From a real processed August 2026 ClinVar release (measured by Transform,
not estimated):

| Metric | Value |
|---|---|
| Raw rows in the monthly file | 9,049,133 |
| GRCh38 rows | 4,490,877 |
| Unique variants after cleaning | 4,488,519 |
| Distinct genes | 28,562 |
| Uncertain significance (VUS) | 2,336,656 (~52%) |
| Pathogenic / Likely pathogenic | 355,456 |

July→August 2026 release-to-release changes, from `significance_changes.sql`
run against the real processed releases (not estimated, not a manual script —
the actual query engine):

| Change type | Count |
|---|---|
| Added | 29,131 |
| Removed | 299 |
| Reclassified (meaningful category move) | 3,171 |
| ...of which Uncertain significance → Pathogenic | 144 |
| ...of which Uncertain significance → Benign | 261 |
| ...of which Uncertain significance → Conflicting | 1,574 |

This confirms the diff engine: it independently reproduced the `removed` and
both VUS-transition counts from an earlier one-off manual check exactly, and
landed within rounding on `added`. An earlier draft of this project quoted
"~6,200 reclassified" — that number counted *any* change in ClinVar's raw
free-text label (including cosmetic ones, like added review-status wording);
3,171 is the count of variants whose actual 6-category classification
changed, which is the meaningful figure for tracking real reclassifications.

**These same three numbers (29,131 added / 299 removed / 3,171 reclassified)
were then reproduced exactly against real AWS** — both releases loaded into a
real S3 bucket and Glue table via `load.py`, then `significance_changes.sql`
run with `--engine athena` against that real data lake returned an identical
result to the DuckDB run above. DuckDB and Athena agree on real data, not
just the synthetic test fixture.
