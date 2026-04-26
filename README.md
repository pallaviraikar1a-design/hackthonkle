# hackthonkle
# 🌿 Meadow — Privacy-First Agentic AI Browser Extension

> **You control what AI sees.**

Meadow is a privacy-first Chrome extension that covers any webpage with a "privacy lawn" of flowers. You drag to **mow** only the sections you want analysed — nothing else is ever sent to AI.

---

## 🏆 Built for IGNITRIX — Agentic AI Hackathon
**KLE Technological University | ACSES & ACSAIE**
Submission Deadline: 26 April 2026, 5:00 PM IST

---

## 📌 Problem Statement

Every time you use an AI tool to analyse a webpage, **the entire page gets sent** — your private data, sensitive content, everything. Users have zero control over what AI sees.

**Meadow solves this.** You physically "mow" only the section you want analysed. Everything else stays private.

---

## 💡 Solution

Meadow overlays a green flower lawn over any webpage. You drag to clear (mow) only the area you want the AI to see. A **3-agent agentic loop** then analyses just that selected text — nothing more.

---

## 🤖 Agentic Architecture

Meadow implements a full **Planner → Actor → Observer** agentic loop across **3 different open-source AI endpoints**:

```
User mows a region
        ↓
┌─────────────────────────────────────┐
│  Agent 1: PLANNER                   │
│  Model:   Llama 3 via Ollama        │
│  Task:    Classify content type     │
│           Decide analysis strategy  │
│  Output:  content_type, focus,      │
│           sensitivity_hint          │
└──────────────┬──────────────────────┘
               ↓
┌─────────────────────────────────────┐
│  Agent 2: ACTOR                     │
│  Model:   Llama-3.3-70b via Groq    │
│  Task:    Deep expert analysis      │
│  Output:  analysis, risk_level,     │
│           key_points, recommendation│
└──────────────┬──────────────────────┘
               ↓
┌─────────────────────────────────────┐
│  Agent 3: OBSERVER                  │
│  Model:   Mistral-7B via HuggingFace│
│  Task:    Validate completeness     │
│           Generate follow-up        │
│  Output:  success, gap, follow_up   │
└──────────────┬──────────────────────┘
               ↓
     If incomplete → retry Actor (max 3x)
               ↓
     Result displayed in sidebar
```

### Why 3 agents on 3 endpoints?
- **Separation of concerns** — each agent is an expert at one job
- **Resilience** — if one endpoint is down, automatic fallback to the next
- **Privacy** — Planner runs locally on Ollama, your data never leaves your machine in the first step

---

## 🛠️ Tech Stack

| Component | Technology |
|-----------|-----------|
| Extension | Chrome Manifest V3 |
| UI | Vanilla JS + CSS (no frameworks) |
| Text extraction | Geometry-based DOM walker (viewport coordinates) |
| Agent 1 — Planner | **Ollama** (local) — `llama3` |
| Agent 2 — Actor | **Groq API** — `llama-3.3-70b-versatile` |
| Agent 3 — Observer | **HuggingFace** — `Mistral-7B-Instruct-v0.2` |
| Memory | Session-based in-memory Map (never persisted) |
| History | `sessionStorage` (local only, never sent) |

### All models are 100% open-source ✅
- No OpenAI / ChatGPT
- No Google Gemini
- No proprietary APIs

---

## ✨ Features

- 🌿 **Privacy Lawn** — covers the entire page with a flower overlay
- ✂️ **Drag to Mow** — select only the text you want analysed
- 🤖 **3-Agent Loop** — Planner + Actor + Observer with auto-retry
- ⏱️ **Mow & Forget Timer** — sections auto re-cover after 30s / 1min / 2min / 5min / 10min / Never
- 🌱 **Regrow Animation** — flowers bloom back over expired sections
- ⚠️ **Sensitive Alert** — banner warning for HIGH risk content (legal, financial, medical)
- 💬 **Follow-up Chat** — ask follow-up questions inside the sidebar
- 📜 **Lawn History** — local session history of all analyses (never sent anywhere)
- 🔄 **Endpoint Fallback** — if one AI endpoint fails, automatically tries the next
- 🚫 **Multi-endpoint** — 3 different open-source models across 3 different APIs

