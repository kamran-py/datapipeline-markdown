# Large-Scale Research Data Pipeline Playbook

*A reusable guide for building disciplined, AI-agent-assisted data pipelines for economic, statistical, econometric, and financial research.*

**Changes from v1:** consolidated repeated rules into one Standing Rules block, converted descriptive lists from code fences to real Markdown, added a worked example, generalized from Codex-specific to any AI coding agent, and merged overlapping sections. Substance is unchanged — this version is roughly a third the length.

## Purpose

This file is a compact starting guide for research projects that access, process, validate, and analyze large datasets for economic, statistical, econometric, or financial analysis.

It's meant to be pasted — in whole or in relevant part — into an AI coding agent (Codex CLI, Claude Code, Cursor, etc.) before and during a large-data research project. The goal: reduce prompting time, avoid rework, and keep the project disciplined from the first access decision through final submission.

The intended project type isn't a small notebook or a quick exploratory chart — it's a project where the data are large enough, messy enough, or important enough to need a real pipeline:

```
source access decision → ingestion plan → durable columnar storage (Parquet)
→ analytical database (DuckDB) → metadata → QA & reconciliation
→ analysis-ready tables → documented exports → submission package
```

The core principle:

> Use AI to lower the fixed cost of proper data engineering — not to justify sloppy research workflows.

Inspired in part by PaulGP's blog post, [*Large datasets and structured databases*](https://paulgp.substack.com/p/large-datasets-and-structured-databases).

## Table of Contents

