# Türkiye Guide & Residency Twin (`.covebot`)

<p align="left">
  <img src="avatar.png" alt="Türkiye Guide & Residency Twin Avatar" width="96" height="96"/>
</p>

- **Package File:** [`turkiye-guide-bot.covebot`](turkiye-guide-bot.covebot) (`1.46 MB`)
- **Package ID:** `dev.covechat.turkiye.guide`
- **Version:** `1.5.0`
- **Runtime:** Sandboxed WebAssembly (`WASI Preview 1` reactor via `wazero` · `cove_v1` Host ABI)
- **Minimum Cove Server:** `0.13.2+`
- **External Infrastructure Required:** None for core offline mode (optional LLM API keys, OpenStreetMap live lookups, Stripe API verification, and self-hosted ASR gateway)

---

## Why Choose Türkiye Guide & Residency Twin?

Relocating, studying, traveling, or navigating daily life in **Türkiye** involves dozens of fragmented portals, language barriers, and rapidly changing local logistics. **Türkiye Guide & Residency Twin** brings everything into one intelligent, multilingual Cove assistant designed for **tourists, international students, relocation desks, universities, hotels, and healthcare concierges**—keeping institutional chats securely inside your own Cove server.

Unlike fragile keyword bots, it combines an **LLM-first intent & keyword extraction planner**, **live OpenStreetMap/Overpass/OSRM mapping and turn-by-turn routing**, **proactive human-in-the-loop follow-up questions**, **offline-ready residency & hospital guides**, **server-side RNN-T audio transcription support**, and **built-in per-account monetization with Stripe**.

<p align="center">
  <img src="../../docs/images/01_cove_bot_sandbox_architecture.png" alt="Cove Zero-Server Sandboxed WebAssembly Bot Architecture" width="100%"/>
</p>

---

## Core Features

### 1. Live Discovery, Routing & Interactive Map Pins
- **Find Any Service Anywhere in Türkiye (`/find`):** Real-time **OpenStreetMap + Overpass** lookups for currency exchanges (`döviz`), police stations, hospitals, clinics, pharmacies (`nöbetçi eczane`), banks, notaries, embassies, and more—returning distances, compass bearings, hours, phones (when listed), and clickable map pins directly in chat.
- **Origin-to-Destination Routing (`/route`):** Live **OSRM** road and walking routes between any two places across Türkiye—or directly from a user's shared GPS location—complete with distance, estimated duration, key road turns, and origin/destination pins.
- **Nearest Curated Landmarks & Hospitals (`/nearby` & `message.location`):** Offline Haversine distance computation over verified coordinates across Istanbul, Ankara, Cappadocia, Antalya, İzmir/Ephesus, Pamukkale, Bursa, and Trabzon.
- **Approximate Reverse Geocoding:** When a user shares a location pin and asks which street or neighborhood they are in, the bot queries **Nominatim** and clearly notes that GPS results are approximate (recommending official lease / `e-Devlet` / `Nüfus` records for legal address registration).
- **Live-Location Privacy:** Only the initial coordinate shared to the chat is read by the bot; continuous live tracking stays strictly between human recipients.

### 2. Robust Multilingual Understanding & Human-in-the-Loop Guidance
- **Mixed-Script & Typo Resilience:** Accurately interprets real-world messages that mix Persian, Turkish, Arabic, Russian, or English terms in one sentence (e.g., ASCII-typed neighborhood names inside non-Latin questions) and always replies in the user's **primary question language**.
- **LLM Intent & Entity Extraction Planner:** Extracts canonical search keywords, urgency level, service types, origin/destination hints, and missing details before querying live map tools or the hybrid knowledge base.
- **Proactive Human-in-the-Loop (HITL) Follow-Ups:** Closes non-emergency answers with crisp, context-aware follow-up questions (e.g., public vs. private hospital preference, insurance type, walking vs. transit, nationality/permit expiry for `İkamet İzni`) so users get tailored answers immediately on the next turn.
- **Honest Transient Error Handling:** Never falsely claims to be offline when an online LLM experiences a temporary slowdown or outage; transparently serves verified local/map data with a polite notice.

