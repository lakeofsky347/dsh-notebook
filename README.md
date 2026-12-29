<div align="center">

<!-- Replace with a clean SVG logo or banner if available -->
<h1>DSH Notebook</h1>

<p><strong>A local-first research notebook, source-grounded Q&amp;A, and interactive study workbench for DeepSeek Harness.</strong></p>

<p>
  <a href="https://github.com/lakeofsky347/dsh-notebook/releases"><img src="https://img.shields.io/github/v/release/lakeofsky347/dsh-notebook?style=flat-square" alt="Release" /></a>
  <a href="https://nodejs.org/"><img src="https://img.shields.io/badge/node-%3E%3D24.9.0-339933?style=flat-square" alt="Node.js >= 24.9.0" /></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue?style=flat-square" alt="License: MIT" /></a>
  <a href="https://github.com/lakeofsky347/dsh-notebook/stargazers"><img src="https://img.shields.io/github/stars/lakeofsky347/dsh-notebook?style=flat-square" alt="Stars" /></a>
</p>

<p>
  <a href="#-quick-start">Quick Start</a> ·
  <a href="#-why-dsh-notebook">Why</a> ·
  <a href="#-features">Features</a> ·
  <a href="#-how-it-works">How It Works</a> ·
  <a href="#-roadmap">Roadmap</a> ·
  <a href="./docs/USER_GUIDE.zh-CN.md">中文手册</a>
</p>

<!-- Hero visual: add a 10s GIF or crisp screenshot at ./docs/assets/demo.gif showing Auto-Build, citations, and Studio -->

</div>

---

## ⚡ Quick Start

Install into DeepSeek Harness in under 30 seconds — zero external database, 100% local SQLite storage:

```bash
# Option 1: Install the release package into DeepSeek Harness (Desktop profile)
# Download the latest tarball from https://github.com/lakeofsky347/dsh-notebook/releases/latest
# Quit DSH first, then run:
dsh plugin --profile desktop add "/path/to/lks347-dsh-notebook-1.0.1.tgz"

# Option 2: Preview the UI locally with built-in mock host & sample data (Node.js >= 24.9.0)
git clone https://github.com/lakeofsky347/dsh-notebook.git
cd dsh-notebook
npm ci --legacy-peer-deps && npm run dev
```

**Expected output (Option 2):**

```text
开发预览（模拟数据）：http://127.0.0.1:8765/dev/preview.html
```

> **macOS note:** If `dsh` is not in your `PATH`, use `"/Applications/DeepSeek Harness.app/Contents/Resources/runtime/cli/bin/dsh"`. After installation, reopen DSH and click **Notebook (笔记本)** in the sidebar. For step-by-step usage, upgrades, backup, and troubleshooting, see the [Chinese User Guide](./docs/USER_GUIDE.zh-CN.md).

---

## 🎯 Why DSH Notebook?

Researching and studying in plain chat threads quickly degrades into scattered browser tabs, unverified claims, and throwaway history.

- **Problem:** Developers and learners waste time copy-pasting excerpts into chat windows with no way to audit claims against original sources or retain structured practice progress.
- **Gap:** Cloud notebook apps lock your sources into hosted accounts with fixed models, while standard AI chats lack per-source filtering, clickable passage verification, and interactive study loops.
- **Fix:** `DSH Notebook` embeds a full research and study workbench directly inside DeepSeek Harness — stored in one local SQLite file and powered by whatever models and web tools you already configure in DSH.

| Feature | Plain AI Chat | Cloud Notebooks (e.g. NotebookLM) | **DSH Notebook** |
| :--- | :---: | :---: | :---: |
| Source-grounded Q&A with clickable citations | ❌ | ✅ | ✅ |
| Automated web research → cited study guide | ⚠️ | ✅ | ✅ |
| Interactive quizzes & flashcards with retry queues | ❌ | ✅ | ✅ |
| Bring your own LLM & search tools via DSH | ✅ | ❌ | ✅ |
| 100% local SQLite library, zero cloud lock-in | ⚠️ | ❌ | ✅ |

---

## ✨ Features

