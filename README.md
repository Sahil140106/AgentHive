<div align="center">

<img src="./docs/logo.png" alt="AgentHive — local-first multi-agent harness" width="340">

# AgentHive ⚡

### Local-first AI agent harness & 2D office floor for your autonomous clones

**Free, open-source, and private** — a multi-agent harness that runs entirely on your local machine. It transforms the terminal coding CLIs and API engines you already use into an organized hive of autonomous agents, visualized as retro pixel-art avatars on a live 2D office floor.

Wraps **Claude Code**, **Antigravity (Gemini)**, **OpenAI Codex**, **xAI Grok**, **Kimi Code**, **Qwen**, **OpenCode**, **Crush**, **pi.dev**, and **GitHub Copilot CLI** — with local models (Ollama, LM Studio, vLLM) and bring-your-own API keys.

<p>
  <em>Electron · React · TypeScript · Pixi.js · xterm.js · node-pty · Monaco Editor</em>
</p>

<p>
  <a href="./LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-7EDB6A.svg?style=flat-square&labelColor=0D1F12"></a>
  <img alt="Version: 0.1.0" src="https://img.shields.io/badge/version-0.1.0-7EDB6A.svg?style=flat-square&labelColor=0D1F12">
  <img alt="Status: active" src="https://img.shields.io/badge/status-production%20ready-7EDB6A.svg?style=flat-square&labelColor=0D1F12">
  <img alt="Platform: Windows | macOS | Linux" src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-7EDB6A.svg?style=flat-square&labelColor=0D1F12">
</p>

</div>

---

## 🌟 Key Features

### 🏢 2D Pixel-Art Office Floor (Pixi.js)
- **Living Office Avatars**: Real PTY processes mapped to retro characters with custom hair, outfits, expressions, and thought bubbles.
- **Realistic A* Pathfinding**: Avatars walk between desks, water coolers, meeting rooms, and break stations as tasks execute.
- **11 Unique Agent Personas**: Pre-configured team roles (Frontend, Backend, DevOps, QA, Lead) with full customizability.

### 📢 Warroom & Conference Standups
- **Auto-Standup Meetings**: When you or another agent submits a team-wide directive to the Boss agent (`Michael Scott`), agents assemble around the warroom conference table.
- **Dedicated Seating**: Characters cleanly navigate to conference chairs, take their seats facing the table, deliberate with speech bubbles, and return to their desks when dispersed.
- **Manual Disperse & Steer**: One-click `🏃 Disperse` button to dismiss meetings and resume focus work.

### 🌙 1-Click Sleep & Wake Up
- **Tired of runaway tasks?** Toggle any agent into a deep sleep (`🌙 SLEEP`) right from their card.
- **Sleeping State**: Eyes close (`- -`), face shifts to a relaxed lavender hue, thought bubble displays `zzz 😴`, and floating animated sleep particles drift up.
- **Instant Wake Up**: Tap `☀️ WAKE` to wake the agent, triggering a celebratory cheer (`awake! ☀️`) and instant reconnection.

### 💻 Embedded Monaco IDE & Git Rails
- **Built-in Editor**: Toggle the `<> IDE` panel for a full-featured Monaco code editor (VS Code core) directly inside the app.
- **Git Rails**: Inspect changes, commit history, branch diffs, and perform guarded commits without leaving the harness.
- **Multi-Tab File Explorer**: Browse and edit workspace files side-by-side with running agent terminals.

### ⚡ Persistent Terminal Pooling
- **Instant Tab Switching**: Terminals are pooled and rendered with `xterm.js` and `node-pty`. Switching agents never destroys terminal history or buffers.
- **Full Shell Authenticity**: Complete ANSI color, interactive input, and hotkey support.

---

## 🏛️ Architecture & Scalability

### Local Orchestration & Virtual Office Plane
```
            you ── talk to ──►  ┌─────────────┐
                                │  BOSS agent │  orchestrator / supervisor
                                │ (Michael's  │  roster · routing · standups
                                │   office)   │  blackboard · task ledger
                                └──────┬──────┘
                                       │ assigns · routes · standups
               ┌───────────────────────┼───────────────────────┐
               ▼                       ▼                       ▼
         ┌───────────┐           ┌───────────┐           ┌───────────┐
         │ Frontend  │  message  │  Backend  │  message  │   DevOps  │
         │   Agent   │ ────────► │   Agent   │ ────────► │   Agent   │
         │  + memory │           │  + memory │           │  + memory │
         └───────────┘           └───────────┘           └───────────┘
               └──────── shared hive: memory · mailbox · blackboard ──────┘
```

