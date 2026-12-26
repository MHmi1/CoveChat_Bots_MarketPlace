# ZairYar — Iraq Travel & Pilgrimage Guide (`.covebot`)

<p align="left">
  <img src="avatar.png" alt="ZairYar Iraq Travel & Pilgrimage Guide Avatar" width="96" height="96"/>
</p>

- **Package File:** [`zairyar-pilgrim-guide.covebot`](zairyar-pilgrim-guide.covebot) (`1.41 MB`)
- **Package ID:** `dev.covechat.zairyar.pilgrim`
- **Version:** `1.4.0`
- **Runtime:** Sandboxed WebAssembly (`WASI Preview 1` reactor via `wazero` · `cove_v1` Host ABI)
- **Minimum Cove Server:** `0.13.2+`
- **External Infrastructure Required:** None for core offline mode (optional LLM API keys, OpenStreetMap live lookups, Stripe API verification, and self-hosted ASR gateway)

---

## Why Choose ZairYar?

**ZairYar** is a formal, respectful, multilingual travel and pilgrimage assistant crafted specifically for **cultural, historical, sightseeing, and pilgrimage journeys across Iraq**. Designed to run natively inside a self-hosted **Cove** server—even on low-bandwidth or intermittent connections—it helps travelers, tour coordinators, and service teams stay oriented around major heritage sites, shrines, medical centers, routes, and official assistance desks.

Every interaction maintains a **strictly formal, courteous, emoji-free, and non-political tone**, automatically matching the traveler's language (**Persian, Arabic, Turkish, Urdu, and English**).

<p align="center">
  <img src="../../docs/images/01_cove_bot_sandbox_architecture.png" alt="Cove Zero-Server Sandboxed WebAssembly Bot Architecture" width="100%"/>
</p>

---

## Core Features

### 1. Iraq-Focused Mapping, Heritage Sites & Offline-Ready Navigation
- **Location Sharing (`message.location`) & Clickable Map Pins:** Accepts GPS pins and returns nearest verified shrines, historical landmarks, medical centers, rest stops, and border hubs using fast **offline Haversine** distance and compass bearings—dropping clickable **OpenStreetMap** pins directly inside CoveChat.
- **Origin-to-Destination Routing (`/route` & Natural Queries):** Supports live **OSRM** routing across Iraqi cities and landmarks (with automatic offline Haversine fallback when disconnected), plus approximate **Nominatim** reverse geocoding for shared coordinates.
- **Nearby Filter Search (`/nearby`):** Filter closest points by category (`shrine`, `historic`, `medical`, `route`, `border`, `mokeb`).
- **Extensible Site & Advisory Catalog (`/places`, `/add_poi`, `/add_note`):** Operators can add custom hospitality desks, clinics, hotels, meeting points, or updated route advisories live inside chat.
- **Live-Location Privacy:** Only the initial shared coordinate is read by the bot; continuous live movement stays strictly between human recipients.

### 2. Formal Multilingual Intelligence & Human-in-the-Loop Guidance
- **Mixed-Script & Language-Lock Accuracy:** Reliably detects the traveler's true primary language even when Latin city names or transliterated terms are mixed inside Persian or Arabic sentences—always responding in that exact language.
- **LLM Intent & Entity Extraction Planner:** Extracts route endpoints, service categories, landmark markers, urgency level, and missing trip details before calling map tools or searching the hybrid knowledge base.
- **Formal Human-in-the-Loop Follow-Ups:** Ends non-emergency answers with concise, polite clarifying questions (such as walking vs. vehicle transport, elderly/wheelchair accessibility needs, or exact district) so travelers receive more accurate guidance on the next message.
- **Strictly Non-Political Policy:** Built-in deterministic guardrails politely and formally decline political discussions in both online and offline modes, keeping focus exclusively on safe travel, cultural respect, heritage, and practical assistance.
- **Honest Transient Error Handling:** If an online LLM experiences a brief outage, ZairYar clearly notes the temporary issue and serves verified local data without falsely claiming to be offline.

### 3. Official Assistance Desks, Safety & Emergency Guidance
- **Native SOS Guidance (`/sos_guide`) — Always Free:** Explains CoveChat's built-in SOS button (`Settings -> Safety -> Send SOS`), provides Iraq's official emergency numbers (**Police `104`**, **Ambulance `122`**, **Fire / Civil Defense `115`**), drops the nearest medical pin (when location is shared), and shares registered medical desk contact cards.
- **Verified Contact Cards (`/contacts` & `message.contact`):** Trusts only server-verified self contact cards (`self: true`) for coordination profiles and shares official Cove desk contact cards (`medical`, `lost`, `caravan`, `mokeb`, `security`) without exposing personal phone numbers or emails.