- **Source-Grounded Q&A & Verifiable Citations** — Collect web pages, pasted text, local UTF-8 files (`.txt`, `.md`, `.csv`, `.json`), and saved notes; toggle sources per turn and click any `[sourceId]` citation to inspect the exact saved text.
- **Auto-Build Research Agent** — Describe a learning goal and pick 3, 5, or 8 target sources; the agent uses DSH's `web_search` and `web_fetch` tools to gather, deduplicate, and ingest pages, then produces a cited Study Guide automatically.
- **Interactive Studio (7 Artifact Types)** — Generate Study Guides, Briefings, Reports, Mind Maps, Data Tables, and interactive **Quizzes** (locally graded MCQs) and **Flashcards** (recall-first reveal, self-rating, and wrong-item / needs-review retry queues).
- **Zero-Dependency Local Retrieval** — Stores notebooks, chunks, artifacts, and practice history in a single `library.sqlite` via Node's built-in `node:sqlite`, indexed with CJK-aware unigram/bigram BM25 search — no vector DB or embedding API needed.
- **Capability-Based DSH Integration** — Adapts automatically to DSH host capabilities without a fixed version lock, exposes 18+ `notebook_*` tools, and lets you bind any notebook directly to regular DSH chat sessions.

---

## 🏗 How It Works

```mermaid
flowchart LR
    A[Web / Local Files / Notes] --> B[Chunker & CJK BM25]
    B --> C[(Local SQLite Library)]
    C --> D[Grounded Q&A & Citations]
    C --> E[Studio: Guides, Quizzes & Flashcards]
    F[DSH Web Search & Fetch] -. Auto-Build .-> A
```

DSH Notebook runs as a Cordis plugin inside DeepSeek Harness (`@lks347/dsh-notebook`), persisting all sources, chunks, artifacts, and study attempts to `<profile>/plugin-data/dsh-notebook/library.sqlite`. See the [User Guide (中文)](./docs/USER_GUIDE.zh-CN.md) and acceptance reports in [`docs/`](./docs/) for full workflows and architecture notes.

---

## ⚙️ Configuration

All plugin options are optional and use sensible defaults via the Cordis `Config` schema (`src/index.js`):

| Option | Default | Description |
| :--- | :--- | :--- |
| `dataDir` | `<profile>/plugin-data/dsh-notebook` | Directory where `library.sqlite` is stored |
| `maxNotebooks` | `100` | Maximum number of notebooks in the library |
| `maxSourcesPerNotebook` | `50` | Maximum sources allowed per notebook |
| `chunkChars` / `chunkOverlap` | `1200` / `150` | Character window and overlap used for BM25 indexing |
| `topK` / `maxInjectChars` | `8` / `16000` | Passages retrieved and character budget injected per turn |
| `assistantTimeoutMs` / `assistantMaxSteps` | `180000` / `24` | Grounded Q&A time budget (3 min) and max tool steps |
| `researchTimeoutMs` / `researchMaxSteps` | `900000` / `48` | Auto-Build / research time budget (15 min) and max steps |

To uninstall while keeping your local SQLite library intact, quit DSH and run `dsh plugin --profile desktop remove @lks347/dsh-notebook`.

---

## 🗺 Roadmap

- [x] v1.0 — Local SQLite library, CJK-aware BM25 Q&A, Auto-Build research agent, and interactive Studio (quizzes, flashcards, study guides)
- [x] v1.0.1+ — Capability-based DSH runtime compatibility without version lock
- [ ] v1.1 — Native PDF / DOCX ingestion and visual rendering for Mind Maps & Data Tables *(PRs welcome!)*
- [ ] v1.2 — Portable notebook import/export bundles and spaced-repetition scheduling for flashcards

---

## 🤝 Contributing

Issues and PRs are welcome! To add a feature or fix a bug:

1. Fork the repo and create a branch from `main`.
2. Install dependencies and run the test suite (`Node.js >= 24.9.0`):

   ```bash
   npm ci --legacy-peer-deps
   npm test
   npm run test:ui   # Chrome/Chromium UI check (override path via CHROME_BIN)
   ```

3. Open a Pull Request with a clear summary, reproduction steps, and before/after output.

---

## 📄 License

MIT © 2026 [SkyLake (lakeofsky347)](https://github.com/lakeofsky347)

Third-party artwork attributions (DeepSeek Harness running whale and particle whale assets) are documented in [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md).

---

<p align="center">
  If this saved you time or helped you learn faster, consider giving it a ⭐ — it really helps!
</p>
