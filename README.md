# Multimodal AI Executive Personal Assistant & Multi-Agent Orchestrator

A multimodal executive assistant built in **n8n** and accessible via Telegram—accepting text, voice notes, and images in Egyptian Arabic or English, resolving employee identities from a live Google Sheets directory, and delegating multi-step execution across specialized Gmail, Google Calendar, and Google Contacts sub-agents.

![n8n](https://img.shields.io/badge/n8n-34--Node%20Orchestrator-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT--5--mini%20%26%20Vision-412991?style=for-the-badge&logo=openai&logoColor=white)
![ElevenLabs](https://img.shields.io/badge/ElevenLabs-Speech--to--Text-111827?style=for-the-badge)
![Google Workspace](https://img.shields.io/badge/Google%20Workspace-Gmail%20%7C%20Calendar%20%7C%20Contacts-4285F4?style=for-the-badge&logo=google&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Shared%20Memory-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram-Multimodal%20Bot-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)

---

## Visual Workflow Preview

![Workflow Architecture](./assets/workflow-preview.png)

> **At a Glance (34 Nodes):** **Telegram Trigger (`text` / `voice` / `image`)** → **Modality Router (ElevenLabs STT / OpenAI High-Detail Vision)** → **Hierarchical Manager AI Agent + Employee Directory + Postgres Memory** → **3 Specialist Sub-Agents (Calendar Reservations, Contacts, Email Agent)** → **Plain-Text Egyptian Arabic Telegram Reply**

---

## Key Features & Use Case

- **Unified Text, Voice & Image Execution:** Converts informal Telegram messages, forwarded voice notes (via ElevenLabs `speechToText`), and screenshots/photos (via OpenAI Vision `detail: high`) into a standardized prompt handled by a single Manager orchestrator.
- **Zero-Friction Directory Identity Resolution:** Automatically resolves partial names, departments, and job titles (e.g., `"HR"`, `"Accountant"`) against a central Google Sheets `Employee Directory` before scheduling meetings or sending emails—eliminating unnecessary clarifying questions.
- **Hierarchical Multi-Agent Isolation:** Splits domain tools across three focused specialist agents (`Calendar Reservations`, `Contacts`, and `Email Agent`) orchestrated by a central `Manager` agent equipped with a `Think` tool, minimizing prompt bloat and tool-selection errors.
- **Shared Cross-Agent Memory:** Connects `Postgres Chat Memory` to the `Manager`, `Calendar Reservations`, and `Contacts` agents so multi-turn follow-ups preserve full entity context across workspace operations.

---

## How the Workflow Works

```mermaid
flowchart LR
    TG["Telegram Trigger"] --> CLS["Classify Telegram Message (JS)"]
    CLS --> MR{"Message Router (Switch)"}

    MR -->|text| MGR["Manager AI Agent (gpt-5-mini + Think + Employee Directory + Postgres Memory)"]
    MR -->|voice| GVF["Get Voice File (Telegram)"] --> STT["Transcribe Audio (ElevenLabs STT)"] --> PVP["Prepare Voice Prompt (JS)"] --> MGR
    MR -->|image| GIF["Get Image File (Telegram)"] --> VIS["Analyze Image (OpenAI Vision High Detail)"] --> PIP["Prepare Image Prompt (JS)"] --> MGR

    MGR -.->|Sub-Agent Tool| CAL["Calendar Reservations Agent (Search, Create, Update, Delete)"]
    MGR -.->|Sub-Agent Tool| CON["Contacts Agent (Create, Search, Update, Delete + Employee Directory)"]
    MGR -.->|Sub-Agent Tool| EML["Email Agent (Send, Delete, Mark Unread)"]

    MGR --> RR{"Response Router (Switch)"}
    RR --> REPLY["Send Text Reply (Telegram)"]
```

1. **Multimodal Ingestion & Classification:** `Telegram Trigger` captures incoming updates and passes them to a JavaScript classifier (`Classify Telegram...`) that identifies the payload modality (`text`, `voice`, or `image`) while extracting media file IDs and session metadata.
2. **Modality Pre-Processing (`Message Router`):**
   - **Text:** Flows directly into the `Manager` agent.
   - **Voice:** `Get Voice File` fetches the Telegram audio file, `Transcribe audio or video` calls ElevenLabs Speech-to-Text (`speechToText`), and `Prepare Voice Prompt` normalizes the transcript.
   - **Image:** `Get Image File` fetches the Telegram photo, `Analyze Image with OpenAI` runs OpenAI Vision (`detail: high`), and `Prepare Image Prompt` converts visual context into an actionable prompt.
3. **Manager Agent & Employee Directory Lookup:** The central `Manager` agent (`Main Agent AI` `gpt-5-mini`) evaluates the normalized request using `Postgres Chat Memory`, a `Think` tool, and the Google Sheets `Employee Directory` tool (`Get row(s) in sheet`) to resolve recipient names, roles, emails, and phone numbers.
4. **Specialized Sub-Agent Delegation:** The `Manager` routes domain actions to three autonomous sub-agents:
   - **`Calendar Reservations` (`Calendar_AI`):** Manages Google Calendar via `Create_Event`, `Update Event`, `delete event`, and `Cal_Search`.
   - **`Contacts` (`OpenAI Chat Model1`):** Performs Google Contacts `Create`, `Search`, `Update`, and `Delete` operations with fuzzy lookup against `Employee Directory`.
   - **`Email Agent` (`OpenAI Chat Model`):** Executes Gmail `send`, `Delete a message in...`, and `UnRead` actions.
5. **Concise Plain-Text Delivery:** After single or multi-step tool execution completes across sub-agents, `Manager` routes through `Response Router` and sends a concise, plain-text Egyptian Arabic confirmation via `Send Text Reply` on Telegram.

---

## Integrations & Tech Stack

| Component / Service | Role in Workflow | Authentication Type |
| :--- | :--- | :--- |
| **n8n** | 34-node hierarchical multi-agent workflow and modality router | Self-hosted / Cloud Instance |
| **Telegram Bot API** | Captures text/voice/image messages, downloads media files, and delivers replies | Bot Token |
| **OpenAI (`gpt-5-mini` & Vision)** | Powers Manager + 3 sub-agents and analyzes images (`detail: high`) | API Key |
| **ElevenLabs (`speechToText`)** | Transcribes Telegram voice notes into text prompts | API Key |
| **Google Sheets** | Authoritative `Employee Directory` for resolving names, titles, emails, and phones | Google OAuth2 |
| **Gmail API** | Sends, deletes, and marks emails unread via the `Email Agent` | Google OAuth2 |
| **Google Calendar API** | Searches, creates, updates, and deletes calendar events via `Calendar Reservations` | Google OAuth2 |
| **Google Contacts API** | Creates, searches, updates, and deletes contacts via the `Contacts` agent | Google OAuth2 |
| **PostgreSQL** | Persistent `Postgres Chat Memory` shared across Manager and sub-agents | Database Connection Credentials |

---

## Project Structure

```text
.
├── assets/
│   └── workflow-preview.png
├── .gitignore
└── README.md
```

---

## Setup & Usage

> **Note:** This repository provides the high-resolution 34-node architecture diagram (`assets/workflow-preview.png`) and complete hierarchical agent specification for recreating the workflow in n8n.

### Prerequisites
- Running **n8n** instance supporting nested LangChain AI Agent Tools
- **Telegram Bot** token configured for receiving text, voice, and photo updates
- **Google Workspace** account with Gmail, Google Calendar, Google Contacts, and Google Sheets OAuth2 scopes enabled
- **Google Sheets** `Employee Directory` spreadsheet (columns for employee names, job titles/roles, emails, and phone numbers)
- **PostgreSQL** database for `Postgres Chat Memory`
- **OpenAI** and **ElevenLabs** API keys

### Required Credentials & Placeholders
Configure the following credentials inside n8n (never commit real values):

```env
OPENAI_API_KEY=YOUR_OPENAI_API_KEY
ELEVENLABS_API_KEY=YOUR_ELEVENLABS_API_KEY
TELEGRAM_BOT_TOKEN=YOUR_TELEGRAM_BOT_TOKEN
GOOGLE_OAUTH_CLIENT_ID=YOUR_GOOGLE_CLIENT_ID
GOOGLE_OAUTH_CLIENT_SECRET=YOUR_GOOGLE_CLIENT_SECRET
POSTGRES_HOST=YOUR_POSTGRES_HOST
POSTGRES_DB=YOUR_POSTGRES_DATABASE
POSTGRES_USER=YOUR_POSTGRES_USER
POSTGRES_PASSWORD=YOUR_POSTGRES_PASSWORD
```

### Deployment Steps
1. Recreate the 34-node hierarchical topology shown in [the workflow diagram](./assets/workflow-preview.png), attaching `Calendar Reservations`, `Contacts`, and `Email Agent` as sub-agent tools of `Manager`.
2. Connect the `Employee Directory` Google Sheet to both `Manager` and the `Contacts` sub-agent, and connect `Postgres Chat Memory` to `Manager`, `Calendar Reservations`, and `Contacts`.
3. Configure `Transcribe audio or video` with ElevenLabs `speechToText` and `Analyze Image with OpenAI` with `detail: high`.
4. Test all three Telegram input modalities (`text`, `voice`, and `image`) including role-based lookups (e.g., scheduling or emailing `"HR"`) before production use.
