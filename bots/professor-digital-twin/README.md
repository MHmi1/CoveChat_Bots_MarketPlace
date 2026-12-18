# Professor Digital Twin (`.covebot`)

<p align="left">
  <img src="avatar.png" alt="Professor Digital Twin Avatar" width="96" height="96"/>
</p>

- **Package File:** [`professor-digital-twin.covebot`](professor-digital-twin.covebot) (`1.31 MB`)
- **Package ID:** `dev.covechat.digitaltwin.professor`
- **Version:** `1.0.0`
- **Runtime:** Sandboxed WebAssembly (`WASI Preview 1` reactor via `wazero` · `cove_v1` Host ABI)
- **Minimum Cove Server:** `0.12.0+`
- **External Infrastructure Required:** None (0 external servers, 0 external databases)

---

## What It Does

**Professor Digital Twin** enables universities, instructors, and training organizations to deploy an interactive, multilingual Digital Twin of a professor directly inside **Cove**. Instructors configure their persona, teaching style, course policies, and lecture materials—and students receive accurate, cited, 24/7 academic explanations in their own language without institutional chat data ever leaving the organization's Cove server.

<p align="center">
  <img src="../../docs/images/02_professor_digital_twin_pipeline.png" alt="Professor Digital Twin Pipeline" width="100%"/>
</p>

---

## Supported Features

### 1. Grounded Academic Q&A & Citation Engine
- **Two Grounding Modes:**
  - **Strict Lecture-Notes-Only Mode (`strict_kb_only = true`):** Answers exclusively from indexed course materials and syllabi; politely declines out-of-scope or unrelated questions.
  - **Course-First Grounded Mode (`strict_kb_only = false`):** Prioritizes indexed lecture notes with explicit citations and transparently labels any broader academic clarifications.
- **Localized Source Citations:** Automatically formats inline references in the student's language (e.g., `(Source: lecture06.html, Section 3)`, `(Kaynak: lecture06.html, Bölüm 3)`).
- **Four Pedagogical Teaching Styles:**
  - `academic_formal` — Rigorous, structured, scholarly register.
  - `mentoring_warm` — Encouraging explanations with intuitive analogies.
  - `socratic` — Step-by-step hints and comprehension checkpoints instead of handing out raw homework answers.
  - `concise_expert` — Crisp definitions, formulas, and bullet-point summaries.
- **Multilingual Auto-Detection:** Seamlessly responds in **English, Turkish, Persian, Arabic, Russian**, and additional languages while preserving accurate technical terminology and LaTeX notation.

### 2. In-Sandbox Hybrid Retrieval (`< 3 ms` CPU)
- **Okapi BM25 Lexical Scoring** (`k1 = 1.5, b = 0.75`) with exact technical-phrase boosting.
- **256-Dimensional Character 3/4-Gram Cosine Vector Search** for morphological and cross-inflection matching across Turkish, Persian, Arabic, and English.
- **Reciprocal Rank Fusion (`RRF`, `k = 60`)** combining lexical and character-vector rankings to select the top-6 course passages per turn.
- **Sharded Cove KV Storage (`10 MB` quota):** Automatically packs semantic chunks (~920 chars with 130-char overlap and heading/page/sheet tracking) into `<= 46 KB` JSON shards inside Cove's native persistent KV store.

### 3. Multi-Format Document Ingestion & Student File Analysis
| Format | Ingestion / Analysis Engine | Preserved Metadata |
| :--- | :--- | :--- |
| **Word (`.docx`)** | Native Pure-Go XML parser inside Wasm (`word/document.xml`) | Headings, paragraphs, Markdown tables |
| **Excel (`.xlsx`)** | Native Pure-Go XML parser inside Wasm (`sharedStrings` + worksheets) | `[Sheet: Name]` markers & Markdown tables |
| **PDF (`.pdf`)** | Gemini Multimodal inline extraction + pure-Go PDF stream fallback | `[Page N]` markers, formulas, structured Markdown |
| **Images (`.png`, `.jpg`, `.webp`)** | Gemini Multimodal vision extraction | `[Slide 1]` equations, diagrams, slide text |
| **Markdown / HTML / Text / arXiv / Google Docs** | Built-in semantic cleaner & URL normalizer | Headings, sections, formulas |

### 4. Multi-Course Cloning & Sub-Bot Support
- **Per-Channel Personas (`/set_persona`):** A single installed package can act as *Prof. A (Artificial Intelligence)* in `#cs221-ai` and *Prof. B (Operating Systems)* in `#cs305-os`, each with its own prompt, tone, strictness policy, and isolated channel knowledge base.
- **Sub-Bot Account Spawning (`/spawn_twin`):** Instructors can optionally create dedicated Cove sub-bot identities (`via @prof_twin`) when `bots.max_sub_bots_per_bot > 0`.