1. **Local Terminal Plane**: Node main process manages isolated PTY sessions (`node-pty`) streaming over IPC to renderer `xterm.js` instances.
2. **Hive Event Plane**: High-speed local filesystem message queues (`inbox/` and `outbox/`) coordinate inter-agent collaboration.
3. **Supervisor Orchestration**: The Boss agent adjudicates, routes tasks, schedules standup meetings, and alerts you only when human approval is required.

---

## ☁️ Cloud Architecture & Scalability (AWS Production Harness)

AgentHive is engineered for high availability, fault tolerance, and elastic scalability using a modern cloud-native backend on **Amazon Web Services (AWS)** combined with production-grade process orchestration.

```mermaid
flowchart TD
    subgraph ClientLayer["🌐 Edge & Client Layer"]
        User["User Browser / Client"]
        CF["Amazon CloudFront (Global CDN)"]
        S3["Amazon S3 (React Static Assets)"]
    end

    subgraph LoadBalancing["⚖️ Traffic Distribution & Elastic Scaling"]
        ALB["Application Load Balancer (ALB)"]
        ASG["Auto Scaling Group (ASG)"]
    end

    subgraph ComputeLayer["⚡ Compute & Reverse Proxy (EC2 Cluster)"]
        EC2["Amazon EC2 (t3.micro / Linux)"]
        NGINX["NGINX Reverse Proxy"]
        PM2["PM2 Process Manager"]
        NodeApp["Node.js Orchestration Engine\n(node-pty + xterm.js)"]
    end

    subgraph IntelligenceState["🧠 Intelligence & Persistence Layer"]
        DDB[("Amazon DynamoDB\nDistributed State & Sessions")]
        OmniRoute["OmniRoute Model Gateway\n(Gemini API / Hybrid LLMs)"]
    end

    User -->|1. Request SPA| CF
    CF -->|Fetch Assets| S3
    User -->|2. REST / WS API| ALB
    ALB -->|3. Health-Checked Route| ASG
    ASG -->|Managed Fleet| EC2
    EC2 --> NGINX
    NGINX -->|Reverse Proxy :3000| PM2
    PM2 --> NodeApp
    NodeApp <-->|4. Sync Agent State| DDB
    NodeApp <-->|5. Cognitive Reasoning| OmniRoute
```

### 1. AWS Cloud Services

* **Amazon EC2 (Elastic Compute Cloud)**:
  Hosts the core Node.js agent orchestration server. It executes concurrent developer agent tasks, manages multi-process shell execution via `node-pty`, and synthesizes dynamic full-stack applications.
* **AWS Application Load Balancer (ALB)**:
  Acts as the single front door for backend traffic. It balances incoming HTTP/WebSocket requests across target EC2 instances, performs continuous automated health checks, and guarantees traffic is only routed to healthy instances.
* **AWS Auto Scaling Group (ASG)**:
  Dynamically scales the EC2 instance pool up or down based on real-time CPU and request load. Ensures high availability (HA) during peak agent sprint workloads while maintaining strict cost efficiency.
* **Amazon S3 (Simple Storage Service)**:
  Provides high-durability, highly scalable object storage for the production React/Pixi.js frontend build, agent sprite assets, and generated workspace artifacts.
* **Amazon CloudFront (CDN)**:
  Accelerates delivery of static assets and client bundles through AWS's global edge network, minimizing latency and shielding backend origins from redundant bandwidth consumption.
* **Amazon DynamoDB**:
  A fully managed, low-latency distributed NoSQL database used to persist agent states, sprint task ledgers, and collaborative sessions across multiple auto-scaled EC2 instances.

### 2. Runtime & Infrastructure Stack

