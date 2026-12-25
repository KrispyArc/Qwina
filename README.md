# ⚡ QWINA — Your Personal Desktop AI Assistant

### Beyond Code. Beyond Limits.

<p align="center">
  <strong>A local-first Windows AI assistant designed to understand natural language, interact with your desktop, and automate everyday computer tasks.</strong>
</p>

<p align="center">
  🧠 Local AI &nbsp; • &nbsp; 🎙️ Voice Control &nbsp; • &nbsp; 🖥️ Desktop Automation &nbsp; • &nbsp; ⚡ Hybrid Interaction
</p>

---

## 🌌 What is QWINA?

**QWINA** is a personal AI desktop automation project developed under **KrispyArc**.

The idea is simple:

> I don't just want an AI that answers my questions. I want one that can work with my computer.

QWINA is being developed to bridge the gap between conversational AI and real desktop interaction. Instead of limiting itself to text responses, it aims to understand commands and perform useful actions directly on a Windows PC.

It combines local AI, voice recognition, Windows automation, UI Automation, and visual interaction into one personal assistant.

---

## ✨ Core Capabilities

<table>
<tr>
<td width="50%">

### 🎙️ Voice Interaction
- Push-to-talk activation.
- Speech recognition using Faster-Whisper.
- Natural-language command handling.
- English and Hinglish command understanding.

</td>
<td width="50%">

### 🧠 Local AI Processing
- Local model integration through Ollama.
- Vision-language model support.
- On-demand model unloading.
- Designed around local-first operation.

</td>
</tr>
<tr>
<td>

### 🖥️ Windows Automation
- Launch and focus applications.
- Search and navigate browser tabs.
- Keyboard shortcuts and clipboard actions.
- Volume and media controls.
- Reminders and system information.

</td>
<td>

### 👁️ Visual Interaction
- Screen understanding.
- UI Automation (UIA).
- Vision-based fallback interaction.
- Grid-based pointer control.

</td>
</tr>
<tr>
<td>

### 🎯 Grid-Based Control
QWINA can use numbered screen grids to help target specific areas of the display.

Example command:

`grid 7 7 right click`

Nested grid selection is part of the visual-control approach.

</td>
<td>

### 🔊 Media & Application Control
- Spotify search and playback controls.
- Playlist interaction.
- Per-application volume control.
- Browser navigation and scrolling.

</td>
</tr>
</table>

---

## 🎯 What Makes QWINA Different?

QWINA is not being built as just another chatbot.

| Capability | QWINA's Approach |
|---|---|
| AI processing | Local-first model integration |
| Voice | Push-to-talk interaction |
| Language | English + Hinglish |
| Desktop control | Direct Windows automation |
| Visual control | UIA + Vision |
| Pointer interaction | Numbered grid-based targeting |
| Model memory usage | On-demand model unloading |
| Architecture | Custom personal assistant |

The goal is to create an assistant that can understand what you want, determine how to interact with your computer, and verify whether the requested action worked.

---

## 🏗️ System Architecture

QWINA uses multiple layers instead of relying on a single interaction method.

```mermaid
flowchart TD
    A["🎙️ User Voice / Text"] --> B["Speech Recognition"]
    B --> C["🧠 Local AI - Ollama"]
    C --> D["Command Understanding"]
    D --> E["Action Selection"]

    E --> F["⚡ Direct Windows Automation"]
    E --> G["👁️ UI Automation"]
    E --> H["🖥️ Vision / Grid Interaction"]

    F --> I["💻 Windows Applications"]
    G --> I
    H --> I

    I --> J["✅ Result / Verification"]
    J --> K["🔊 Assistant Response"]
```

### 🔧 The Three Interaction Layers

| Layer | Purpose |
|---|---|
| ⚡ Direct Automation | Uses direct Windows functions for supported tasks. |
| 👁️ UI Automation | Interacts with accessible UI elements. |
| 🖥️ Vision Interaction | Provides a visual fallback for screen-based tasks. |

This hybrid approach is intended to make desktop interaction more flexible.

---

## 🧰 Technology Stack

