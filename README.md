<p align="center">
  <a href="https://github.com/Supersynergy">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/supersynergy-logo-dark.png">
      <source media="(prefers-color-scheme: light)" srcset="assets/supersynergy-logo.png">
      <img src="assets/supersynergy-logo.png" alt="SuperSynergy" width="320">
    </picture>
  </a>
</p>

<h1 align="center">Maxim · SuperSynergy</h1>

<p align="center">
  <strong>AI Systems Engineer · Local-First Developer Tools · Multi-Agent Infrastructure</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Rust-Systems_%26_CLI-000000?style=flat-square&logo=rust" alt="Rust">
  <img src="https://img.shields.io/badge/Swift-macOS_SwiftUI%2FAppKit-F05138?style=flat-square&logo=swift&logoColor=white" alt="Swift macOS">
  <img src="https://img.shields.io/badge/TypeScript-Bun_%26_Node-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/SQLite-WAL_%26_FTS5-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite">
  <img src="https://img.shields.io/badge/AI_Agents-MCP_%26_Context_Engineering-6D28D9?style=flat-square" alt="AI Agents & MCP">
  <img src="https://img.shields.io/badge/Open_Source-45%2B_Repos-059669?style=flat-square" alt="Open Source">
</p>

<p align="center">
  <a href="#about-maxim">Story</a> ·
  <a href="#prime-projects">9 Prime Projects</a> ·
  <a href="#awesome-lists">Awesome Lists</a> ·
  <a href="#recruiter-snapshot">Tech Stack & Roles</a> ·
  <a href="#field-notes">Field Notes</a> ·
  <a href="#get-in-touch">Contact</a>
</p>

---

<a id="about-maxim"></a>

## About Maxim

Every tool on this profile started as a real bottleneck I refused to live with. When macOS Spotlight stalled on **18 million local files**, I built a native Swift and SQLite engine that searches them in under 50 milliseconds without wearing out an SSD. When AI coding agents burned 100k tokens re-running the same test suites or marked broken tasks as done, I built local memory, adaptive skill routing, and proof-gated task coordination so agents stay fast, verifiable, and grounded in source evidence.

I work end to end: from profiling SQLite query plans, IPC sockets, and native macOS AppKit tables to designing deterministic evaluation harnesses, Model Context Protocol (MCP) servers, and upstream bug fixes in external open-source codebases.

<a id="recruiter-snapshot"></a>

### Engineering & Recruiter Snapshot

