# Raphael AI — Celestial Edge (Demo Edition)

> **A lightweight, native Windows AI desktop companion powered locally by Ollama (`qwen2.5:3b`), featuring a Celestial Dark HUD, live hardware telemetry, 1-click Deep Research Vault, neural voice feedback, and an isolated demo sandbox.**

👉 **[Direct 1-Click Download: Raphael-Demo-Desktop.zip](https://github.com/parmarjayraj250/Raphael-Demo/releases/download/v1.0.0/Raphael-Demo-Desktop.zip)**  
📖 **[Detailed Button & UI Controls Guide](INTERFACE_GUIDE.md)**

---

## 1. Introduction

Most modern AI assistants live inside browser tabs, consume gigabytes of RAM inside Electron wrappers, and require paid cloud APIs.

**Raphael AI — Celestial Edge (Demo Edition)** is a fast, native Windows desktop assistant written in Python (`CustomTkinter` + `Pillow`). It runs your AI conversations **100% locally via Ollama** with zero API keys and zero monthly subscriptions, while giving you a sleek dark-indigo & gold HUD with real-time system telemetry, live web research tools, and natural neural voice output.

The **Demo Edition** is specifically packaged as a safe, clean preview that anyone can download, install with one click (`setup_demo.bat`), and test on Windows without exposing personal host files or system controls.

---

## 2. Features & How to Use Each One

### 🧠 A. Local AI Brain & Smart Explanations (Works Offline)
* **Powered by Ollama (`qwen2.5:3b`)** with automatic lightweight fallback (`qwen2.5:1.5b`).
* **How to use:**
  * Type any question or prompt in the bottom input box and press **`Enter`** (or click **`➤`**).
  * Use natural phrasing: `explain python data types`, `what is recursion`, `how does a neural network work`, or `switch model to 1.5b`.
  * **Smart `explain concept` button:** Type a topic in the bottom box and click **`explain concept`** to explain *your* topic—or click it with an empty box to try a quick sample (*neuromorphic computing*).

### 🔬 B. Celestial Research Vault & Web Summarizer (Requires Internet)
* **How to use:**
  * **1-Click Deep Research:** Type any topic in the bottom box (e.g., `Quantum Computing`) and click **`deep research`** (in Popick Commands). It opens the Research Vault, runs multi-query DuckDuckGo searches, synthesizes a structured Markdown report locally, saves it to `raphael_research/`, and displays it immediately. *(Clicking `deep research` with an empty box automatically runs `Artificial Intelligence Trends`.)*
  * **Webpage Summarizer:** Type `summarize url https://example.com/article` or paste a URL in the **🔬 RESEARCH** Vault and click **`📄 Summarize URL`**.
  * **Clipboard Summarizer:** Copy any text (`Ctrl+C`), then run `read clipboard`, `summarize clipboard`, or click **`📋 Summarize Clipboard`** inside the Research Vault.

### 📊 C. Live Hardware Vitals & 1-Click RAM Optimizer (Works Offline)
* **Live Circular Gauges:** Continuously displays real-time **CPU %**, **RAM %**, **Disk %**, and **Battery %** in the top-right panel.
* **Commands & Buttons:**
  * Click **`📊 System Vitals`** (or type `system status`) for an instant readout.
  * Click **`⚙ Free RAM`** (or type `free up ram`) to trigger Python garbage collection and trim Windows process working memory.

### 🌐 D. Real-Time Connectivity, Search, News & Weather (Requires Internet)
* **Dynamic Online / Offline Indicator:** Top bar automatically shows **`🌐 ONLINE`** (blue) when internet is active and **`🚫 OFFLINE`** (red) when disconnected. Click it anytime to run a live check.
* **Live News:** Type `news` or `news on technology` for DuckDuckGo headlines.
* **Live Weather:** Click **`☁ Weather`** or type `weather tokyo`.
* **Web, YouTube & Wikipedia Search:**
  * Type your query in the bottom box and click **`🔍 Search Web`** (or type `search python asyncio` / `search lo-fi on youtube` / `search wikipedia for Alan Turing`).
  * For text-only answers in chat without opening a browser tab, type `ask what is dark matter`.

### 🎙️ E. Neural Voice Feedback & Language Switching
* Speaks responses aloud using Microsoft Edge neural TTS (`en-US-JennyNeural`) with emoji/symbol sanitization and an animated equalizer.
* **Switch spoken language:** Type `switch to japanese` (or `spanish`, `french`, `english`, etc.).

### 📝 F. Persistent Notes, Personal Memory & Command Chaining (Works Offline)
* **Notes:** `save note Finish project slides` and `view notes` (saved in `raphael_notes.txt`).
* **Personal Memory:**
  * `my name is Alex` → personalizes your dashboard greeting and remembers your name across restarts.
  * `remember that my favorite language is Python` and `my facts` (or click **`🧠 Memory`** in the sidebar).
* **Multi-Step Chaining:** Combine commands in one line with `then`, e.g., `system status then view notes`.

### 📁 G. Isolated Demo Sandbox (`demo_sandbox/`)
* **How to use:**
  * Click **`📁 Demo Sandbox`** / **`📁 Sandbox`** or type `show demo files` to see files inside `demo_sandbox/`.
  * Click the **`📎` Paperclip** icon, select `welcome.txt` (or any `.txt` file you put in `demo_sandbox/`), and press **`➤`** to summarize it—or type `read file welcome.txt` / `summarize file welcome.txt`.

### 🧰 H. Terminal Controls & Window Modes
* **`📋 Clear`:** Clears the chat log.
* **`📄 Copy`:** Copies the full conversation to your clipboard.
* **`↗ Export`:** Saves your chat log as a `.txt` or `.md` file.
* **`─` Minimize / Tray & Floating Pill:** Minimizes to the Windows system tray and keeps a small draggable-free status pill (`◈ RAPHAEL ●`) at the top-right; click either to restore the window.

---

## 3. What To Do When What Happens (Troubleshooting & Behavior Guide)

| What Happened? | Why It Happened | What To Do |
|---|---|---|
| **First AI answer takes 15–30 seconds** | Ollama is cold-loading `qwen2.5:3b` (~2 GB) into RAM/CPU for the first time. | Wait for the first reply—subsequent replies are much faster. You can also pre-warm it in terminal before launching: `ollama run qwen2.5:3b`. |
| **App says `"Offline Core Mode"` or `"Ollama"` isn't answering** | Ollama desktop app isn't running or `qwen2.5:3b` isn't pulled yet. | Open a terminal, run `ollama pull qwen2.5:3b`, ensure Ollama is running in the system tray, and try again. |
| **Top badge shows `🚫 OFFLINE` in red** | Your PC has no active internet connection (checked every 10s). | Reconnect Wi-Fi/hotspot and click the `🚫 OFFLINE` pill to refresh. Offline tools (local Ollama chat, `system status`, `free up ram`, `notes`, `demo_sandbox`) still work normally! |
| **Clicked `search web` and it says *"Type your search query in the bottom input box first"*** | `search web` reads whatever text you typed in the bottom bar. | Type your topic first (e.g., `NASA Webb telescope`), then click **`🔍 Search Web`**. |
| **Clicked `deep research` or `explain concept` with an empty box** | Both chips support 1-click quick demos when empty. | Type your own topic in the bottom bar *before* clicking them to run research/explanation on your topic. |
| **Research Vault shows `⚠️ Research failed: No search results found`** | Internet is offline or DuckDuckGo temporarily rate-limited the query. | Check that the top badge shows `🌐 ONLINE`, wait a few seconds, and click `🔬 Deep Research` again. |
| **Paperclip `📎` or `read file` says *"Access outside demo_sandbox is blocked"*** | In the Demo Edition, file reading is strictly isolated inside `demo_sandbox/`. | Move or copy any `.txt` file you want to test into the `demo_sandbox\` folder first, then attach or read it by filename. |
| **Typed `"run dir"`, `"open notepad"`, `"evolve skill"`, etc. and it says *"This feature is only in the Full Edition"*** | Host-level OS automation, shell commands, screen OCR, and self-evolving skills are intentionally excluded from the public Demo. | Type `help` to see all 20+ working commands included in the Demo Edition. |
| **Voice sounds robotic or silent** | Neural Jenny voice (`edge-tts`) requires internet; if offline, Windows falls back to SAPI or silent mode. | Check your internet connection and Windows speaker volume, and ensure `edge-tts` and `pygame` installed cleanly via `setup_demo.bat`. |
| **App won't open a second window when clicked again** | Raphael uses single-instance protection on port `47292` and restores the running window. | Look at your Windows taskbar/system tray or click the `◈ RAPHAEL ●` floating pill at the top-right of your screen. |

---

## 4. Quick Start (Windows 10 / 11)

### Prerequisites
1. **Python 3.10+** — Download from [python.org](https://www.python.org/downloads/) *(check **"Add Python to PATH"** during install)*.
2. **Ollama** — Download from [ollama.com](https://ollama.com), then pull the model once:
   ```powershell
   ollama pull qwen2.5:3b
   ```

### 3-Step Installation & Launch
1. **Download** **[Raphael-Demo-Desktop.zip](https://github.com/parmarjayraj250/Raphael-Demo/releases/download/v1.0.0/Raphael-Demo-Desktop.zip)** (or clone this repo: `git clone https://github.com/parmarjayraj250/Raphael-Demo.git`).
2. Extract the folder and double-click **`setup_demo.bat`** *(installs lightweight dependencies from `requirements-demo.txt` and creates a **Raphael Demo** shortcut on your Desktop)*.
3. Double-click **`Raphael Demo`** on your Desktop (or **`run_demo.bat`**) to launch!

---

## 5. Demo Edition vs. Full Edition

* **Public Demo Edition (This Repo):** Local Ollama chat, Research Vault (`deep research`, URL & clipboard summarizer), live hardware gauges + RAM optimizer, DuckDuckGo search/news, weather, neural TTS voice, persistent notes/memory, and the isolated `demo_sandbox/`.
* **Private Full Edition:** Adds host OS automation (Computer Use), shell & code builder tools, desktop app launching, screen OCR, multi-agent Swarm, Knowledge Graph, Disk Bloat Hunter, and Self-Evolving Skills (`evolve skill`) with AST security checks.

---

## 📄 License
Personal & Educational Demo — All rights reserved.
