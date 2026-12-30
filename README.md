<p align="center">
  <img src="assets/icon.png" alt="pgblood icon" width="128" height="128" />
</p>

<h1 align="center">pgblood</h1>

<p align="center">
  <strong>A high-performance, GPU-native macOS PostgreSQL client with built-in Schema Vector RAG and AI SQL guardrails — written in <a href="https://blood-lang.org">Blood</a>.</strong>
</p>

<p align="center">
  <a href="https://github.com/AswinVijayanO/pgblood/actions/workflows/ci.yml">
    <img src="https://github.com/AswinVijayanO/pgblood/actions/workflows/ci.yml/badge.svg" alt="CI Build" />
  </a>
  <img src="https://img.shields.io/badge/status-pre--alpha%20%2F%20still%20building-orange" alt="Status: Still Building" />
  <img src="https://img.shields.io/badge/platform-macOS%2015%2B%20Apple%20Silicon-blue" alt="macOS Apple Silicon" />
  <img src="https://img.shields.io/badge/license-MIT-green" alt="MIT License" />
</p>

> **Public Open Source · Still Building**
> `pgblood` is a public open-source project currently in **early pre-alpha**. It is actively under development alongside the [Blood programming language](https://github.com/anomalyco/blood) (`v0.0.28`), and APIs/features are evolving rapidly. Contributions, issues, and ideas are welcome!

---

## Features

* **Native GPU-Rendered UI:** Built directly on Blood's `ui` and `ui.app` packages with an Apple System Dark / Liquid Glass aesthetic (`Squircle` grouped cards, `Capsule` pill controls, and 3.1 MB single-binary footprint).
* **Onboarding & Schema Vector RAG:**
  * Guided onboarding connects to PostgreSQL and queries `pg_catalog` (`pg_class`, `pg_namespace`, `pg_attribute`) to index every table, column name, and data type into an in-memory **128-dim L2-normalized vector index**.
  * Natural-language prompts retrieve the top-K most relevant tables and columns via cosine similarity before calling your LLM.
* **Bring Your Own LLM (Local or Cloud):**
  * Works with any OpenAI-compatible `/v1/chat/completions` endpoint — including **LM Studio**, **Ollama**, and **OpenAI**.
  * Automatically normalizes base URLs (e.g. `http://localhost:1235/v1` → `http://localhost:1235/v1/chat/completions`) and permits local `http://localhost` / private IP calls.
* **Destructive & Mutating SQL Guardrails:**
  * Real-time SQL risk analysis flags `DELETE` (including missing `WHERE`), `UPDATE` (with extra warning if `WHERE` is missing), `DROP`, `TRUNCATE`, `ALTER`, and `INSERT`.
  * Blocks auto-execution on AI-generated destructive queries and requires an explicit **Confirm & Run** click.
* **Paginated Result Grid:** Fast 100-row windowed rendering with nanosecond query timing.
* **Entity-Relationship (ER) Diagram & JOIN Preview:** Inspects `pg_catalog.pg_constraint` to display entity cards, column types, foreign key links (`→ target.col`), and one-click **Preview JOIN** queries.

---

## Screenshots

### Onboarding & Schema Vector Indexing
![pgblood Onboarding](assets/onboard.png)

### Workspace, Schema RAG & Destructive SQL Guardrail
![pgblood Workspace and Guardrail](assets/workspace.png)

### Entity-Relationship (ER) Diagram & Foreign Key Explorer
![pgblood ER Diagram](assets/er_diagram.png)

---

## Quick Start

### Option 1: Download Initial Build (`macOS Apple Silicon`)
An initial prebuilt `macos-arm64` binary archive is included in [`dist/pgblood-macos-arm64.tar.gz`](dist/pgblood-macos-arm64.tar.gz) (and on [GitHub Releases](https://github.com/AswinVijayanO/pgblood/releases)):

```bash
tar -xzf dist/pgblood-macos-arm64.tar.gz
./pgblood
```

### Option 2: Build from Source
Requires **macOS 15+ on Apple Silicon** with Xcode Command Line Tools and [Blood](https://blood-lang.org) (`0.0.28`):

```bash
# Install Blood
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"

# Check, test, lint, and build
git clone https://github.com/AswinVijayanO/pgblood.git
cd pgblood
blood check
blood test
blood lint
blood build -o pgblood
./pgblood
```

---

## Roadmap (In Progress)
- [ ] Multi-tab SQL editors & saved connection profiles
- [ ] Virtualized horizontal + vertical grid scrolling & column resizing
- [ ] `EXPLAIN ANALYZE` visual query plan tree
- [ ] CSV / JSON / Parquet result export
- [ ] Optional remote embedding model support (`/v1/embeddings`) alongside local vector indexing

---

## License
MIT — see [LICENSE](LICENSE).