| Area | Focus & Keywords |
| --- | --- |
| **Target Roles** | Staff / Principal AI Systems Engineer · Founding Engineer · Developer Productivity & Tooling Architect · Agentic Infrastructure Engineer |
| **AI & Agent Engineering** | AI Coding Agents, Multi-Agent Orchestration, Model Context Protocol (MCP), Context Engineering, Token & Latency Optimization, Evaluation Harnesses, Verification Gates, Local LLM Inference, Hybrid Search (FTS5 + Embeddings) |
| **Systems & Production Stack** | Rust, Swift / SwiftUI / AppKit (macOS), TypeScript / Bun / Node.js, SQLite (WAL, FTS5, Index Tuning), Systems Programming, CLI Architecture, Unix Sockets / IPC, Performance Benchmarking |
| **Verified Track Record** | 45+ Public Open-Source Repositories · 18M+ File Live Index Benchmarks · Merged Upstream PRs ([Unsloth](https://github.com/unslothai/unsloth/pull/9630), [Moli](https://github.com/lexmount/moli/pull/2661)) · Published Token-Efficiency Field Notes (**-42%** measured) |

---

<!-- BEGIN PROJECT GALLERY -->
<a id="prime-projects"></a>

## 9 Prime Projects

My nine flagship engineering projects, built local-first for real daily workloads.

### 1. Find Everything (Flagship)

<p align="center">
  <a href="https://github.com/Supersynergy/find-everything">
    <img src="assets/projects/find-everything.webp" width="460" alt="Find Everything: Native macOS File Search for 18M+ Files">
  </a>
</p>

**[Find Everything](https://github.com/Supersynergy/find-everything)** · Native macOS SwiftUI/AppKit file search, JSON CLI, and MCP server for **18M+ files** without Spotlight. Sub-50 ms SQLite trigram search, smart incremental catch-up (`fe catch-up auto` / `fe extend`), reversible de-indexing, quick-filter chips, Storage Inspector, and local document/OCR search.
`Swift` `AppKit` `TypeScript` `Bun` `SQLite FTS5` `MCP`

### 2–3. Local-First Desktop Workbenches

<p>
  <a href="https://github.com/Supersynergy/MDMaster"><img src="assets/projects/mdmaster.webp" width="360" alt="MDMaster (open repository)"></a>
  <a href="https://github.com/Supersynergy/DBMaster"><img src="assets/projects/dbmaster.webp" width="360" alt="DBMaster (open repository)"></a>
</p>

2. **[MDMaster](https://github.com/Supersynergy/MDMaster)** · Local-first Markdown editor and GitHub-fidelity preview for macOS, Windows, and Linux. Opens massive Markdown books and giant logs without UI freezes (`O(1)` seek-based Rust streaming + virtualized Source), with live in-preview `⌘F` search, scroll-synced TOC, atomic saves, and built-in Warm Handoffs (`>>>Userantwort:`). `Rust` `Tauri` `TypeScript` `Markdown` `Local-First`
3. **[DBMaster](https://github.com/Supersynergy/DBMaster)** · Native Rust desktop data workbench for **20+ formats** (CSV/TSV `.gz`/`.zst`/UTF-16, XLSX, Parquet, DuckDB, SQLite, Arrow). Cross-source lead lookup with verifiable source-row evidence, in-place DuckDB SQL, spreadsheet formulas, schema/data diffs, and MCP server. `Rust` `DuckDB` `SQLite` `Parquet` `MCP`

### 4–9. Core Agent Infrastructure & Local-First Apps

<p>
  <a href="https://github.com/Supersynergy/synapse-memory"><img src="assets/projects/synapse-memory.webp" width="360" alt="Synapse Memory (open repository)"></a>
  <a href="https://github.com/Supersynergy/superiss"><img src="assets/projects/superiss.webp" width="360" alt="Superiss (open repository)"></a>
</p>

4. **[Synapse Memory](https://github.com/Supersynergy/synapse-memory)** · Local-first SQLite memory for coding agents in Rust. Stores dated decisions and source citations in one file with zero server overhead. `Rust` `SQLite` `AI Memory`
5. **[Superiss](https://github.com/Supersynergy/superiss)** · Multi-agent task coordination with atomic ownership claims, bounded leases, and required passing checks before any task can close. `Multi-Agent` `CLI` `MCP`

<p>
  <a href="https://github.com/Supersynergy/agent-token-saver"><img src="assets/projects/agent-token-saver.webp" width="360" alt="Agent Token Saver (open repository)"></a>
  <a href="https://github.com/Supersynergy/agent-token-saver-skill-router"><img src="assets/projects/agent-token-saver-skill-router.webp" width="360" alt="Skill Router (open repository)"></a>
</p>

6. **[Agent Token Saver](https://github.com/Supersynergy/agent-token-saver)** · Run verification suites once, preserve complete evidence, and cut redundant LLM token waste across coding-agent sessions. `TypeScript` `Bun` `Token Optimization`
7. **[Skill Router](https://github.com/Supersynergy/agent-token-saver-skill-router)** · Adaptive context routing that loads only the 1 to 3 skills a task needs instead of stuffing 40 prompts into every turn. `Context Engineering` `Routing`

<p>
  <a href="https://github.com/Supersynergy/openfilm"><img src="assets/projects/openfilm.webp" width="360" alt="OpenFilm (open repository)"></a>
  <a href="https://github.com/Supersynergy/HeavenKey"><img src="assets/projects/HeavenKey.webp" width="360" alt="HeavenKey (open repository)"></a>
</p>

8. **[OpenFilm](https://github.com/Supersynergy/openfilm)** · Open-source AI video agent that turns any coding agent into a controllable video studio with editable timelines. `AI Video` `Programmable Media`
9. **[HeavenKey](https://github.com/Supersynergy/HeavenKey)** · Local-first password manager and passkeys for desktop and Android with encrypted device sync and browser extensions. `Security` `Passkeys` `Cross-Platform`

---

<a id="awesome-lists"></a>

## Awesome Lists & Open-Source Engineering Guides

Benchmarked, link-checked engineering guides curated for developers and AI teams.

<p>
  <a href="https://github.com/Supersynergy/awesome-ai-video-editing"><img src="assets/projects/awesome-ai-video-editing.webp" width="360" alt="Awesome AI Video Editing (open repository)"></a>
  <a href="https://github.com/Supersynergy/awesome-ai-agents-2026"><img src="assets/projects/awesome-ai-agents-2026.webp" width="360" alt="Awesome AI Agents 2026 (open repository)"></a>
</p>

| Guide | What You Find Inside |
| --- | --- |
| **[Awesome AI Video Editing](https://github.com/Supersynergy/awesome-ai-video-editing)** | 110+ AI video editing tools, MCP servers, and programmable CLI media pipelines |
| **[Awesome AI Agents 2026](https://github.com/Supersynergy/awesome-ai-agents-2026)** | Side-by-side comparison of coding, research, and automation agents by runtime and setup |
| **[Awesome Awesome Best of Repo Lists](https://github.com/Supersynergy/awesome-awesome-best-of-repo-lists)** | Meta-catalog indexing 967 curated repo lists across 15 categories in 18 languages |
| **[Awesome Agentic Coding](https://github.com/Supersynergy/awesome-agentic-coding)** | 50+ tools, skills, hooks, and deep-dive guides for reliable AI coding workflows |
| **[Awesome Software Gamechanger Stack](https://github.com/Supersynergy/awesome-software-gamechanger-stack)** | Benchmark-backed modern replacements for slow legacy developer and infra stacks |
| **[Awesome Local AI Agents](https://github.com/Supersynergy/awesome-local-ai-agents)** | Local LLM runners, quantization tradeoffs, privacy-first RAG, and hardware sizing |

[Browse all 45+ public repositories →](https://github.com/Supersynergy?tab=repositories&type=source)
<!-- END PROJECT GALLERY -->

---

<a id="field-notes"></a>

## Field Notes & Merged Upstream Fixes

- **002 · [When less context costs more](https://github.com/Supersynergy/Supersynergy/blob/main/field-notes/002-when-less-context-costs-more.md):** Measured one Codex setup across three tasks. A large Git diff used **42% fewer tokens**, while a process table used **32% more**.
- **001 · [Why a large PDF could disappear from an Unsloth Studio chat](https://github.com/Supersynergy/Supersynergy/blob/main/field-notes/001-unsloth-attachments.md):** Traced silent missing passages to the retrieval fallback and shipped the [merged fix (`unslothai/unsloth#9630`)](https://github.com/unslothai/unsloth/pull/9630).
- **Moli (Rust automation browser):** Merged upstream fixes for a debugger reconnect race ([PR #2661](https://github.com/lexmount/moli/pull/2661)) and missing events across redirects ([PR #2663](https://github.com/lexmount/moli/pull/2663)).

---

<a id="get-in-touch"></a>

## Get in Touch

Open to conversations around **Staff / Principal AI Systems Engineering**, **Founding Engineer** roles, **Developer Productivity**, and **Agentic Infrastructure**.

[Start a conversation on GitHub →](https://github.com/Supersynergy/Supersynergy/issues/new)

<p align="center">
  <sub>Made by <a href="https://github.com/Supersynergy">SuperSynergy</a> · Flagship: <a href="https://github.com/Supersynergy/find-everything">Find Everything</a></sub>
</p>