* **NGINX Reverse Proxy**:
  Configured on each EC2 node to handle SSL termination, cache control headers (`no-store, must-revalidate` for dynamic builds), rate limiting, and seamless reverse proxying to the local Node.js process.
* **PM2 Process Manager**:
  Enterprise-grade process daemon for Node.js. Provides 24/7 continuous process monitoring, automatic crash recovery, cluster mode load balancing, and centralized log aggregation.
* **Gemini API via OmniRoute (Hybrid Model Routing)**:
  Serves as the cognitive intelligence layer for the autonomous agents. Through OmniRoute with SSH reverse tunneling, requests are intelligently routed across Gemini and local open-source model pools with zero cloud GPU hosting overhead.
* **Authentic Terminal Pooling (node-pty & xterm.js)**:
  Provides real-time interactive terminal streaming and ANSI color rendering, giving every virtual agent dedicated shell execution capabilities inside the Pixi.js 2D office.

---

### 3. End-to-End Request & Execution Workflow

1. **Asset Retrieval**: The user opens the web application. Requests are intercepted by **Amazon CloudFront**, which serves cached React and Pixi.js static bundles from **Amazon S3**.
2. **Task Ingestion**: The user creates an autonomous agent sprint. The request reaches the **Application Load Balancer (ALB)**, which evaluates target health and routes to an active EC2 instance.
3. **Traffic Termination & Proxying**: **NGINX** accepts the inbound connection on the EC2 host and reverse-proxies the payload to the internal **Node.js** daemon managed by **PM2**.
4. **Agent Orchestration & Reasoning**: The Node.js server assigns tasks across the agent squad (Architect, Builder, Verifier, QA). Cognitive reasoning is dispatched to the **Gemini API** via **OmniRoute**.
5. **State Synchronization**: Agent telemetry, milestones, and task statuses are written to **Amazon DynamoDB**, ensuring persistent session state across all cluster instances.
6. **Concurrent Shell Execution**: Code generation, tests, and build steps run concurrently in isolated virtual terminals using **node-pty** and live-stream back to the client via **xterm.js**.

---

## 🚀 Getting Started

### Prerequisites
- **Windows 10/11, macOS, or Linux**
- **Node.js 18+** and **npm**
- C/C++ build tools (for `node-pty` native compilation):
  - **Windows**: Visual Studio C++ Build Tools (`npm install -g windows-build-tools` or install via Visual Studio Installer)
  - **macOS**: `xcode-select --install`
  - **Linux**: `sudo apt install build-essential`

### Installation

```bash
# Clone the repository
git clone https://github.com/ayushvsingh2611-code/office.git
cd office

# Install dependencies (automatically builds node-pty native shims)
npm install

# Run the app locally in development mode
npm run dev
```

### Standalone Production Build

```bash
# Typecheck TypeScript files
npm run typecheck

# Build renderer and main bundles
npm run build

# Package standalone Windows installer / executable (.exe)
npm run dist:win

# Package macOS (.dmg) or Linux (.AppImage)
npm run dist:mac
npm run dist:linux
```

The compiled binaries will be output into the `dist/` directory.

---

## 📂 Project Structure

```
├── electron.vite.config.ts    # Build configuration for main, preload, and renderer
├── electron-builder.yml       # Packaging configuration for Windows/macOS/Linux
├── src/
│   ├── main/                  # Electron main process (PTY, Hive, SQLite, System bridges)
│   │   ├── index.ts           # App lifecycle & IPC handlers
│   │   ├── pty.ts             # PTY process manager (node-pty)
│   │   └── hive.ts            # Local file-based message router
│   ├── preload/               # Secure contextBridge API (`window.cth`)
│   └── renderer/src/          # React frontend
│       ├── scene/office/      # Pixi.js 2D office engine, characters, pathfinder
│       ├── components/        # Agent cards, Command Center, Monaco IDE, Modals
│       ├── store/             # Zustand state management
│       └── design/            # CSS tokens, color palettes, and themes
```

---

## 📄 License

The source code of **AgentHive** is licensed under the [MIT License](./LICENSE).  
Office tileset and sprite assets are used in accordance with the LimeZu non-commercial terms.

---

<div align="center">
  <sub>Built with ❤️ for AI engineering teams and autonomous agent pair-programming.</sub>
</div>
