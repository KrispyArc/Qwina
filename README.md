# ✦ QWINA — Your AI. Your PC. Your Rules.

<p align="center">

**A Local-First AI Desktop Automation Platform**  
Voice • Vision • Direct Execution • Custom Workflows

</p>

<p align="center">

*More than an AI assistant. A customizable command system for your Windows PC.*

</p>

---

## 🌌 About QWINA

**QWINA** is a local-first AI desktop assistant designed to make Windows interaction more natural, intelligent and customizable.

It combines voice recognition, local AI models, screen understanding and native Windows automation to help users control their computers through natural language commands.

QWINA follows a hybrid execution philosophy: simple supported commands can use direct Python and Windows functions, while complex requests can use local AI for interpretation and reasoning.

The long-term vision is to develop QWINA into a configurable desktop automation platform that works across different Windows PCs — not just one machine.

---

## ⚡ Core Features

| Feature | Description | Status |
|---|---|---|
| 🎙️ Voice Control | Microphone-based voice commands | Implemented |
| 🗣️ Hinglish Understanding | Mixed Hindi-English command understanding | Implemented |
| 🧠 Local AI | Local model integration through Ollama | Implemented |
| 👁️ Screen Vision | Screen understanding and visual interaction | Implemented |
| 🖱️ Grid-Based Pointer Control | Numbered screen grids and precise pointer selection | Implemented |
| 🪟 Windows Automation | Open, focus and close supported applications | Implemented |
| 🎵 Spotify Integration | Search, playlist playback and media controls | Implemented |
| 🔊 Audio Management | System and individual application volume | Implemented |
| ⌨️ Keyboard Automation | Shortcuts, typing and clipboard operations | Implemented |
| ⚡ Direct Command Execution | Execute supported commands without unnecessary model inference | Existing foundation |
| 🧩 Workflow Engine | Save and execute custom multi-step routines | Planned |
| 🎨 Workflow Studio GUI | Build and customize routines through a graphical interface | Planned |
| 🎧 Custom Playlist Presets | Configure playlist and media actions inside workflows | Planned |
| 🖥️ Multi-PC Configuration | Adapt workflows to different Windows setups | Planned |

*Implemented describes functionality present in the code, not a guarantee that every scenario has passed testing.*

---

## ⚙️ Hybrid Execution Architecture

QWINA is not designed to send every command to an AI model.

For supported everyday actions, it can use direct Python and Windows functions. More complex instructions can be routed to local AI or visual automation when needed.

```mermaid
flowchart TD
    A[Voice / Text Command] --> B[Command Router]
    B --> C{Choose Execution Path}
    C -->|Known Simple Command| D[Direct Python Execution]
    C -->|Complex Instruction| E[Local AI Model]
    C -->|Visual Interaction| F[UI Automation / Vision]
    C -->|Saved Routine| G[Workflow Engine]
    D --> H[Action Execution]
    E --> H
    F --> H
    G --> I[Sequential Workflow Steps]
    I --> H
    H --> J[Verification and Response]
```

### Why Hybrid Execution?

- Avoid unnecessary model requests for supported simple commands.
- Reduce dependence on GPU inference for direct actions.
- Keep local AI available for complex reasoning.
- Support repeatable multi-step automation.
- Make command execution more predictable and configurable.

Direct execution still uses normal CPU, memory and Windows resources. It does not mean the whole computer operates without resource usage.

---

## 🎨 QWINA Workflow Studio — Custom Automation GUI

One of the biggest planned upgrades is **QWINA Workflow Studio**.

The goal is to let users create their own automation routines through a visual interface rather than hardcoding every routine in `qwina.py`.

Users should be able to choose actions, configure parameters, arrange their order and save the resulting workflow.

### Planned Studio Interface

| GUI Section | Purpose |
|---|---|
| My Workflows | View and manage saved routines |
| Create Workflow | Create a routine with a custom name and description |
| Action Library | Select available automation actions |
| Step Editor | Configure each action and its parameters |
| Playlist Settings | Select available playlists and media actions |
| Application Settings | Select apps to open, close or focus |
| Folder & URL Settings | Choose folders, files and browser destinations |
| Step Ordering | Reorder, disable or remove individual steps |
| Trigger Settings | Assign phrases such as "Activate Studio Mode" |
| Test & Run | Test a workflow and inspect its execution |
| Import & Export | Share portable workflow configurations |