### 3. Residency Permit (`İkamet İzni`), Healthcare & Emergency Orientation
- **Step-by-Step `İkamet İzni` Guide (`/ikamet`):** Covers Short-Term Tourist (`Kısa Dönem`), Student (`Öğrenci`), required documents, SGK/GSS vs. private health insurance, and pre-appointment checklists—always paired with official verification reminders (`e-ikamet.goc.gov.tr`, `goc.gov.tr`, `YİMER 157`).
- **Healthcare & Hospital Orientation (`/hospitals`):** City-level hospital listings with map pins, `MHRS 182` appointment hotline, `SABİM 184` health information line, `e-Nabız` overview, and `112` emergency access.
- **Native SOS Guidance (`/sos_guide`) — Always Free:** Explains CoveChat's built-in SOS flow, displays official emergency numbers (`112`, `157`, `182`, `184`), drops the nearest medical pin (when location is shared), and shares registered medical desk contact cards.
- **Official Contact Cards (`/contacts` & `message.contact`):** Trusts only server-verified self contact cards (`self: true`) for profile updates and dispatches clickable Cove contact cards for tourism, medical, residency, and student desks without exposing private phone/email fields.

### 4. Multimodal File Analysis & Self-Hosted Offline Server ASR
- **Document & Image Analysis (`/analyze_url`):** Inspects leases, insurance PDFs, official letters, signs, Word (`.docx`), Excel (`.xlsx`), Markdown, or photos hosted on allowed HTTPS domains.
- **Offline Server-Side Voice Processing (`/voice`):** Integrates cleanly with a self-hosted HTTPS **RNN-T offline ASR service** (supporting Persian, Arabic, Turkish, and English large server models). When audio files are `<= 25 MB`, raw audio can be forwarded alongside the transcript to the LLM for richer contextual understanding.

### 5. Persistent Relocation & Health Memory
- Tracks user-shared details (preferred language, age, nationality, target city, university, residency goal, last GPS pin, and optional health/medication notes) via deterministic offline extraction plus asynchronous LLM JSON updates.
- Full user transparency and control via **`/memory`** (inspect) and **`/reset_memory`** (erase profile, health, location, and conversation history).

### 6. Built-In Per-Account Quota & Monthly Stripe Subscription (`$9/mo`)
- **Configurable Free Tier (Default: `10` Messages):** Each user account receives a configurable free message allowance independently inside this bot (`free_message_limit`, default `10`).
- **Monthly Pro Upgrade (`$9/month` → `70` Messages / 30 Days):** Once the free limit is reached, the bot displays a localized paywall message with your configured **Stripe Payment Link** (`stripe_payment_url`, automatically appending `client_reference_id=<user_id>`).
- **Real Payment Verification + Anti-Bypass Security:**
  - **`/verify_payment <cs_id>`:** Verifies Stripe Checkout Sessions directly against `https://api.stripe.com/v1/checkout/sessions/{cs_id}` when an optional read-only `stripe_secret_key` (`rk_...`) is configured—checking `payment_status=paid`, `status=complete`, `currency=usd`, minimum `$9.00` (`900` cents), account match, and replay lock (`sused:<hash>`).
  - **`/grant_plan` Operator Control:** Secure manual activation/revocation fallback. Refuses execution if `admin_usernames` is blank (zero self-grant loophole).
  - **Quota Isolation:** Stored separately from user profile memory—running **`/reset_memory` never resets message quotas**.
  - **Safety First:** `/sos_guide`, emergency queries (`SOS`, `112`), `/plan`, `/verify_payment`, `/guide`, `/contacts`, `/places`, `/memory`, location pins, and contact cards **always remain free**.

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
| `free_message_limit` | `number` | Free messages per account before paywall (default: **`10`**). |
| `paid_monthly_limit` | `number` | Messages unlocked for 30 days on `$9/mo` Stripe plan (default: **`70`**). |
| `stripe_payment_url` | `string` | Stripe Payment Link shown at paywall (default uses Stripe test mode — swap for live in production). |
| `stripe_secret_key` | `string` *(secret)* | Optional read-only Stripe key (`rk_...`) for automatic `/verify_payment <cs_id>`. Stored sealed. |
| `gemini_api_key` | `string` *(secret)* | Optional Google AI Studio API Key. Leave blank for local guides + live OSM. Stored sealed. |
| `gemini_model` | `select` | `gemini-flash-latest` (recommended), `gemini-flash-lite-latest`, `gemini-2.5-flash`, `gemini-2.5-pro`. |
| `openai_base_url` | `string` | Optional OpenAI-compatible HTTPS chat-completions endpoint (model defaults to `gpt-4o-mini`). |
| `openai_api_key` | `string` *(secret)* | Optional key for the OpenAI-compatible endpoint. Stored sealed. |
| `offline_only` | `bool` | `false`. Enable to block all external LLM and OSM calls. |
| `guide_name` | `string` | **Required.** Display identity (default: `Türkiye Guide & Residency Twin`). |
| `organization_name` | `string` | Concierge, hotel, university, or relocation desk name. |
| `default_city` | `string` | Primary coverage focus (default: `Istanbul & Major Cities across Türkiye`). |
| `response_language` | `select` | `auto` (match user language) or pinned (`en`, `tr`, `fa`, `ar`, `ru`). |
| `trigger_mode` | `select` | `all` (DMs & dedicated channels) or `mentions` (busy group chats). |
| `admin_usernames` | `string` | Comma-separated Cove usernames exempt from quota and authorized for `/grant_plan` and admin commands. |
| `emergency_contacts_json` | `text` | Optional JSON array of official Cove desk accounts for `/contacts`. |
| `custom_instructions` | `text` | Custom desk hours, campus policies, or concierge guidelines. |
| `initial_notes` | `text` | Auto-indexed advisories, hotel FAQs, or policy updates (`<= 16,000` chars). |
| `asr_service_url` | `string` | Optional HTTPS URL of a self-hosted offline server ASR gateway. |
| `asr_api_key` | `string` *(secret)* | Optional Bearer token for the ASR gateway. Stored sealed. |