### 5. Persistent Student Learning Memory & Privacy Controls
- **Sliding-Window Context:** Retains the last 6 conversation turns per student per channel for coherent multi-turn tutoring.
- **Asynchronous Structured JSON Memory:** Schedules a 2-second Cove timer (`SetTimer`) after each reply to update a compact JSON profile (`student_profile`, `learning_preferences`, `topics_discussed`, `open_questions`, `relevant_context`) in an independent execution budget—never slowing down live chat responses.
- **Student Privacy Control:** Students can inspect their saved learning memory anytime via `/memory` or erase both history and memory instantly via `/reset_memory`.

### 6. Resilience & Sandbox Safety
- **Automatic Gemini Model Failover:** Automatically falls back across fast Gemini models (`primary` → `gemini-flash-latest` → `gemini-flash-lite-latest`) within an 8-second wall-clock budget so transient API spikes never trigger Cove's timeout or crash circuit breaker.
- **Markdown-Safe Message Chunking:** Splits long explanations cleanly under Cove's 4,000-character per-message limit.

---

## Permissions Requested

| Category | Approved Scope |
| :--- | :--- |
| **Events** | `messages`, `mentions`, `commands`, `member_join`, `schedule` |
| **Actions** | `send_message`, `edit_own_messages`, `react`, `manage_pins`, `create_sub_bots` |
| **Network (HTTPS Port 443 Only)** | `generativelanguage.googleapis.com`, `raw.githubusercontent.com`, `gist.githubusercontent.com`, `arxiv.org`, `export.arxiv.org`, `docs.google.com`, `drive.google.com`, `huggingface.co` |
| **Persistent KV Storage** | Up to `10,240 KB` (`10 MB`) |
| **Resource Limits (Requested)** | `call_ms: 30000`, `memory_mb: 64`, `calls_per_minute: 240`, `cpu_sec_per_minute: 25`, `http_per_minute: 120` |

---

## Admin Settings Form (12 Configurable Fields)

| Setting Key | Type | Description |
| :--- | :--- | :--- |
| `gemini_api_key` | `string` *(secret)* | **Required.** Google AI Studio API Key (sealed with `AES-256-GCM`, never shown again). |
| `gemini_model` | `select` | Primary Gemini model (`gemini-flash-latest`, `gemini-flash-lite-latest`, `gemini-2.5-flash`, `gemini-2.5-pro`). |
| `professor_name` | `string` | **Required.** Professor's display name & academic title. |
| `academic_title` | `string` | Faculty role & department (e.g., *Associate Professor — Computer Engineering*). |
| `course_name` | `string` | Default course name & code (e.g., *CS221 — Introduction to Artificial Intelligence*). |
| `teaching_tone` | `select` | `academic_formal`, `mentoring_warm`, `socratic`, or `concise_expert`. |
| `response_language` | `select` | `auto` (match user language) or pinned (`fa`, `tr`, `en`, `ar`, `ru`). |
| `strict_kb_only` | `bool` | Enforce Strict Lecture-Notes-Only grounding (`true`/`false`). |
| `trigger_mode` | `select` | `all` (DMs & dedicated course channels) or `mentions` (`@mention`, replies, `/ask` only). |
| `instructor_usernames` | `string` | Optional comma-separated Cove usernames authorized to manage notes & personas in chat. |
| `custom_instructions` | `text` *(8,000 chars)* | Professor's custom persona prompt, grading weights, office hours, and exam rules. |
| `seed_course_notes` | `text` *(16,000 chars)* | Initial syllabus or lecture notes automatically chunked and indexed upon install/update. |

---

## Slash Commands Reference (13 Commands)

### Student Commands
- `/ask "<question>"` — Ask the Professor Digital Twin a question in any language.
- `/quiz "<optional topic>"` — Generate a practice exam question or Socratic comprehension checkpoint from course materials.
- `/analyze_url "<https-url> | <question>"` — Analyze a student/course file (`PDF`, `DOCX`, `XLSX`, `PNG/JPG`, `Markdown`, code) from an allowed HTTPS host.
- `/syllabus` — Display the active Professor Twin profile, course policies, and all indexed lecture documents with chunk counts.
- `/memory` — Inspect your personal structured learning memory for the current course.
- `/reset_memory` — Permanently clear your chat history and learning memory in this channel.
- `/guide` — Show the complete student and instructor command reference.

### Instructor Commands
- `/add_note "<Title> :: <Lecture content>"` — Add and immediately index lecture notes, formulas, or announcements directly from chat.
- `/import_url "<https-url> | <Optional Title>"` — Download, parse, chunk, and index a course file (`PDF`, `.docx`, `.xlsx`, image, Markdown, HTML, arXiv, Google Docs/Sheets).
- `/del_doc <doc_id | all>` — Remove an indexed document from the channel's knowledge base.
- `/set_persona "name=... | title=... | course=... | tone=... | strict=true/false | prompt=..."` — Configure an independent Professor Digital Twin for the current channel (or `/set_persona reset`).
- `/mode <all | mentions>` — Switch the current channel between answering all messages or only `@mentions`, replies, and `/ask`.
- `/spawn_twin "<username> | <Description>"` — Create a dedicated Cove sub-bot account (`via @prof_twin`).
