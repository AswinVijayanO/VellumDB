<p align="center">
  <img src="assets/icon.png" alt="VellumDB icon" width="128" height="128" />
</p>

<h1 align="center">VellumDB</h1>

<p align="center">
  <strong>Query your databases in plain English — a 3.5 MB GPU-native macOS client with FK-Graph Schema RAG, Bring Your Own AI, and built-in SQL guardrails, written from the ground up in <a href="https://blood-lang.org">Blood</a>.</strong>
</p>

<p align="center">
  <a href="https://aswinvijayano.github.io/VellumDB/">
    <img src="https://img.shields.io/badge/website-VellumDB-D8FF4B?labelColor=181D1A" alt="VellumDB Website" />
  </a>
  <a href="https://blood.so/project/aswinvijayano--pgblood/?utm_source=github&utm_medium=badge">
    <img src="https://blood.so/badges/aswinvijayano--pgblood.svg" alt="Listed on blood.so" />
  </a>
  <a href="https://github.com/AswinVijayanO/VellumDB/actions/workflows/ci.yml">
    <img src="https://github.com/AswinVijayanO/VellumDB/actions/workflows/ci.yml/badge.svg" alt="CI Build" />
  </a>
  <img src="https://img.shields.io/badge/status-pre--alpha%20%2F%20still%20building-orange" alt="Status: Still Building" />
  <img src="https://img.shields.io/badge/platform-macOS%20Apple%20Silicon-blue" alt="macOS Apple Silicon" />
  <img src="https://img.shields.io/badge/license-MIT-green" alt="MIT License" />
</p>

> **Public Open Source · Still Building**
> `VellumDB` (formerly `pgblood`) is a public open-source project currently in **early pre-alpha** (public packaged releases coming soon). PostgreSQL is supported today, with MySQL, SQLite, and DuckDB support on the roadmap. It is actively developed alongside the [Blood programming language](https://github.com/anomalyco/blood) (`v0.0.28`).

---

## Key Highlights

* **Natural Language Querying (FK-Graph Schema RAG):**
  * Inspects database catalogs (`pg_catalog`, `pg_constraint`) to index tables, columns, types, and foreign-key relationships into an in-memory **128-dim L2-normalized vector index + FK adjacency graph**.
  * Expands across multi-hop foreign keys so your LLM writes accurate `JOIN`s, `WITH RECURSIVE` CTEs, and window functions without hallucinating columns.
* **Bring Your Own AI (Local or Cloud):**
  * Works with any OpenAI-compatible `/v1/chat/completions` endpoint — **LM Studio**, **Ollama**, **Apple MLX**, **Groq**, **OpenRouter**, **Gemini**, or **OpenAI**.
  * Automatically normalizes base URLs (e.g. `http://localhost:1235/v1` → `http://localhost:1235/v1/chat/completions`) and restricts plaintext `http://` / private IPs strictly to loopback (`localhost` / `127.0.0.1` / `[::1]`).
* **Built from the Ground Up in Blood (`~3.5 MB` Metal GPU):**
  * Native macOS Metal GPU UI in a **Tactile Neo-Swiss + Georgia Serif** design system — zero Electron, zero JVM, zero webview bloat.
* **Security-First Design:**
  * **Default Read-Only Session Lock:** One-click `Read-Only` / `Read-Write` toggle in the Connection Bar enforcing `BEGIN READ ONLY; SET LOCAL statement_timeout = '15000';` on the database.
  * **Token-Based SQL Guardrails:** Strips comments and string/identifier literals before flagging `DROP`, `TRUNCATE`, `DELETE`, `UPDATE`, `COPY`, `DO`, `GRANT`, `REVOKE`, `INSERT`, `ALTER`, `CREATE`, `MERGE`, and `CALL`.
  * **macOS Keychain Secrets:** Stores DB URLs (with passwords) and LLM API keys in macOS Keychain (`com.aswinvijayano.vellumdb`), writing only password-redacted config to `0600` `~/.vellumdb/config.json`.
  * **Prompt-Isolated & Scoped RAG:** Only foreign keys touching top-K matched tables are sent, inside delimited `<schema_context>` blocks.
* **Developer Workspace:**
  * Collapsible Explorer tree (`Connections → Schemas → Tables, Views, Sequences, Functions`) with live search filtering.
  * Unified monospace SQL editor with syntax highlighting, auto-indentation, multi-tab queries, history, CSV/JSON export, and real-time syntax diagnostics.
  * GPU-rendered **Entity-Relationship (ER) Diagram** with foreign-key edges, self-referencing hierarchies, and one-click **Preview JOIN** queries.

---

## Screenshots

### Workspace, Schema RAG & SQL Diagnostics
![VellumDB Workspace](assets/workspace.png)

### Onboarding & Schema Vector Indexing
![VellumDB Onboarding](assets/onboard.png)

### Entity-Relationship (ER) Diagram & Foreign Key Explorer
![VellumDB ER Diagram](assets/er_diagram.png)

---

## Quick Start

### Public Builds Coming Soon (`macOS Apple Silicon`)
Early pre-alpha archives are available in [`dist/`](dist/) and [GitHub Releases](https://github.com/AswinVijayanO/VellumDB/releases); signed & notarized public builds are coming soon.

### Build from Source
Requires **macOS on Apple Silicon** with Xcode Command Line Tools and [Blood](https://blood-lang.org) (`0.0.28`):

```bash
# Install Blood
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"

# Check, test, lint, and build
git clone https://github.com/AswinVijayanO/VellumDB.git
cd VellumDB
blood check
blood test
blood lint
blood build --release main.blood -o vellumdb
./vellumdb
```

---

## Roadmap
- [x] PostgreSQL driver, FK-Graph Schema RAG & GPU ER diagram
- [x] Multi-tab SQL editors, CSV/JSON export & query history
- [x] Default Read-Only session lock & macOS Keychain secret storage
- [ ] Multi-database drivers: MySQL, SQLite, DuckDB & ClickHouse
- [ ] Apple Developer ID code-signing & notarization ([#4](https://github.com/AswinVijayanO/VellumDB/issues/4))
- [ ] Optional remote/local `/v1/embeddings` & enum value sampling for Schema RAG ([#5](https://github.com/AswinVijayanO/VellumDB/issues/5))
- [ ] `EXPLAIN ANALYZE` visual query plan tree

---

## License
MIT — see [LICENSE](LICENSE).