---

## Slash Commands Reference (`25/25` Commands)

### Visitor & Newcomer Commands
- `/ask "<question>"` — Multilingual Q&A on sightseeing, healthcare, daily life, and residency in Türkiye.
- `/nearby [filter]` — Nearest POIs (`landmark`, `museum`, `medical`, `airport`, `nature`) to your last shared pin.
- `/route "<Destination OR Origin to Destination>"` — Live OSRM road/walking routing with clickable map pins.
- `/find "<service | area>"` — Live OSM search for exchange offices, police, hospitals, pharmacies, banks, notaries, and more.
- `/ikamet [tourist | student | docs | insurance | checklist]` — Step-by-step residence permit guide with official verification links.
- `/hospitals [city]` — Major hospitals, `MHRS 182`, `SABİM 184`, and `112` orientation with city pins.
- `/contacts [category]` — Official Cove desk contact cards (`tourism`, `medical`, `residency`, `student`, `transfer`).
- `/sos_guide` — CoveChat SOS instructions, `112`/`157`/`182`/`184`, and nearest hospital pin (**always free**).
- `/places` — List built-in POIs, custom spots, and indexed guides.
- `/analyze_url "<HTTPS URL | question>"` — Analyze a lease, insurance PDF, sign, letter, or photo.
- `/voice "<HTTPS audio URL [| lang | question]>"` — Transcribe via self-hosted offline server ASR (default: `tr`) and respond.
- `/plan` *(alias: `/quota`)* — Check remaining free/paid messages and view the `$9/mo` Stripe upgrade link (**always free**).
- `/verify_payment <cs_id>` — Verify a completed Stripe Checkout Session to unlock `70` monthly messages (**always free**).
- `/memory` / `/reset_memory` — Inspect or wipe saved personal, residency, health, location, and chat memory (**never resets quota**).
- `/guide` — Show the complete localized command guide (**always free**).

### Operator / Admin Commands
- `/grant_plan "@username [limit] [days]"` *(or `/grant_plan revoke @username`)* — Activate or revoke a user's monthly plan (requires `admin_usernames`).
- `/add_poi "Name | lat | lng | category | summary | address"` — Register a custom venue, clinic, or desk pin.
- `/add_contact "category | user_id | title | note"` — Register an official Cove desk contact card.
- `/add_note "Title :: Content"` — Add and immediately index local advisories or policy updates.
- `/import_url "HTTPS URL | Optional Title"` — Import and index an external PDF, DOCX, XLSX, Image, or Markdown guide.
- `/del_doc <id | all>` — Remove an indexed document, custom POI, or official contact.
- `/set_persona "name=... | org=... | city=... | lang=... | strict=true/false | mode=all/mentions | prompt=..."` — Override bot identity and policies per channel (or `reset`).
- `/mode <all | mentions>` — Switch channel reply trigger mode.
- `/spawn_guide "subbot_username | Description"` — Spawn a dedicated sub-bot for a city, university, or language desk.

---

## Quick Installation

1. Sign in to your Cove (`0.13.2+`) server as the **Server Owner**.
2. Enable **Uploaded bots enabled** and **Allow uploaded bots with code** under **Settings > Server admin > Settings**.
3. Open **Settings > Server admin > Uploaded bots** → **Upload bot**, and select [`turkiye-guide-bot.covebot`](turkiye-guide-bot.covebot).
4. Review permissions, configure quota limits (`free_message_limit` / `paid_monthly_limit`), `admin_usernames`, your live Stripe Payment Link, and optional Gemini/OpenAI keys.
5. Confirm with your owner password and click **Install**.
