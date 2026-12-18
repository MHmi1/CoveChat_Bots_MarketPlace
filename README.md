# CoveChat AI Bots Marketplace

<p align="center">
  <strong>Verified, Ready-to-Upload <code>.covebot</code> AI Packages for Self-Hosted <a href="https://covechat.dev">Cove</a> Servers</strong><br/>
  Zero external containers · Sandboxed WebAssembly (<code>wazero</code> / WASI Preview 1) · Enterprise Data Governance
</p>

---

## Overview

**CoveChat AI Bots Marketplace** is the official distribution repository maintained by the **Cove AI & Digital-Twin Engineering Team**. It publishes verified, self-contained **`.covebot`** packages—including production-ready open-source bots and domain-specific enterprise demo editions—that Cove server owners can install directly from **Settings > Server admin > Uploaded bots** in seconds.

Every package in this repository runs inside Cove's built-in **`wazero` WebAssembly sandbox** with strict memory, CPU, storage, and HTTPS host allow-list isolation—eliminating the need to deploy external Docker containers, Python servers, or separate vector databases.

<p align="center">
  <img src="docs/images/01_cove_bot_sandbox_architecture.png" alt="Cove Zero-Server Sandboxed WebAssembly Bot Architecture" width="100%"/>
</p>

---

## Available Bots Catalog

| Bot Package | Package ID | Version | Size | Min Cove Server | Status | Download & Docs |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| <img src="bots/professor-digital-twin/avatar.png" width="24" align="absmiddle"/> **Professor Digital Twin** | `dev.covechat.digitaltwin.professor` | `1.0.0` | `1.31 MB` | `0.12.0+` | **Available Now** | [Full Documentation](bots/professor-digital-twin/README.md) · [Download `.covebot`](bots/professor-digital-twin/professor-digital-twin.covebot) |

---

## Featured Release: Professor Digital Twin (`v1.0.0`)

**Professor Digital Twin** turns any Cove channel or direct message into a 24/7 multilingual academic assistant grounded in a professor's real syllabus, lecture slides, and course policies.

<p align="center">
  <img src="docs/images/02_professor_digital_twin_pipeline.png" alt="Professor Digital Twin Ingestion, Hybrid RAG and Memory Pipeline" width="100%"/>
</p>

### Core Capabilities at a Glance
- **Zero-Server Execution (`1.31 MB` `.covebot`):** Runs natively inside Cove's single Go binary (`wazero` WASI Preview 1 sandbox) using Cove's built-in `10 MB` persistent Key-Value store.
- **Multilingual Academic Q&A:** Automatically detects and responds in the student's exact language (**English, Turkish, Persian, Arabic, Russian**, and more) while keeping formal academic terminology and mathematical notation intact.
- **Strict Course-Notes Mode vs. Course-First Mode:**
  - *Strict Mode (`strict_kb_only = true`):* Answers exclusively from indexed course syllabi and lecture notes, politely declining out-of-syllabus or unrelated questions.
  - *Course-First Mode (`strict_kb_only = false`):* Prioritizes and cites uploaded course notes first, transparently distinguishing general academic clarifications.
- **In-Sandbox Multilingual Hybrid Retrieval (`< 3 ms` CPU):** Combines **Okapi BM25** lexical scoring with **256-dimensional hashed character 3/4-gram cosine similarity** fused via **Reciprocal Rank Fusion (RRF)**—handling exact technical terms as well as morphological inflections across agglutinative and non-Latin languages with zero external vector DB.
- **Multi-Format Document Ingestion & Student File Analysis:**
  - Pure-Go native parsers for **Word (`.docx`)**, **Excel (`.xlsx`)**, **HTML**, **Markdown**, and **PDF text streams** inside WebAssembly.
  - **Gemini Multimodal inline extraction** for **PDFs** and **slide images (`PNG/JPG/WebP`)**, preserving formulas, tables, and `[Page N]` / `[Sheet: Name]` citation markers.
- **Multi-Course Per-Channel Cloning (`/set_persona`):** Deploy one package and customize independent professor personas, tones (*Academic Formal, Mentoring, Socratic, Concise Expert*), strictness flags, and isolated lecture bases per course channel—plus optional sub-bot creation (`/spawn_twin`).
- **Asynchronous Structured Student Memory:** Maintains a 6-turn sliding conversation window plus a background Cove timer (`SetTimer`) that incrementally updates each student's persistent JSON learning profile (`topics_discussed`, `open_questions`, `learning_preferences`) with full `/memory` and `/reset_memory` privacy controls.
- **Enterprise Security & Sealed Secrets:** API keys are stored encrypted (`AES-256-GCM`) by Cove and never displayed again; outbound HTTPS calls are restricted to port `443` on an explicit domain allow-list with SSRF and DNS-rebinding protection.

Read the complete installation, settings, and command guide in **[`bots/professor-digital-twin/README.md`](bots/professor-digital-twin/README.md)**.

---

## Quick Installation in Cove (`v0.12.0+`)

1. Sign in to your Cove web client as the **Server Owner** *(Cove restricts WebAssembly code packages to the Server Owner for security)*.
2. Open **Settings > Server admin > Settings** and verify under **Uploaded bots** that:
   - **Uploaded bots enabled** is switched **On**.
   - **Allow uploaded bots with code** is switched **On**.
3. Open **Settings > Server admin > Uploaded bots** and click **Upload bot**.
4. Select [`bots/professor-digital-twin/professor-digital-twin.covebot`](bots/professor-digital-twin/professor-digital-twin.covebot).
5. Review the requested permissions, enter your **Google AI Studio (Gemini) API Key**, customize the professor persona and initial syllabus notes, confirm with your owner password, and click **Install**.

---

## Upcoming Enterprise & Client Demo Bots Roadmap

This marketplace repository is designed to host modular, domain-tailored AI bot demos covering real institutional and enterprise workflows inside Cove:

| Planned Bot | Target Domain | Core Workflow | Status |
| :--- | :--- | :--- | :---: |
| **HR & Onboarding Digital Twin** | Corporate HR / Training | Internal policy Q&A, onboarding checklists, handbook citation, and new-hire mentoring | Planned |
| **Multilingual Health-Tourism Concierge** | Private Clinics & Hospitals | 5-language (`TR/EN/AR/RU/FA`) doctor directory, procedure FAQs, and pre-visit guidance | Planned |
| **Engineering & DevOps SOP Assistant** | Software & R&D Teams | Runbook retrieval, architecture decision record (ADR) search, and incident checklists | Planned |
| **KVKK / Compliance Policy Advisor** | Regulated Enterprises | Internal data-governance Q&A grounded in institutional compliance manuals | Planned |

*(Note: Enterprise proprietary pre-processing connectors and full server-side RAG microservices for high-volume institutional deployments are maintained separately under Cove Enterprise licensing.)*

---

## Security & Verification

- Every `.covebot` archive includes a deterministic **`checksums.sha256`** manifest verified by Cove before installation.
- Cove validates ZIP limits, zip-bomb ratios, JSON manifest schema (`schema: 1`), PNG avatar constraints, and WebAssembly ABI imports/exports (`cove_v1` + `wasi_snapshot_preview1` only; reactor `_initialize` only) in memory without extracting untrusted archives to disk.
- Learn more in the official Cove documentation: [Bot Packages (`covechat.dev/docs/api/bot-packages`)](https://covechat.dev/docs/api/bot-packages/).
