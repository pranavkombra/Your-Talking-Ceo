# 🎙️ Maneuver Voice AI — Talk to the Founder

**Your Talking CEO** · by **Pranav K S**

A full-stack voice AI app that lets prospects have a natural conversation with an AI version of **Husain Topiwala**, founder of **Maneuver**. The agent, **Alex**, learns about the prospect and answers questions about Maneuver, while visuals appear in sync with the voice through LiveKit RPC.

---

## 📑 Table of Contents

- [Features](#-features)
- [Architecture](#️-architecture)
- [Project Structure](#-project-structure)
- [Getting Started](#️-getting-started)
- [Model Choices](#-model-choices)
- [Visual RPC Tools](#️-visual-rpc-tools)
- [Lead Capture](#-lead-capture)
- [Conversation Behavior](#-conversation-behavior)
- [Roadmap](#️-roadmap)
- [Troubleshooting](#-troubleshooting)

---

## ✨ Features

| Feature | Description |
|---|---|
| 🗣️ **Natural voice conversation** | Real-time speech with interruption support |
| 🔎 **Discovery mode** | Asks who you are, your problem, timeline and budget |
| 💬 **Q&A mode** | Answers from the knowledge base in `agent/maneuver_kb.md` |
| 🖼️ **Synchronized visuals** | Slides, cards and diagrams triggered by agent tool calls |
| 📝 **Live lead capture** | Saves details to `leads.json` during the call |

---

## 🏗️ Architecture

```mermaid
flowchart LR
    UI[React frontend<br/>Visual panel] <-->|WebRTC audio| Room[LiveKit room]
    Room <--> Agent[Python agent: Alex]
    Agent --> STT[Deepgram STT]
    STT --> LLM[Groq LLM]
    LLM --> TTS[Cartesia TTS]
    Agent -->|LiveKit RPC| UI
    Agent --> Leads[(leads.json)]
```

### Conversation flow

1. The user speaks.
2. **Deepgram** (`nova-2`) converts speech to text.
3. **Groq** (`llama-3.3-70b-versatile`) decides on a reply and any tool calls.
4. **Cartesia** (`sonic-3`) speaks the reply.
5. RPC calls update the React visual panel.

---

## 📁 Project Structure

```text
maneuver-voice-ai/
├── agent/                  # Python LiveKit agent
│   ├── main.py             # Entry point, voice pipeline, session setup
│   ├── prompts.py          # Alex's system instructions
│   ├── tools.py            # RPC tools and lead storage
│   └── maneuver_kb.md      # Knowledge base for Q&A
├── frontend/               # React app (based on agent-starter-react)
├── leads.json              # Captured leads, updated during calls
└── README.md
```

---

## ⚙️ Getting Started

### Prerequisites

- A [LiveKit Cloud](https://cloud.livekit.io) project or a self-hosted LiveKit server
- API keys for **Deepgram**, **Groq** and **Cartesia**
- **Python** 3.10+
- **Node.js** 18+ and [**pnpm**](https://pnpm.io)

### 1. Configure the environment

From the project folder:

```bash
cd maneuver-voice-ai

cp agent/.env.example agent/.env.local
cp frontend/.env.local.example frontend/.env.local
```

Fill in your keys. Use the **same LiveKit URL, API key and secret** in both files.

| Variable | Description | `agent/.env.local` | `frontend/.env.local` |
|---|---|:---:|:---:|
| `LIVEKIT_URL` | LiveKit WebSocket URL | ✅ | ✅ |
| `LIVEKIT_API_KEY` | LiveKit API key | ✅ | ✅ |
| `LIVEKIT_API_SECRET` | LiveKit API secret | ✅ | ✅ |
| `DEEPGRAM_API_KEY` | Deepgram API key | ✅ | — |
| `GROQ_API_KEY` | Groq API key | ✅ | — |
| `CARTESIA_API_KEY` | Cartesia API key | ✅ | — |
| `AGENT_NAME` | `maneuver-alex` (must match `main.py`) | — | ✅ |

### 2. Run the agent

```bash
cd agent
python -m venv .venv
```

Activate the virtual environment:

```bash
source .venv/bin/activate     # macOS / Linux
.venv\Scripts\activate        # Windows
```

Install dependencies and start the agent:

```bash
pip install -r requirements.txt
python main.py dev
```

The agent registers as `maneuver-alex` and waits for room jobs from LiveKit.

### 3. Run the frontend

In a **second terminal**, from the project folder:

```bash
cd frontend
pnpm install
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000), click **Talk to Alex** and allow microphone access.

---

## 🧠 Model Choices

| Component | Choice | Why |
|---|---|---|
| **Speech-to-text** | Deepgram `nova-2` | Accurate, low-latency conversational English that handles natural pauses well |
| **LLM** | Groq `llama-3.3-70b-versatile` | Fast replies, natural founder-style dialogue and reliable tool calling |
| **Text-to-speech** | Cartesia `sonic-3` | Natural, low-latency, warm voice that streams well with LiveKit Agents |
| **Turn detection** | Silero VAD + LiveKit multilingual model | Reduces talking over the user and supports graceful endpointing |

---

## 🖼️ Visual RPC Tools

Defined in `agent/tools.py` and handled in `frontend/hooks/useManeuverRpc.tsx`.

| Tool | Effect |
|---|---|
| `show_services_slide()` | Shows all service cards |
| `show_service_detail(name)` | Zooms into one service |
| `show_process_diagram()` | Shows the 5-step process |
| `show_case_studies()` | Shows case study cards |
| `update_lead_field(field, value)` | Updates the live lead panel and `leads.json` |

---

## 📋 Lead Capture

Each call creates a new entry in `leads.json`. Fields fill in as Alex learns them during discovery.

```json
{
  "leads": [
    {
      "name": "",
      "company": "",
      "problem": "",
      "timeline": "",
      "budget": "",
      "timestamp": "2026-05-20T12:00:00+00:00"
    }
  ]
}
```

---

## 🎧 Conversation Behavior

- **Silence:** After about 10 seconds without speech, Alex checks whether you're still there (`user_away_timeout=10`).
- **Interruption:** You can interrupt Alex while it's speaking (barge-in).
- **Errors:** Agent failures show toast alerts, and RPC errors appear in the visual panel.

---

## 🗺️ Roadmap

Planned improvements, given one more week:

### Smarter conversations
- [ ] **Contextual service popups:** suggest relevant services mid-conversation without interrupting
- [ ] **Custom voice and personality:** configure tone and industry jargon to match a business
- [ ] **Configurable prompt engine:** define business rules and response guidelines per industry
- [ ] **Multi-language support:** extend speech and language models to Hindi and other markets Maneuver serves

### Business integrations
- [ ] **CRM webhook:** push qualified leads to HubSpot or Notion after discovery
- [ ] **Post-call email:** send a summary and next steps automatically
- [ ] **Analytics dashboard:** track call duration, fields captured and Q&A topics

### Launch readiness
- [ ] **Production security:** secure the token endpoint and add rate limiting before public launch

---

## 🔧 Troubleshooting

| Issue | Fix |
|---|---|
| Agent doesn't join | Check that `python main.py dev` is running and `AGENT_NAME=maneuver-alex` matches |
| No audio | Click **Start Audio** if the browser blocks autoplay, and check microphone permissions |
| Visuals missing | Confirm you're connected and check the browser console for RPC registration |
| API errors | Verify all API keys in `agent/.env.local` |