1. [When to Use This](#1-when-to-use-this)
2. [Core Principles](#2-core-principles)
3. [Worked Example](#3-worked-example)
4. [Standing Rules](#4-standing-rules)
5. [The Three Prompts](#5-the-three-prompts)
6. [Research Design Checklist](#6-research-design-checklist)
7. [Pipeline Pattern & Repo Structure](#7-pipeline-pattern--repo-structure)
8. [Schema Breaks & Normalization](#8-schema-breaks--normalization)
9. [Aggregate Construction & QA](#9-aggregate-construction--qa)
10. [Econometric Discipline Checklist](#10-econometric-discipline-checklist)
11. [Export & Public-Repo Checklist](#11-export--public-repo-checklist)
12. [Closing Philosophy](#12-closing-philosophy)

---

## 1. When to Use This

Use this playbook when a project has one or more of:

- Large CSV, TXT, JSON, fixed-width, or Parquet files
- Many years or many source files, or multiple source systems
- Schema changes over time
- Entity identifiers that may change or need crosswalks
- Geographic or industry codes, administrative records
- Market, loan, firm, bank, household, trade, or transaction-level data
- Planned econometric or financial analysis, or outputs other researchers will inspect

Good fits: loan/application-level public data, bank regulatory data, firm-year or security-day panels, transaction-level market data, government administrative microdata, scraped/API-sourced economic datasets.

**Skip this** if the project is a small one-off table that fits comfortably in memory and won't need to be reproduced.

---

## 2. Core Principles

**A. Proper data engineering is now cheap enough to be the default.** The old shortcut — raw CSVs into Stata/R/pandas, tolerate slow and fragile workflows — isn't worth it anymore when an agent can scaffold a documented DuckDB/Parquet pipeline just as fast. The cost of doing it right has fallen, so the bar should rise.

**B. If the data don't fit in RAM, don't force them.** Don't build around full-file pandas reads or repeated CSV imports. Default to DuckDB (SQL, scans, joins, aggregation, export) + Parquet (compact typed storage) + manifests (download/conversion state) + metadata tables (variable meaning, source-era mapping). Rule of thumb: tens of GB, hundreds of millions of rows, or too slow to reload repeatedly → DuckDB/Parquet from the start.

**C. Metadata is context engineering for data.** A large dataset can't fit in a model's context window, and pasting more of it into chat doesn't fix that. Store context *inside the project* instead: schema metadata, column descriptions, source-era mappings, value labels, code definitions, manifests, checksums, software versions, license/access/privacy notes, QA tables. Rule: make the dataset self-documenting, so anyone — human or agent — can resume without reconstructing project state from memory.

**D. Plan before code.** For a complex pipeline, the plan *is* the first deliverable — not overhead. It should define the research objective, unit of observation, source files and access terms, source eras and schema breaks, canonical schema, identifier strategy, denominator definitions, ingestion strategy, QA strategy, export policy, and open methodological questions. Don't let the agent write production code before these are explicit.

**E. Ask what's feasible before asking for the result.** Before any classification, causal design, treatment assignment, entity matching, or exposure measure, ask: is this feasible from the current data? What identifiers are present or missing? What external crosswalk is required? What assumptions would this need? This is what prevents unsupported classifications, fabricated treatment variables, and premature causal language.

---

## 3. Worked Example

A short illustration of how the principles above cash out in practice, using a stylized loan-level dataset.

- **Research objective:** county-year lending volume and denial rates by lender type.
- **Source unit vs. analysis grain:** the source is one *application record*; the analysis grain is *lender-county-year*. Don't conflate the two when writing aggregation code.
- **Identifiers:** `lender_id` is stable after 2018 but uses a legacy numbering scheme before that — flag this as a schema break requiring a crosswalk, not a silent join.
- **Denominator:** "denial rate" = `denied_records / (denied_records + originated_records)`, excluding withdrawn and incomplete applications. Name it `decisioned_records`, not `total_records`, and document the exclusion explicitly.
- **Ingestion:** pull one year at a time via DuckDB's native CSV reader, convert to Parquet immediately, validate row count against the source file's published total before moving to the next year.
- **Claims currently supported:** descriptive lending volume and denial-rate panels by county-year.
- **Claims not yet supported:** any statement about *why* denial rates differ by lender type — that requires a causal design and controls this dataset doesn't yet have.

This is the level of specificity every project plan in Section 6 should reach before ingestion starts.

---

## 4. Standing Rules

These apply to *every* prompt below unless a section says otherwise. Later prompts reference this block by name instead of repeating it.

- Work only inside the repository root; don't inspect outside it except paths I explicitly provide.
- Don't access restricted, private, or licensed data until access and redistribution rules are stated.
- Don't download data, call an API, or run a destructive command until you show the exact command and I approve it.
- Don't use pandas for full raw files; use DuckDB and Parquet for large data unless there's a documented exception.
- Prefer year-, period-, or chunk-at-a-time ingestion over full raw-first downloads.
- Build in phases; don't make research claims before QA and denominator definitions are settled.
- Don't classify entities, assign treatments, or infer identities without the required identifier, name, or crosswalk source.

---

## 5. The Three Prompts

### Opening Prompt

Use this to start a new project.

```
We are building a research-grade large-data pipeline for economic, statistical,
econometric, or financial analysis. This is not a quick demo or notebook-only project.

Apply the Standing Rules from the playbook.

Project objective: [STATE THE RESEARCH QUESTION OR DATA-CONSTRUCTION GOAL]
Data sources: [LIST KNOWN SOURCE FILES, APIS, URL PATTERNS, OR LOCAL FILES]
Source access and permissions: [PUBLIC / RESTRICTED / API-BASED / LICENSED / LOCAL-ONLY]
Expected scale: [ROWS / GB / YEARS / FREQUENCY IF KNOWN]

First task: create a project plan. Do not download data or write production code yet.
The plan must cover:
1. Research objective and intended final unit of observation.
2. Source files, access method, permissions, and source eras.
3. Expected schema breaks or format changes.
4. Proposed canonical schema.
5. Identifier and crosswalk strategy.
6. Denominator and outcome definitions.
7. Ingestion strategy that avoids unnecessary full raw CSV downloads.
8. Parquet/DuckDB/database design.
9. QA and reconciliation strategy.
10. Export and public-repo policy.
11. Provenance, privacy, and redistribution risks.
12. Open methodological questions.
```

### Stage Gates

Pause points the agent must respect before proceeding:

| Gate | Must be resolved before... |
|---|---|
| **Access** | ...any download or API pull: source, access rules, storage estimate, exact command, provenance fields |
| **Pilot** | ...full ingestion: 2–3 representative source units validated |
| **Rebuild** | ...modifying generated data: reason, inputs affected, outputs replaced, QA checks stated |
| **Export** | ...creating researcher-facing outputs: grain, denominators, row counts, sample design, manifest checked |
| **Public-review** | ...commit or push: docs, tests, secrets scan, large-file scan, license/privacy review, staged file list |

### Ingestion Prompts

```
Apply the Standing Rules. Design the ingestion step.

- Use DuckDB to read CSV/JSON/Parquet directly when feasible; convert each unit
  to Parquet immediately after a successful read.
- Validate row count and key columns after each unit; write/update a manifest
  with source URL or path, retrieval timestamp, file size, checksum, and
  software version.
- Support resume/retry; estimate disk use before running.
- Do not delete raw intermediates unless explicitly approved.
```

Before full ingestion, validate a small sample first:

```
Apply the Standing Rules. Validate 2-3 pilot source units (or a byte-range/HEAD
preview) covering expected schema differences before any full ingestion.

- Report status code, content type, size, and a header/column preview.
- Convert pilot units to Parquet, add source_era if relevant, validate row counts.
- Do not proceed to full ingestion until pilot validation passes.
```

### Closing Prompt

Use this before final commit, push, or submission.

```
Apply the Standing Rules. We are at final review. Do not modify data unless a
check fails and you show the proposed fix first. Review the whole repo for:

1. Methodological consistency: units of observation, denominators, exclusions,
   schema breaks, identifier/classification limitations.
2. Implementation consistency: scripts match docs, manifests match outputs,
   row counts reconcile, export samples are representative.
3. Public submission readiness: README clear, requirements present, tests pass,
   no local paths or secrets, no oversized files staged, access/license/privacy
   documented.
4. Research honesty: no unsupported causal or classification claims, limitations
   stated plainly.

Show: issues found, files changed (if any), tests run, final staged file list,
and whether the repo is ready to push.
```

---

## 6. Research Design Checklist

Answer these before writing pipeline code — not after.

**Unit of observation.** Name both the *source* unit (one loan, one trade, one filing, one survey response) and the *analysis* grain (county-year, firm-quarter, security-day panel). Don't conflate them.

**Identifiers.** For each candidate identifier (`firm_id`, `permno`, `gvkey`, `lei`, `rssd_id`, `county_fips`, `cusip`, `isin`...): is it stable over time? Does it change across source eras? Does it need a crosswalk? Does it preserve leading zeros? Is it unique at the intended grain? Is it missing for some years?

**Denominators.** Not optional — define before computing any rate. What's the numerator and denominator? Which records are excluded, and are they excluded from the numerator only or both? Use explicit names (`eligible_records`, `active_entities`, `trading_days`) rather than vague ones (`total`, `count`) unless precisely documented elsewhere.

**Allowed claims.** State explicitly, at each stage, what the data can and can't yet support:

- *Allowed:* descriptive panel construction, row-count reconciliation, market-share calculation after valid classification, entry/exit after identifier resolution.
- *Not yet:* causal treatment effects, entity classification without names/crosswalks, cross-era matching without stable IDs, geographic inference without normalized geography.

---

## 7. Pipeline Pattern & Repo Structure

Canonical flow:

```
source access & validation → ingestion manifest → period Parquet files
→ canonical DuckDB table → metadata tables → schema audit
→ normalization/crosswalk views → aggregate tables → research-readiness audit
→ exported analysis files → public/private repo package
```

Recommended layout:

```
repo/
  AGENTS.md          rules for agents (see below)
  README.md
  requirements.txt
  .gitignore
  scripts/
  docs/
  data/
    raw/  parquet/  duckdb/
  output/
  tests/
```

**AGENTS.md seed** — copy the Standing Rules (Section 4) verbatim into this file, then add:

```
Keep generated large files out of Git unless explicitly approved.
```

**Generated artifacts to expect:** `data/raw/download_manifest.json`, `data/source_manifest.json`, `data/parquet/conversion_metadata.json`, `data/duckdb/project.duckdb`, `docs/schema_audit.md`, `docs/research_readiness_audit.md`, `docs/export_outputs.md`, `output/export_manifest.csv`.

**Recommended database objects:** `canonical_records`, `column_metadata`, `source_summary`/`year_summary`, normalization/crosswalk tables, analysis-ready aggregates, missing-data QA tables, code/status metadata tables, `build_log`.

---

## 8. Schema Breaks & Normalization

Many economic and financial datasets change shape over time — treat this as a design feature, not an exception. Common breaks: a variable is renamed, units change, the identifier system changes, industry or geographic codes change, reporting rules change, old files use codes while new ones use labels.

```
Apply the Standing Rules. Create a schema audit: columns by year/source period,
common vs. source-era-only columns, type/unit differences, identifier
availability, missing key fields, candidate canonical fields, and fields the
research question needs but the data lack. Write docs/schema_audit.md.
Do not modify data.
```

Canonical schema should carry: `source_era`/`source_period`, canonical + original identifiers, canonical + original time variable, canonical geography/industry/entity fields, and `raw_source_columns` for important mappings.

**Normalization** (state/county/country codes, industry codes, firm/security IDs, currency units, date alignment) should preserve original raw fields, add canonical normalized fields with a source flag explaining derivation, and validate missing/malformed keys. Use small, stable internal crosswalks only — for external crosswalks, show the source and download command before pulling. **Never infer a normalized field silently if it requires an external reference table.**

---

## 9. Aggregate Construction & QA

Before building an aggregate, state: source table, target name, grain, inclusion/exclusion rules, metrics, denominators, and expected row-count reconciliation.

```
Apply the Standing Rules. Build [AGGREGATE_TABLE] from [SOURCE_TABLE].
Grain: [DEFINE EXACT GRAIN]
Metrics: [LIST METRICS]

- Exclude only the records specified; create QA tables for excluded records.
- Reconcile source rows against included + excluded rows.
- Check duplicate rows at the declared grain and null keys in the main table.
- Do not create treatment variables or classifications unless approved.
- Write documentation for the table.
```

**Every major table needs reconciliation.** Required checks: row-count reconciliation (source = included + excluded), period coverage (min/max/count), grain uniqueness, key completeness, identifier coverage by period, normalization validity, denominator reconciliation, code/status counts by period, provenance/permissions documented, export row counts match source.

```
Apply the Standing Rules. Run a research-readiness audit covering all checks
above, plus: whether the intended treatment/classification/exposure is feasible
from current data, claims currently supported, and claims not yet supported.
Do not modify data. Write docs/research_readiness_audit.md.
```

---

## 10. Econometric Discipline Checklist

Before presenting outputs as research-ready, answer: What's the panel grain, source unit, outcome, and denominator? What's excluded, and is that random, structural, or unknown? Which identifiers are stable vs. crosswalk-dependent? Are there schema, unit, or reporting breaks? Is the treatment/classification observed or inferred? Are the data allowed to be used, transformed, and shared this way? Do outputs reveal sensitive or identifiable information? What external data or controls would a causal design need? What claims are descriptive-only vs. would need a causal design?

Use this language in docs:

> This dataset supports descriptive and preparatory analysis of [X]. It does not yet support causal claims about [Y]. Treatment/classification [Z] requires external enrichment before credible estimation.

---

## 11. Export & Public-Repo Checklist

**Commit:** small aggregate/sample CSVs, `export_manifest.csv`, documentation, scripts, tests, requirements.
**Generate locally, don't commit:** raw source files, intermediate Parquet, the DuckDB file, large full-table exports, temp files.

```gitignore
data/raw/*
data/parquet/*
data/duckdb/*
output/*
*.duckdb
*.parquet
*.zip
*.csv.gz
.env
.env.*
.venv/
*.partial
*.tmp
*.log

# then explicitly allow intended public outputs:
!output/[small_aggregate].csv
!output/[sample].csv
!output/export_manifest.csv
```

README should state: what the repo is/isn't, data scale, source access and license note, committed vs. generated outputs, setup and reproduction commands, key caveats, and a documentation map.

```
Apply the Standing Rules. Export researcher-facing outputs.

- Export the main small aggregate as CSV if reviewable; large tables as local
  Parquet only (don't commit without explicit approval).
- Create a stratified sample CSV across relevant years/groups, not
  first-rows-in-order.
- Add human-readable labels only from an approved metadata/crosswalk source —
  never infer names from codes.
- Confirm outputs comply with source license, terms, privacy, and
  redistribution rules.
- Write output/export_manifest.csv and docs/export_outputs.md.
```

Final pre-push scan: search committed files for local paths, usernames, emails, API keys/tokens, PII, raw or oversized data files, private notes, and unsupported claims — then run the Closing Prompt (Section 5) for the full review.

---

## 12. Closing Philosophy

The researcher controls the research design; the agent accelerates implementation. It can help with source access planning, pipeline scaffolding, ingestion/conversion scripts, DuckDB SQL, metadata tables, QA scripts, and documentation drafts.

The researcher alone decides: whether the data may be accessed, transformed, and shared; what the data mean; the unit of observation and denominator; what identifiers and schema breaks imply; what claims are and aren't supported; and what gets committed versus kept local.

Practices worth repeating on every project: start with access rules, grain, identifiers, and denominators before anything else; validate source access before bulk ingestion; run a representative pilot before full conversion; prefer chunked conversion over raw-first downloads; build lightweight tests early; separate supported descriptive claims from unsupported causal ones.