### 4. Multimodal Document Analysis & Self-Hosted Offline Server ASR
- **File & Image Analysis (`/analyze_url`):** Reviews prescriptions, street signs, maps, PDFs, Word (`.docx`), Excel (`.xlsx`), and photos via allowed HTTPS URLs.
- **Offline Server-Side Voice Processing (`/voice`):** Connects to a self-hosted HTTPS **RNN-T offline ASR gateway** (supporting Persian, Arabic/Gulf, Turkish, and English server models). When audio files are `<= 25 MB`, raw audio can be sent alongside the transcript to the LLM for richer decision-making.

### 5. Private Health & Travel Memory
- Remembers helpful traveler-provided details—such as age, home city, companions, travel group, medical conditions, medications, allergies, and last shared location—via offline deterministic extraction and async LLM JSON updates.
- Full traveler control with **`/memory`** (review saved notes) and **`/reset_memory`** (erase personal, medical, location, and chat history).

### 6. Built-In Per-Account Quota & Monthly Stripe Subscription (`$9/mo`)
- **Configurable Free Tier (Default: `10` Messages):** Each account receives a configurable free message allowance independently inside ZairYar (`free_message_limit`, default `10`).
- **Monthly Plan (`$9/month` → `70` Messages / 30 Days):** Once the free tier is reached, ZairYar displays a formal, localized paywall message containing your **Stripe Payment Link** (`stripe_payment_url`, automatically appending `client_reference_id=<user_id>`).
- **Verified Activation & Anti-Bypass Design:**
  - **`/verify_payment <cs_id>`:** Checks Stripe Checkout Sessions against `https://api.stripe.com/v1/checkout/sessions/{cs_id}` when a read-only `stripe_secret_key` (`rk_...`) is configured—validating `payment_status=paid`, `status=complete`, `currency=usd`, minimum `$9.00` (`900` cents), account ownership, and replay protection (`sused:<hash>`).
  - **`/grant_plan` Operator Control:** Manual activation/revocation fallback that strictly requires `admin_usernames` to be configured (prevents self-granting).
  - **Isolated Quota Storage:** Stored independently from user memory, so **`/reset_memory` never resets message limits**.
  - **Emergency Exemption:** `/sos_guide`, urgent emergency messages (`SOS`, `104`, `122`, `115`), `/plan`, `/verify_payment`, `/guide`, `/contacts`, `/places`, `/memory`, location shares, and contact cards **always remain free**.

---

## Permissions Requested

| Category | Approved Scope |
| :--- | :--- |
| **Events** | `messages`, `mentions`, `commands`, `member_join`, `schedule` |
| **Actions** | `send_message`, `edit_own_messages`, `react`, `manage_pins`, `create_sub_bots` |
| **Network (HTTPS Port 443 Only — `10/10`)** | `generativelanguage.googleapis.com`, `api.openai.com`, `openrouter.ai`, `raw.githubusercontent.com`, `docs.google.com`, `drive.google.com`, `nominatim.openstreetmap.org`, `overpass-api.de`, `router.project-osrm.org`, `api.stripe.com` |
| **Persistent KV Storage** | Up to `15,360 KB` (`15 MB`) |
| **Resource Limits (Requested)** | `call_ms: 30000`, `memory_mb: 64`, `calls_per_minute: 300`, `cpu_sec_per_minute: 30`, `http_per_minute: 120` |

> **Deployment Note:** All `10/10` network allow-list slots are in use. If you connect a self-hosted `cove-asr-service` on a custom HTTPS domain, replace one unused optional host (such as `openrouter.ai` or `drive.google.com`) in `manifest.json` before repackaging. Likewise, replace the default **test-mode** Stripe Payment Link (`buy.stripe.com/test_...`) with your live Stripe Payment Link before production launch.

---

## Admin Settings Form (`20/20` Configurable Fields)

