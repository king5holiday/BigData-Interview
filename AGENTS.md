# AGENTS.md

## Cursor Cloud specific instructions

This is a **pure documentation repository** — a collection of Big Data interview Q&A in Markdown (Chinese). There is no source code, no build system, no automated tests, and no application framework.

### Structure

- `README.md` — Table of contents linking to all docs
- `docs/` — ~82 Markdown files covering Hadoop, Hive, Spark, Flink, HBase, Kafka, Zookeeper
- `pictures/` — Logo images referenced by the README

### Development Workflow

- **Lint**: `markdownlint '**/*.md'` (globally installed via npm)
- **Preview**: `python3 -m http.server 3000` from the workspace root, then browse `http://localhost:3000/README.md`
- There are no automated tests, build steps, or CI pipelines in this repo.

### Gotchas

- Markdown files use Chinese filenames with UTF-8 encoding; URL-encode paths when accessing docs via HTTP (e.g., `docs/HDFS%E6%9E%B6%E6%9E%84.md`).
- The raw HTTP server displays Markdown as plain text. For rendered preview, consider `grip` (installed via pip) but note it requires a GitHub API token for heavy usage.