| Technology | Role |
|---|---|
| 🐍 Python | Main application |
| 🦙 Ollama | Local model runtime |
| 🧠 Qwen Vision | Local vision-language model |
| 🎙️ Faster-Whisper | Speech recognition |
| 🪟 Windows APIs | Desktop interaction |
| 👁️ UI Automation | Interface element discovery |
| 🖥️ Vision Processing | Visual screen interaction |

*The technology stack may evolve as development continues.*

---

## 📍 Development Roadmap

QWINA is under active development. The following roadmap separates existing implementation from future work.

| Development Area | Status |
|---|---|
| Windows application control | 🟢 Implemented |
| Voice interaction | 🟢 Implemented |
| Hinglish command understanding | 🟢 Implemented |
| Browser and Spotify controls | 🟢 Implemented |
| Grid-based visual control | 🟢 Implemented |
| UIA and vision interaction | 🟢 Implemented |
| Phase 1 performance improvements | 🟡 PC validation pending |
| Custom Hey QWINA wake word | 🔵 Planned |
| Unified model request handling | 🔵 Planned |
| Stronger structured action protocol | 🔵 Planned |
| Advanced memory capabilities | 🔵 Future |
| Remote access integration | 🔵 Future |

**Status legend**

- 🟢 Implemented in code
- 🟡 Testing or validation pending
- 🔵 Planned / Future development

> Implementation does not automatically mean every feature has passed full regression testing. Phase 1 PC validation is still pending.

---

## 🧪 Current Development Focus

The current priority is improving reliability and performance before expanding the feature set.

### Phase 1 — Performance & Reliability

Current work includes:

- Reducing unnecessary screenshots.
- Improving chat-list discovery.
- Prioritizing UI Automation for named chat selection.
- Optimizing partial voice transcription.
- Adding execution timing logs.

**Important:** These changes have been incorporated into the code, but PC testing and regression validation are still pending.

### Next Steps

1. Validate Phase 1 changes on the target PC.
2. Benchmark voice recognition responsiveness.
3. Improve model request handling.
4. Strengthen action validation and verification.
5. Explore custom wake-word activation.

---

## 🖥️ Development Environment

QWINA is being developed and tested on a Windows-based PC.

| Component | Configuration |
|---|---|
| CPU | Intel Core i5-12600K |
| GPU | NVIDIA GeForce RTX 3070 Ti 8GB |
| RAM | 32GB DDR5 |
| OS | Windows 11 |
| AI Runtime | Ollama |
| Main Language | Python |

This is the current development machine, not a minimum hardware requirement.

---

## 🔐 Development Philosophy

QWINA follows a few important principles:

- **Local-first:** Prefer local processing where practical.
- **Transparency:** Clearly distinguish implemented, tested, and planned features.
- **Control:** Keep automation actions understandable and controllable.
- **Reliability:** Verify actions instead of assuming they succeeded.
- **Modularity:** Improve individual systems without unnecessarily breaking working features.

The long-term goal is not simply to make an AI that can click buttons. It is to make an assistant that can understand, interact, and work reliably.

---

## 🖼️ Gallery

*Real development screenshots and demonstrations will be added as the project progresses.*

| Preview | Description |
|---|---|
| 📸 Coming Soon | QWINA desktop interface |
| 📸 Coming Soon | Numbered grid-based screen control |
| 📸 Coming Soon | Voice command interaction |
| 🎬 Coming Soon | Desktop automation demonstration |

---

## 🛣️ The Long-Term Vision

Imagine opening your PC and having an assistant that can:

- Understand natural voice commands.
- Find and control applications.
- Navigate your desktop.
- Interact with visible interface elements.
- Assist with repetitive workflows.
- Use local AI models without depending entirely on cloud APIs.

That is the direction QWINA is moving toward.

Not another chatbot.

**A personal AI system designed to work with your computer.**

---

<p align="center">

# ⚡ QWINA

### Built with curiosity. Developed with purpose.

**A project by KrispyArc**

*Beyond Code. Beyond Limits.*

</p>

---

<p align="center">
  ⭐ If you find this project interesting, consider starring the repository.
</p>