### Example: Create Your Own Study Mode

A user could create a routine in the GUI:

1. Name the workflow: `Study Mode`
2. Add action: Open Microsoft Edge.
3. Add action: Open a selected study folder.
4. Add action: Open Discord.
5. Configure optional audio or notification settings.
6. Save the workflow.

Then the user can trigger it using:

`"Hey QWINA, activate Study Mode."`

### Example: Gaming Mode

A configurable gaming routine could include:

1. Open Discord.
2. Launch a selected game.
3. Open Spotify.
4. Play a selected playlist.
5. Apply configured volume settings.

### Example: Studio Mode

A future creator workflow could include:

1. Open OBS Studio.
2. Open Discord.
3. Launch Spotify.
4. Open a selected project folder.
5. Apply configured audio settings.

These are examples of future user-configurable workflows, not claims that the complete Workflow Studio is already implemented.

---

## 🎧 Custom Playlist & Media Automation

QWINA already has Spotify search, playlist playback and media-control functionality in its existing code.

The Workflow Studio can eventually make these capabilities configurable as reusable media actions.

Planned possibilities:

- Select a playlist for a particular workflow.
- Configure different playlists for Study, Gaming and Coding modes.
- Add media playback as one step in a multi-action routine.
- Configure volume settings alongside playlist playback.
- Reuse the same media configuration across different workflows.

Example:

| Workflow | Configured Media |
|---|---|
| Study Mode | Selected focus playlist |
| Gaming Mode | Selected gaming playlist |
| Coding Mode | Selected coding playlist |
| Relax Mode | Selected relaxing playlist |

The ability to save and manage these custom playlist presets through the GUI is planned.

---

## 🧠 Workflow Engine — How It Will Work

The Workflow Engine is the execution foundation behind the future Studio GUI.

The existing `execute(step, ...)` functionality already handles many individual action types. The planned engine will build on supported existing functions rather than unnecessarily duplicating them.

Proposed execution process:

1. Load a saved workflow.
2. Validate its structure and action names.
3. Validate required applications, paths and parameters.
4. Execute actions sequentially.
5. Verify important results.
6. Track execution status.
7. Report failures honestly.

Additional planned controls:

- Start and cancel workflows.
- Pause and resume where supported.
- Retry or skip optional steps.
- Show the current execution step.
- Maintain execution history.
- Validate imported workflows.
- Avoid executing arbitrary model-generated code.

Workflow definitions will be stored separately from the main Python source, using configuration files such as:

`%APPDATA%\QWINA\workflows.json`

The workflow file will contain validated configuration data, not executable Python scripts.

---

## 🧰 Technology Stack

| Technology | Purpose |
|---|---|
| Python | Main application and automation |
| Ollama | Local model management |
| Qwen | Local language understanding |
| Qwen Vision | Visual understanding experiments |
| Whisper / OpenWhisper | Speech recognition |
| Windows UI Automation | Discovering and interacting with UI elements |
| Win32 / Windows APIs | Desktop and window interaction |
| ComfyUI | Local image-generation experiments |

The Workflow Studio interface and storage system are planned additions.

---

## 🗺️ Development Roadmap

The roadmap is organized around making QWINA reliable first, then expanding its automation capabilities.

### Phase 1 — Core Performance Validation
**Status: In progress**

- Validate existing performance improvements.
- Test voice recognition and partial transcription.
- Verify chat-list caching and screen interaction.
- Collect execution timing logs.
- Check existing feature regressions.

### Phase 2 — Chat Matching & Safety
**Status: Planned**

- Three-level chat matching.
- Exact match before alternatives.
- Avoid incorrect chat selection.
- Clarification when multiple results are possible.

### Phase 3 — Fast Command Router
**Status: Planned**

- Direct routing for supported app commands.
- Reduce unnecessary model requests.
- Improve simple command responsiveness.
- Preserve AI routing for complex requests.

### Phase 4 — Workflow Engine
**Status: Planned**

