# Large-Scale Research Data Pipeline Playbook

Reusable prompts and design rules for building disciplined, AI-agent-assisted data pipelines for economic, statistical, econometric, and financial research.

## What this is

A single markdown playbook you paste — in whole or in part — into an AI coding agent (Codex CLI, Claude Code, Cursor, etc.) to keep a large-data research project disciplined, from the first access decision through final submission. It covers ingestion strategy, DuckDB/Parquet defaults, identifier and denominator discipline, schema-break handling, QA, and public-repo hygiene.

## What this isn't

Not a library and not something you install. There's no code to run here — it's a process and prompt reference you copy from into your own project.

## Quickstart

1. Open [`playbook.md`](./playbook.md).
2. Start a new project with the **Opening Prompt** (Section 5) — it produces a project plan before any code is written.
3. Copy the **Standing Rules** (Section 4) into your repo's `AGENTS.md`.
4. Use the **Ingestion**, **Aggregate**, and **Export** prompts (Sections 5, 9, 11) as the project moves forward.
5. Run the **Closing Prompt** (Section 5) before every commit or push.

## Structure

- `playbook.md` — the full guide: core principles, a worked example, the three copy-paste prompts, stage gates, and checklists for research design, schema breaks, QA, and export.
- `LICENSE` — MIT.

## Why

Inspired by PaulGP's [*Large datasets and structured databases*](https://paulgp.substack.com/p/large-datasets-and-structured-databases). Built from lessons learned running real large-data empirical projects — raw-first downloads that ate a day before any validation happened, denominators left vague until a rate turned out to mean something different than assumed, and identifiers that quietly changed across source eras.

## License

MIT — see [LICENSE](./LICENSE).