| Setting Key | Type | Default / Notes |
| :--- | :--- | :--- |
| `free_message_limit` | `number` | Free messages per account before paywall (default: **`10`**; SOS stays free). |
| `paid_monthly_limit` | `number` | Messages unlocked for 30 days after `$9/mo` Stripe payment (default: **`70`**). |
| `stripe_payment_url` | `string` | Stripe Payment Link shown at paywall (default uses Stripe test mode — swap for live in production). |
| `stripe_secret_key` | `string` *(secret)* | Optional read-only Stripe key (`rk_...`) for automatic `/verify_payment <cs_id>`. Stored sealed. |
| `gemini_api_key` | `string` *(secret)* | Optional Google AI Studio API Key. Leave blank for 100% offline local mode. Stored sealed. |
| `gemini_model` | `select` | `gemini-flash-latest` (recommended), `gemini-flash-lite-latest`, `gemini-2.5-flash`, `gemini-2.5-pro`. |
| `openai_base_url` | `string` | Optional OpenAI-compatible HTTPS chat-completions endpoint (model defaults to `gpt-4o-mini`). |
| `openai_api_key` | `string` *(secret)* | Optional key for the OpenAI-compatible endpoint. Stored sealed. |
| `offline_only` | `bool` | `false`. Enable to make zero external LLM or OSM requests. |
| `guide_name` | `string` | **Required.** Assistant display identity (default: `ZairYar`). |
| `organization_name` | `string` | Operating travel desk, tour group, or hospitality team name. |
| `default_corridor` | `string` | Primary travel corridor or coverage cities across Iraq. |
| `response_language` | `select` | `auto` (match traveler language) or pinned (`fa`, `ar`, `tr`, `ur`, `en`). |
| `trigger_mode` | `select` | `all` (DMs & dedicated guidance channels) or `mentions` (busy group chats). |
| `admin_usernames` | `string` | Comma-separated Cove usernames exempt from quota and required for `/grant_plan` and admin commands. |
| `emergency_contacts_json` | `text` | Optional JSON list of official Cove desk accounts for `/contacts`. |
| `custom_instructions` | `text` | Custom operational hours, meeting points, or local notices (formal non-political rules always apply). |
| `initial_notes` | `text` | Auto-indexed route advisories and hospitality updates (`<= 16,000` chars). |
| `asr_service_url` | `string` | Optional HTTPS URL of a self-hosted offline server ASR gateway. |
| `asr_api_key` | `string` *(secret)* | Optional Bearer token for the ASR gateway. Stored sealed. |

---

## Slash Commands Reference (`22/25` Commands)

### Traveler Commands
- `/ask "<question>"` — Formal multilingual guidance on Iraqi shrines, historical landmarks, routes, and safety.
- `/nearby [filter]` — Closest locations (`shrine`, `historic`, `medical`, `route`, `border`, `mokeb`) to your shared pin.
- `/route "<destination>"` — Distance, compass direction, and OpenStreetMap pin to a destination.
- `/contacts [category]` — Official Cove desk contact cards (`medical`, `lost`, `caravan`, `mokeb`, `security`).
- `/sos_guide` — CoveChat SOS instructions, Iraq emergency numbers (`104` / `122` / `115`), and nearest medical pin (**always free**).
- `/places` — Browse built-in Iraqi landmarks, custom spots, and indexed guides.
- `/analyze_url "<HTTPS URL | question>"` — Analyze a prescription, sign, map, PDF, DOCX, or XLSX.
- `/voice "<HTTPS audio URL [| lang | question]>"` — Transcribe via offline server ASR (default: `fa`) and respond.
- `/plan` *(alias: `/quota`)* — Check remaining free/paid messages and view the `$9/mo` Stripe upgrade link (**always free**).
- `/verify_payment <cs_id>` — Verify a completed Stripe Checkout Session to unlock `70` monthly messages (**always free**).
- `/memory` / `/reset_memory` — Review or clear saved personal, medical, location, and chat memory (**never resets quota**).
- `/guide` — Display the complete formal command guide (**always free**).

### Operator / Admin Commands
- `/grant_plan "@username [limit] [days]"` *(or `/grant_plan revoke @username`)* — Activate or revoke a traveler's monthly plan (requires `admin_usernames`).
- `/add_poi "Name | lat | lng | category | notes | address"` — Add a custom rest station, clinic, hotel, or meeting point.
- `/add_contact "category | user_id | title | note"` — Register an official Cove desk contact card.
- `/add_note "Title :: Content"` — Add and immediately index travel advisories or desk notices.
- `/import_url "HTTPS URL | Optional Title"` — Import and index an external PDF, DOCX, XLSX, Image, or Markdown guide.
- `/del_doc <id | all>` — Remove an indexed document, custom POI, or official contact.
- `/set_persona "name=... | org=... | corridor=... | lang=... | strict=true/false | mode=all/mentions | prompt=..."` — Customize ZairYar per channel (or `reset`).
- `/mode <all | mentions>` — Switch channel reply trigger mode.
- `/spawn_guide "subbot_username | Description"` — Spawn a dedicated sub-bot for a specific travel group, desk, or language.

---

## Quick Installation

1. Sign in to your Cove (`0.13.2+`) server as the **Server Owner**.
2. Enable **Uploaded bots enabled** and **Allow uploaded bots with code** under **Settings > Server admin > Settings**.
3. Open **Settings > Server admin > Uploaded bots** → **Upload bot**, and select [`zairyar-pilgrim-guide.covebot`](zairyar-pilgrim-guide.covebot).
4. Review permissions, configure quota limits (`free_message_limit` / `paid_monthly_limit`), `admin_usernames`, your live Stripe Payment Link, and optional Gemini/OpenAI keys.
5. Confirm with your owner password and click **Install**.