- Saved workflow configuration.
- Trigger phrase matching.
- Sequential execution using existing actions.
- Validation and execution status.
- Cancellation and failure handling.

### Phase 5 — Workflow Studio GUI
**Status: Planned**

- Custom workflow creation.
- Visual action library.
- Step editor and ordering.
- Application and folder configuration.
- Playlist and media presets.
- Save, test, edit and delete routines.
- Workflow import and export.

### Phase 6 — Model Pipeline & Context
**Status: Planned**

- Shared Ollama request helper.
- Unified structured action protocol.
- Context-aware follow-up commands.
- Improved model lifecycle and resource management.

### Phase 7 — Cross-PC Compatibility
**Status: Planned**

- Configurable application locations.
- User-specific folder paths.
- Different screen resolutions.
- Different hardware configurations.
- Portable workflow configurations.
- Better installation and setup experience.

### Phase 8 — Integrations & Expanded Ecosystem
**Status: Future**

- OBS integration.
- More desktop application integrations.
- Scheduled workflows.
- Workflow sharing.
- Optional remote access.
- Expanded automation ecosystem.

---

## 🔒 Local-First Philosophy & Reliability

QWINA is being developed around user control, local execution and predictable automation.

Core design principles:

- Local model support.
- No paid API dependency in the core design.
- Configurable automation routines.
- Validated and allowlisted actions.
- No arbitrary model-generated Python or PowerShell execution.
- Explicit confirmation for sensitive actions.
- Honest error reporting and execution verification.
- Workflow configurations stored separately from source code.

Optional future integrations may require external services.

---

## 🌍 Long-Term Vision

QWINA is intended to grow beyond a collection of hardcoded desktop commands.

The long-term vision is a customizable desktop automation platform where users can:

- Create their own automation routines.
- Configure playlists, applications and system actions.
- Build multi-step workflows without coding.
- Reuse and share workflow configurations.
- Adapt QWINA to their own Windows environment.
- Use local AI when tasks genuinely need it.
- Control their PC through natural voice and visual interaction.

The goal is not simply to build an assistant for one developer's computer.

**The goal is to build an adaptable automation system for many users and many different PC setups.**

---

## 👨‍💻 Development

QWINA is an independent development project exploring local AI, voice interfaces, screen vision, Windows automation and customizable workflows.

The project is actively evolving. Roadmap labels distinguish existing code, ongoing validation, planned development and future possibilities.

No artificial completion percentages are used.

---

## 🔐 License & Intellectual Property

**QWINA is a proprietary project maintained under an All Rights Reserved policy.**

The original QWINA source code, project documentation, website content, branding and visual assets are protected by applicable intellectual property laws.

Viewing the public repository does not grant permission to copy, modify, redistribute or commercially exploit the project's original materials.

Third-party dependencies, libraries, models and external tools remain subject to their respective licenses and terms.

For licensing, collaboration or commercial permission, please contact the project owner.

**License:** Proprietary — All Rights Reserved.

---

<p align="center">

**QWINA ✦**  
Your AI. Your PC. Your Rules.

</p>

<p align="center">

*Local-first intelligence. Custom automation. Your own workflow.*

</p>

---

## 👨‍💻 Development

QWINA is an independent development project focused on exploring local AI, voice interfaces, vision and desktop automation.

The project is actively evolving. Features, architecture and roadmap statuses may change as development and testing progress.

---

## 🔐 License & Intellectual Property

QWINA is an independently developed project owned by KrispyArc.

The original QWINA source code, core architecture, branding, documentation and visual assets remain the intellectual property of the project owner.

QWINA is designed with future user customization in mind. Users will be able to create, edit, save and manage their own workflows, automation routines, playlists and configuration settings through the planned Workflow Studio GUI.

User-created configurations and workflows are intended to be customizable without requiring modifications to QWINA's core source code.

Permission to customize QWINA through its supported interfaces does not automatically grant permission to redistribute, rebrand, commercially exploit or claim ownership of the original QWINA software.

Third-party libraries, models and dependencies remain subject to their respective licenses.

**License:** Proprietary — All Rights Reserved, with planned user-level customization support.
<p align="center">
  <strong>QWINA ✦</strong><br/>
  Your AI. Your PC. Your Rules.
</p>