---

## 📁 Project Structure

```
meadow-final/
├── manifest.json       # Chrome Extension Manifest V3
├── background.js       # Service worker — agentic loop (Planner/Actor/Observer)
├── content.js          # Content script — overlay, mowing, sidebar, text extraction
├── popup.html          # Extension popup UI
├── popup.js            # Popup logic — timer chips, activation
├── popup.css           # Popup styles
├── overlay.css         # Injected page styles (sidebar, badges, alerts)
└── icon.png            # Extension icon
```

---

## ⚙️ Setup & Installation

### Prerequisites

1. **Google Chrome** browser
2. **Ollama** installed — [ollama.com](https://ollama.com)
3. **Groq API key** (free) — [console.groq.com](https://console.groq.com)
4. **HuggingFace token** (free) — [huggingface.co/settings/tokens](https://huggingface.co/settings/tokens)

### Step 1 — Configure API Keys

Open `background.js` and replace the placeholder values:

```js
const ENDPOINTS = {
  groq: {
    apiKey: "YOUR_GROQ_API_KEY",      // ← paste your Groq key here
  },
  huggingface: {
    apiKey: "YOUR_HF_TOKEN",          // ← paste your HF token here
  },
};
```

### Step 2 — Start Ollama

```bash
# Install from https://ollama.com, then:
ollama serve          # starts the local server
ollama pull llama3    # download the model (one time, ~4GB)
```

### Step 3 — Load the Extension in Chrome

1. Open Chrome → go to `chrome://extensions`
2. Enable **Developer mode** (top-right toggle)
3. Click **Load unpacked**
4. Select the `meadow-final` folder

The 🌿 Meadow icon will appear in your Chrome toolbar.

---

## 🚀 How to Use

1. Click the 🌿 **Meadow icon** in Chrome toolbar
2. The page is covered with a green flower lawn
3. **Drag** on the lawn to mow (clear) a section of text
4. Click **🔍 Analyse** button that appears
5. The 3-agent loop runs and results appear in the sidebar
6. Ask **follow-up questions** in the input box
7. Click **✕ Exit Meadow** to remove the overlay

---

## 🔒 Privacy Design

- **You choose** exactly what text gets sent — pixel-level control
- **Planner agent runs locally** via Ollama — first classification never leaves your machine
- **No page-wide scraping** — only the mowed rectangle is extracted
- **Session history** stored in `sessionStorage` only — cleared when tab closes
- **No tracking, no analytics, no data storage** on any server

---

## 🏅 Evaluation Criteria Mapping

| Criterion | How Meadow addresses it |
|-----------|------------------------|
| **Innovation & Social Impact** | Novel "lawn mowing" privacy UX — no other tool gives users pixel-level AI visibility control |
| **Functionality** | Full working extension — overlay, mowing, sidebar, timer, alerts, history |
| **Agentic Behavior** | 3-agent loop (Planner→Actor→Observer) across 3 different open-source endpoints with auto-retry and fallback |
| **Implementation Progress** | Complete, demo-ready, loadable Chrome extension |

---

## 🌐 Open-Source Endpoints Used

| Endpoint | Model | Role | Free |
|----------|-------|------|------|
| [Ollama](https://ollama.com) | `llama3` | Planner Agent | ✅ Local |
| [Groq](https://console.groq.com) | `llama-3.3-70b-versatile` | Actor Agent | ✅ Free tier |
| [HuggingFace](https://huggingface.co) | `Mistral-7B-Instruct-v0.2` | Observer Agent | ✅ Free tier |

---

## 👥 Team

**Team Name:** *(your team name)*
**Hackathon:** IGNITRIX — Agentic AI Hackathon
**Institution:** KLE Technological University

---

## 📄 License

MIT License — open source, participants retain ownership.

---

*"Privacy you do with your hands."* 🌿
