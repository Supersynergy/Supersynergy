<p align="center">
  <a href="https://github.com/Supersynergy">
    <img src="assets/supersynergy-logo.png" alt="SuperSynergy" width="260">
  </a>
</p>

<h1 align="center">Maxim · SuperSynergy</h1>

<p align="center">
  <strong>AI Systems Engineer · Local-First Developer Tools & Agent Infrastructure</strong><br>
  I find where engineering workflows break down and build fast, local-first tools to fix them.
</p>

<p align="center">
  <a href="#prime-project">Prime Project</a> ·
  <a href="#top-10-projects">Top 10 Projects</a> ·
  <a href="#field-notes">Field Notes</a> ·
  <a href="#find-a-tool-for-the-job">Tool Guide</a> ·
  <a href="#get-in-touch">Contact</a>
</p>

---

<a id="prime-project"></a>

## Prime Project: Find Everything

<p align="center">
  <a href="https://github.com/Supersynergy/find-everything">
    <img src="assets/projects/find-everything.webp" width="520" alt="Find Everything: Local macOS Search for 18M+ Files">
  </a>
</p>

**[Find Everything](https://github.com/Supersynergy/find-everything)** is a native SwiftUI/AppKit macOS file search app, JSON CLI, and MCP server built for massive local disks (**18M+ indexed files** without Spotlight):

- **Instant search & navigation:** sub-50 ms SQLite trigram lookups, zero-fsync count caching, drag-resizable `Name`/`Path` columns, quick-filter chips, clickable folder breadcrumbs, and a complete native macOS menu bar.
- **Smart incremental indexing & reversible de-indexing:** bridge multi-day gaps in seconds with `fe catch-up auto` or refresh single folders via `fe extend`, without full rebuilds. Exclude noisy folders from the right-click menu or scope popover (`×`) without ever touching files on disk.
- **Built-in power tools:** on-demand Storage Inspector (treemap, largest items, duplicates), local document text/OCR search, and SSH-aware remote storage commands.

[Explore Find Everything →](https://github.com/Supersynergy/find-everything) · [Latest Releases](https://github.com/Supersynergy/find-everything/releases)

---

<!-- BEGIN PROJECT GALLERY -->
<a id="top-10-projects"></a>

## Top 10 Projects

Focused on the **10 highest-impact tools and guides**, ordered by practical everyday value.

### Core Software & Agent Infrastructure

<p>
  <a href="https://github.com/Supersynergy/find-everything"><img src="assets/projects/find-everything.webp" width="360" alt="Find Everything (open repository)"></a>
  <a href="https://github.com/Supersynergy/openfilm"><img src="assets/projects/openfilm.webp" width="360" alt="OpenFilm (open repository)"></a>
</p>

1. **[Find Everything](https://github.com/Supersynergy/find-everything)** *(Prime)* · Native macOS file search across 18M+ files with smart incremental catch-up, reversible de-indexing, Storage Inspector, CLI & MCP.
2. **[OpenFilm](https://github.com/Supersynergy/openfilm)** · Open-source AI video agent that turns any coding agent into a full-control video studio with editable timelines.

<p>
  <a href="https://github.com/Supersynergy/agent-token-saver"><img src="assets/projects/agent-token-saver.webp" width="360" alt="Agent Token Saver (open repository)"></a>
  <a href="https://github.com/Supersynergy/synapse-memory"><img src="assets/projects/synapse-memory.webp" width="360" alt="Synapse Memory (open repository)"></a>
</p>

3. **[Agent Token Saver](https://github.com/Supersynergy/agent-token-saver)** · Run verification checks once, retain complete evidence, and cut coding-agent token waste.
4. **[Synapse Memory](https://github.com/Supersynergy/synapse-memory)** · Local-first SQLite memory for coding assistants with dated facts and source citations.

<p>
  <a href="https://github.com/Supersynergy/superiss"><img src="assets/projects/superiss.webp" width="360" alt="Superiss (open repository)"></a>
  <a href="https://github.com/Supersynergy/HeavenKey"><img src="assets/projects/HeavenKey.webp" width="360" alt="HeavenKey (open repository)"></a>
</p>

5. **[Superiss](https://github.com/Supersynergy/superiss)** · Local task coordination for coding agents with atomic ownership claims and proof before done.
6. **[HeavenKey](https://github.com/Supersynergy/HeavenKey)** · Local-first password manager and passkeys for desktop and Android with encrypted device sync.

### Skill Routing & Curated Guides

<p>
  <a href="https://github.com/Supersynergy/agent-token-saver-skill-router"><img src="assets/projects/agent-token-saver-skill-router.webp" width="360" alt="Skill Router (open repository)"></a>
  <a href="https://github.com/Supersynergy/awesome-ai-video-editing"><img src="assets/projects/awesome-ai-video-editing.webp" width="360" alt="AI Video Editing (open repository)"></a>
</p>

7. **[Skill Router](https://github.com/Supersynergy/agent-token-saver-skill-router)** · Load only the skills a task needs instead of stuffing dozens of prompts into context.
8. **[AI Video Editing](https://github.com/Supersynergy/awesome-ai-video-editing)** · 110+ curated AI video editing tools, MCP servers, and programmable CLI media pipelines.

<p>
  <a href="https://github.com/Supersynergy/awesome-ai-agents-2026"><img src="assets/projects/awesome-ai-agents-2026.webp" width="360" alt="AI Agents 2026 (open repository)"></a>
  <a href="https://github.com/Supersynergy/awesome-awesome-best-of-repo-lists"><img src="assets/projects/awesome-awesome-best-of-repo-lists.webp" width="360" alt="Awesome Awesome Best of Repo Lists (open repository)"></a>
</p>

9. **[AI Agents 2026](https://github.com/Supersynergy/awesome-ai-agents-2026)** · Compare AI agents for coding, research, and automation by runtime and real setup needs.
10. **[Awesome Best-of Repo Lists](https://github.com/Supersynergy/awesome-awesome-best-of-repo-lists)** · Meta-catalog indexing 967 curated repo lists across 15 categories in 18 languages.

[Browse all public repositories →](https://github.com/Supersynergy?tab=repositories&type=source)
<!-- END PROJECT GALLERY -->

---

<a id="field-notes"></a>

## Field Notes & Upstream Fixes

- **002 · [When less context costs more](https://github.com/Supersynergy/Supersynergy/blob/main/field-notes/002-when-less-context-costs-more.md):** One Codex setup, three tasks. A large Git diff used **42% fewer tokens**, while a process table used **32% more**.
- **001 · [Why a large PDF could disappear from an Unsloth Studio chat](https://github.com/Supersynergy/Supersynergy/blob/main/field-notes/001-unsloth-attachments.md):** Traced silent missing passages to the retrieval fallback ([merged fix](https://github.com/unslothai/unsloth/pull/9630)).
- **Moli (Rust automation browser):** Merged upstream fixes for a debugger reconnect race ([PR #2661](https://github.com/lexmount/moli/pull/2661)) and missing events across redirects ([PR #2663](https://github.com/lexmount/moli/pull/2663)).

---

<a id="find-a-tool-for-the-job"></a>

## Find a Tool for the Job

| Goal | Start here |
| --- | --- |
| Search millions of files on macOS instantly without Spotlight | **[Find Everything](https://github.com/Supersynergy/find-everything)** |
| Turn a coding agent into a controllable AI video studio | **[OpenFilm](https://github.com/Supersynergy/openfilm)** · [AI Video Editing](https://github.com/Supersynergy/awesome-ai-video-editing) |
| Cut agent token waste and keep verifiable check evidence | **[Agent Token Saver](https://github.com/Supersynergy/agent-token-saver)** · [Skill Router](https://github.com/Supersynergy/agent-token-saver-skill-router) |
| Give coding sessions persistent local memory and task handoffs | **[Synapse Memory](https://github.com/Supersynergy/synapse-memory)** · **[Superiss](https://github.com/Supersynergy/superiss)** |
| Keep passwords and passkeys local with encrypted sync | **[HeavenKey](https://github.com/Supersynergy/HeavenKey)** |
| Compare agents or explore curated open-source catalogs | **[AI Agents 2026](https://github.com/Supersynergy/awesome-ai-agents-2026)** · **[Awesome Best-of Repo Lists](https://github.com/Supersynergy/awesome-awesome-best-of-repo-lists)** |

---

<a id="get-in-touch"></a>

## Get in Touch

For engineering roles or collaborations in developer productivity, local-first tools, or AI agent systems, [open a conversation on this profile repository](https://github.com/Supersynergy/Supersynergy/issues/new).

<p align="center">
  <sub>Made by <a href="https://github.com/Supersynergy">SuperSynergy</a> · <a href="https://github.com/Supersynergy/find-everything">Find Everything</a></sub>
</p>
