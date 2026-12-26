# CoveChat AI Bots Marketplace

<p align="center">
  <strong>Verified, Ready-to-Upload <code>.covebot</code> AI Packages for Self-Hosted <a href="https://covechat.dev">Cove</a> Servers</strong><br/>
  Zero external containers · Sandboxed WebAssembly (<code>wazero</code> / WASI Preview 1) · Enterprise Data Governance
</p>

---

## Overview

**CoveChat AI Bots Marketplace** is the official distribution repository maintained by the **Cove AI & Digital-Twin Engineering Team**. It publishes verified, self-contained **`.covebot`** packages—ready-to-run assistants and domain-specific enterprise demo editions—that Cove server owners can install directly from **Settings > Server admin > Uploaded bots** in seconds.

Every package in this repository runs inside Cove's built-in **`wazero` WebAssembly sandbox** with strict memory, CPU, storage, and HTTPS host allow-list isolation—eliminating the need to deploy external Docker containers, Python servers, or separate vector databases.

<p align="center">
  <img src="docs/images/01_cove_bot_sandbox_architecture.png" alt="Cove Zero-Server Sandboxed WebAssembly Bot Architecture" width="100%"/>
</p>

---

## Available Bots Catalog

Click any assistant's **Full Documentation** link to explore its detailed feature set, permissions, configurable settings, slash commands, and installation instructions.

| Bot Package | Summary | Package ID | Version | Size | Min Cove | Links |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| <img src="bots/professor-digital-twin/avatar.png" width="24" align="absmiddle"/> **Professor Digital Twin** | Multilingual 24/7 academic assistant grounded in course syllabi and lecture files with citations & student learning memory. | `dev.covechat.digitaltwin.professor` | `1.0.0` | `1.31 MB` | `0.12.0+` | [Full Details](bots/professor-digital-twin/README.md) · [Download `.covebot`](bots/professor-digital-twin/professor-digital-twin.covebot) |
| <img src="bots/turkiye-guide-bot/avatar.png" width="24" align="absmiddle"/> **Türkiye Guide & Residency Twin** | Multilingual guide for **Türkiye**: live OSM service search & routing, `İkamet İzni`, hospitals, offline server ASR, HITL follow-ups & `$9/mo` Stripe quota (`10` free / `70` monthly). | `dev.covechat.turkiye.guide` | `1.5.0` | `1.46 MB` | `0.13.2+` | [Full Details](bots/turkiye-guide-bot/README.md) · [Download `.covebot`](bots/turkiye-guide-bot/turkiye-guide-bot.covebot) |
| <img src="bots/zairyar-iraq-guide/avatar.png" width="24" align="absmiddle"/> **ZairYar — Iraq Travel & Pilgrimage Guide** | Formal, non-political multilingual guide for **cultural, historical, sightseeing & pilgrimage travel across Iraq** with OSM pins, SOS guidance, offline server ASR, health memory & `$9/mo` Stripe quota (`10` free / `70` monthly). | `dev.covechat.zairyar.pilgrim` | `1.4.0` | `1.41 MB` | `0.13.2+` | [Full Details](bots/zairyar-iraq-guide/README.md) · [Download `.covebot`](bots/zairyar-iraq-guide/zairyar-pilgrim-guide.covebot) |

---

## Featured Assistants at a Glance

### 1. [Professor Digital Twin (`v1.0.0`)](bots/professor-digital-twin/README.md)
Turns any Cove channel or DM into a grounded, 24/7 multilingual teaching assistant built around a professor's real syllabus, slides, PDFs, Word docs, and Excel sheets—complete with hybrid BM25 + vector retrieval (`< 3 ms` CPU), per-channel cloning (`/set_persona`), Socratic quizzes, and persistent student memory.

<p align="center">
  <img src="docs/images/02_professor_digital_twin_pipeline.png" alt="Professor Digital Twin Ingestion, Hybrid RAG and Memory Pipeline" width="100%"/>
</p>

### 2. [Türkiye Guide & Residency Twin (`v1.5.0`)](bots/turkiye-guide-bot/README.md)
An intelligent companion for tourists, international students, relocation desks, hotels, and clinics across **Türkiye**. Features live **OpenStreetMap / Overpass / OSRM** discovery and turn-by-turn routing (exchange offices, police, hospitals, pharmacies, banks, notaries), step-by-step `İkamet İzni` and healthcare guides, mixed-language typo resilience, proactive human-in-the-loop follow-up questions, optional self-hosted offline server **RNN-T ASR**, and built-in **configurable message quotas (`10` free default / `70` messages on `$9/mo` Stripe plan)**.

### 3. [ZairYar — Iraq Travel & Pilgrimage Guide (`v1.4.0`)](bots/zairyar-iraq-guide/README.md)
A dignified, formal, emoji-free, and strictly non-political multilingual assistant tailored for **travel, sightseeing, heritage, and pilgrimage journeys across Iraq**. Provides offline-ready Haversine navigation plus live **OpenStreetMap / OSRM** routing and clickable pins, Iraq emergency guidance (`104` / `122` / `115`) and CoveChat SOS steps (always free), official desk contact cards, optional self-hosted offline server **RNN-T ASR**, private health/travel memory, and built-in **configurable message quotas (`10` free default / `70` messages on `$9/mo` Stripe plan)**.

---

## Quick Installation in Cove

1. Sign in to your Cove web client as the **Server Owner** *(Cove restricts WebAssembly code packages to the Server Owner for security)*.
2. Open **Settings > Server admin > Settings** and verify under **Uploaded bots** that:
   - **Uploaded bots enabled** is switched **On**.
   - **Allow uploaded bots with code** is switched **On**.
3. Open **Settings > Server admin > Uploaded bots** and click **Upload bot**.
4. Select any `.covebot` package from [`bots/`](bots/) above.
5. Review the requested permissions, configure your API keys / persona / optional quota and Stripe settings, confirm with your owner password, and click **Install**.

*(For Türkiye Guide and ZairYar, the default `stripe_payment_url` is a Stripe test-mode link—replace it with your live Stripe Payment Link before production use.)*

---

## Upcoming Enterprise & Client Demo Bots Roadmap

This marketplace repository hosts modular, domain-tailored AI bot packages covering real institutional and enterprise workflows inside Cove:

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
