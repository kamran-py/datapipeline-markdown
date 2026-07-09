# Large-Scale Research Data Playbook

Reusable design rules for AI-assisted empirical-research pipelines.

## What this is

A markdown playbook to paste, in full or in part, into an AI coding agent. It covers access, ingestion, DuckDB/Parquet, identifiers and denominators, schema breaks, QA, and public-repo hygiene.

## What this isn't

Not a library or installable package: it is a process and prompt reference.

## Quickstart

1. Open [`playbook.md`](./playbook.md).
2. Start with the **Opening Prompt** (Section 5) to produce a project plan before writing code.
3. Copy the **Standing Rules** (Section 4) into your repo's `AGENTS.md`.
4. Use the **Ingestion**, **Aggregate**, and **Export** prompts as the project progresses.
5. Run the **Closing Prompt** (Section 5) before every commit or push.

## Structure

- `playbook.md` — core principles, prompts, stage gates, and checklists for design, schema breaks, QA, and export.
- `LICENSE` — MIT.

## Why

Inspired by PaulGP's [*Large datasets and structured databases*](https://paulgp.substack.com/p/large-datasets-and-structured-databases) and lessons from large empirical projects.

## License

MIT — see [LICENSE](./LICENSE).
