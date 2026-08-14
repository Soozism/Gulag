
# Gulag

> **The Runtime for Personal AI**

Gulag is a **local-first, dynamic, extensible runtime for building and running personal intelligent systems**.

It is designed around a simple idea:

> **AI assistants should not be a single application. They should be dynamic systems composed of tools, agents, workflows, models, context, and events — all managed by a runtime.**

Gulag provides that runtime.

The first and primary use case of Gulag is a powerful **AI assistant for developers** — a local assistant capable of understanding the user's environment, interacting with the operating system, using AI models, executing tools, creating workflows, tracking developer activity, and adapting its behavior based on the user's projects and context.

However, the architecture is intentionally not limited to developer assistance.

---

## ✨ Vision

Most AI assistants today look roughly like this:

```text
User
  │
  ▼
LLM
  │
  ▼
Tools
  │
  ▼
Response
````

Gulag takes a different approach:

```text
                         ┌─────────────────────┐
                         │        USER         │
                         └──────────┬──────────┘
                                    │
                                    ▼
                         ┌─────────────────────┐
                         │    GULAG RUNTIME    │
                         │                     │
                         │  Dynamic Execution  │
                         │  Tool Discovery     │
                         │  Capabilities      │
                         │  Events             │
                         │  Context            │
                         │  Lifecycle          │
                         └──────────┬──────────┘
                                    │
              ┌─────────────────────┼─────────────────────┐
              │                     │                     │
              ▼                     ▼                     ▼
         ┌─────────┐           ┌─────────┐          ┌──────────┐
         │  TOOLS  │           │ AGENTS  │          │WORKFLOWS │
         └────┬────┘           └────┬────┘          └─────┬────┘
              │                     │                     │
              └─────────────────────┼─────────────────────┘
                                    │
                         ┌──────────▼──────────┐
                         │     AI / MODELS     │
                         │ LLM │ Vision │ STT  │
                         └──────────┬──────────┘
                                    │
                         ┌──────────▼──────────┐
                         │   USER KNOWLEDGE    │
                         │ Projects │ Context  │
                         │ Memory   │ Patterns  │
                         └─────────────────────┘
```

The LLM is **not the system**.

The LLM is one of the capabilities available to the system.

---

# 🧠 What is Gulag?

Gulag is a **Dynamic Local-First Intelligent Runtime**.

Its job is to provide a stable execution environment where capabilities can be:

* discovered
* installed
* registered
* composed
* executed
* monitored
* stopped
* restarted
* replaced
* combined into workflows

without requiring changes to the core runtime.

The runtime does not need to know what a specific tool actually does.

It only needs to understand its **contract**.

For example:

```text
vision.face_identity
system.screen_lock
developer.activity
external.notion.write
llm.reasoning
filesystem.read
```

These are capabilities.

A tool provides capabilities.

Another tool may require capabilities.

The runtime resolves the relationship.

---

# 🧩 Everything is a Tool

One of the fundamental architectural decisions in Gulag is:

> **Tool, Agent and Workflow are the same fundamental runtime entity.**

They differ in behavior, not in their fundamental identity.

## Simple Tool

A normal capability provider.

Examples:

```text
system.screen_lock
filesystem
calendar
browser_activity
vscode_activity
github
notion
```

---

## AI Tool

A tool powered by an AI model or algorithm.

Examples:

```text
vision.face_detection
vision.face_identity
speech.to_text
ocr
embedding
llm
```

---

## Agent

An Agent is a Tool that uses an LLM or reasoning engine to perform a more complex task.

Examples:

```text
coding-agent
debugging-agent
research-agent
productivity-agent
```

An Agent may use other Tools and Agents.

---

## Workflow

A Workflow is a Tool that represents a dynamic sequence or graph of operations.

For example:

```text
VSCode Activity
      │
      ▼
Activity Timer
      │
      ▼
Notion
      │
      ▼
Daily Report
```

A Workflow may contain:

* Tools
* Agents
* Events
* Conditions
* Timers
* Parallel branches
* Loops
* LLM decisions

---

# 🔌 Dynamic Architecture

Gulag is designed for an effectively unlimited number of capabilities.

Adding a new tool should not require modifying the runtime.

Conceptually:

```text
                 Gulag Runtime
                      │
          ┌───────────┼───────────┐
          │           │           │
          ▼           ▼           ▼
       Tool A      Tool B      Tool C
          │           │           │
          └───────────┼───────────┘
                      │
                 Capability
                    Graph
                      │
          ┌───────────┼───────────┐
          ▼           ▼           ▼
       Agent A    Workflow B    Agent C
```

A new capability can simply be introduced as another Tool.

---

# 🧱 Core Architectural Principles

## 1. Dynamic Runtime

The runtime must not contain hard-coded knowledge about every feature.

Instead:

```text
Install
   ↓
Discover
   ↓
Register
   ↓
Resolve
   ↓
Execute
```

---

## 2. Decoupled Tools

Tools must never depend directly on concrete implementations of other tools.

Bad:

```text
SafeLock → InsightFace
```

Good:

```text
SafeLock → vision.face_identity
```

The runtime finds the provider.

This allows the implementation of a capability to change without changing consumers.

---

## 3. Capability-Based Composition

Tools expose capabilities.

Example:

```yaml
provides:
  - vision.face_identity

requires:
  - vision.face_detection
```

Another implementation may provide the same capability:

```yaml
provides:
  - vision.face_identity
```

The runtime can select the appropriate provider.

---

## 4. LLM Is Optional

Gulag must remain operational even when no LLM is available.

For example:

```text
LLM                     ❌
Safe Lock               ✅
Activity Tracking       ✅
Screen Lock             ✅
Scheduler               ✅
OS Integration          ✅
Local Workflows         ✅
Vision                  ✅
```

AI enhances Gulag.

AI does not define Gulag.

---

## 5. Failure Isolation

A failing component must not bring down the entire system.

Example:

```text
Telegram Tool       ❌
        │
        ├── Runtime  ✅
        ├── SafeLock ✅
        ├── Activity ✅
        └── UI       ✅
```

Tools should have independent lifecycle and health states.

---

## 6. Local-First

The majority of operations happen on the user's machine.

The client owns:

* operating-system interaction
* files
* cameras
* microphone
* local models
* tools
* agents
* workflows
* user context
* local knowledge
* analytics

A remote server is optional infrastructure, not the brain of the system.

---

# ⚙️ Runtime Architecture

At the center of Gulag is the Runtime.

```text
                     ┌───────────────────┐
                     │    GULAG RUNTIME  │
                     └─────────┬─────────┘
                               │
      ┌────────────────────────┼────────────────────────┐
      │                        │                        │
      ▼                        ▼                        ▼
 ┌──────────┐            ┌─────────────┐          ┌──────────┐
 │ Registry │            │ Capabilities│          │ Lifecycle│
 └──────────┘            └─────────────┘          └──────────┘
      │                        │                        │
      └────────────────────────┼────────────────────────┘
                               │
                     ┌─────────▼─────────┐
                     │ Execution Engine  │
                     └─────────┬─────────┘
                               │
            ┌──────────────────┼──────────────────┐
            ▼                  ▼                  ▼
          Tools             Agents            Workflows
```

The Runtime is responsible for:

* Tool discovery
* Tool registry
* Capability registry
* Dependency resolution
* Lifecycle management
* Execution
* Event dispatch
* Scheduling
* Context propagation
* Health monitoring
* Configuration
* Inter-process communication

It is **not** responsible for implementing the actual business logic of individual tools.

---

# 🧬 Tool Contract

Every Tool exposes a manifest describing its runtime contract.

Example:

```yaml
id: vision.face_identity

name: Face Identity

version: 1.0.0

type: tool

runtime:
  language: rust
  mode: process

provides:
  - vision.face_identity

requires:
  - vision.face_detection

optional_requires:
  - vision.face_liveness

config:
  model_path: models/face.onnx
```

The manifest allows the runtime to understand the Tool without knowing its internal implementation.

---

# 🔗 Capability Resolution

Consider Safe Lock.

Safe Lock does not know which face recognition implementation is installed.

It only requires:

```text
vision.face_identity
```

The runtime resolves it:

```text
                  Safe Lock
                      │
                      │ requires
                      ▼
             vision.face_identity
                      │
          ┌───────────┼───────────┐
          ▼           ▼           ▼
     InsightFace   ONNX Model   Custom Model
```

This allows capabilities to be replaced independently.

---

# 📡 Messaging

Gulag uses an abstraction over inter-process communication.

Tools do **not** communicate directly through NATS.

Instead:

```text
Tool
 │
 ▼
Gulag SDK
 │
 ▼
Runtime API
 │
 ▼
Messaging Layer
 │
 ▼
NATS
```

NATS is therefore a transport mechanism, not the Tool API.

This distinction is important.

A Tool should never need to know:

* NATS subjects
* NATS connections
* NATS servers
* NATS topology

The runtime decides how communication is transported.

---

# 🧵 In-Process and Out-of-Process Tools

Not every Tool needs its own process.

Lightweight tools may run inside the runtime:

```text
Runtime
 ├── Scheduler
 ├── Workflow Engine
 ├── Configuration
 └── Lightweight Tools
```

Heavy or isolated components can run independently:

```text
Runtime
 │
 ├── Vision Process
 ├── Speech Process
 ├── LLM Process
 └── External Integrations
```

The Tool API remains the same.

This allows Gulag to remain lightweight while supporting expensive AI workloads.

---

# 🛡️ Runtime Isolation

A failed Tool should be isolated from the rest of the system.

Tool lifecycle:

```text
DISCOVERED
    ↓
LOADING
    ↓
STARTING
    ↓
READY
    ↓
RUNNING
    ↓
DEGRADED
    ↓
FAILED
    ↓
RESTARTING
    ↓
RUNNING
```

The runtime should support:

* start
* stop
* restart
* health check
* crash detection
* graceful shutdown
* dependency-aware startup
* dependency-aware shutdown

---

# 🤖 Agents

Agents are runtime-native components.

An Agent typically consists of:

```text
Agent
 │
 ├── LLM
 ├── Context
 ├── Memory
 ├── Tools
 ├── Reasoning
 └── Execution
```

For example:

```text
Coding Agent
 │
 ├── LLM
 ├── Project Knowledge
 ├── Git Tool
 ├── Filesystem Tool
 ├── Terminal Tool
 ├── Code Search Tool
 └── Test Runner
```

Agents should not bypass the Runtime to interact with tools.

---

# 🔄 Dynamic Workflows

Workflows allow Gulag to compose capabilities dynamically.

Example user request:

> When I work on VSCode, track my time and send it to Notion.

The system may create:

```text
VSCode Activity
       │
       ▼
activity.vscode.started
       │
       ▼
Activity Timer
       │
       ▼
Notion Integration
```

More complex workflows can contain parallel execution:

```text
                    Event
                      │
          ┌───────────┼───────────┐
          ▼           ▼           ▼
       Activity     LLM         Timer
          │           │           │
          ▼           ▼           ▼
        Store      Analyze      Notify
          │           │           │
          └───────────┼───────────┘
                      ▼
                   Report
```

The workflow engine must support dynamic composition rather than relying on hard-coded flows.

---

# 🧠 Knowledge System

Gulag maintains contextual knowledge about the user.

Potential entities include:

```text
User
Project
Repository
Technology
Programming Language
Tool
Agent
Workflow
Task
Preference
Activity Pattern
```

For example:

```text
User
 │
 ├── Project: Andia Dashboard
 │      ├── Python
 │      ├── FastAPI
 │      ├── ClickHouse
 │      └── Svelte
 │
 ├── Project: Gulag
 │      ├── Rust
 │      ├── Slint
 │      └── ONNX
 │
 └── Preferences
        ├── preferred_tools
        └── work_patterns
```

This knowledge can influence:

* agent behavior
* tool selection
* workflow generation
* LLM context
* recommendations
* automation

---

# 💾 Storage

Gulag follows a local-first storage model.

## DuckDB

DuckDB is intended for structured analytical data such as:

```text
activity events
application usage
network telemetry
workflow executions
tool events
agent executions
```

## Filesystem

Used for:

```text
AI models
images
audio
large artifacts
tool data
```

## Knowledge Store

Used for:

```text
user knowledge
project knowledge
relationships
long-term context
```

The storage layer remains abstracted from individual Tools.

---

# 🖥️ User Interfaces

The Runtime is independent from any specific UI.

The first desktop UI is planned with **Slint**.

Possible future clients include:

```text
Desktop UI
CLI
Mobile App
Web UI
IDE Extension
```

Conceptually:

```text
                   Gulag Runtime
                         │
                ┌────────┼────────┐
                ▼        ▼        ▼
             Slint      CLI     Mobile
                │                 │
                └───────┬─────────┘
                        ▼
                      User
```

Multiple UIs can coexist.

---

# 🌐 Remote Architecture

Gulag consists conceptually of two major environments:

```text
Client
Server
```

The Client is the actual execution environment.

```text
                    USER MACHINE

              ┌─────────────────────┐
              │    Gulag Runtime    │
              │                     │
              │ Tools               │
              │ Agents              │
              │ Workflows           │
              │ Models              │
              │ Knowledge           │
              │ OS Integration      │
              └──────────┬──────────┘
                         │
                         │ Secure Connection
                         ▼
              ┌─────────────────────┐
              │    Gulag Server     │
              │                     │
              │ Remote Access       │
              │ Synchronization     │
              │ User Data           │
              └─────────────────────┘
```

The server must not become a mandatory dependency for core functionality.

The client should remain functional when:

```text
Internet unavailable
Server unavailable
LLM unavailable
Remote services unavailable
```

---

# 🪶 Lightweight by Design

Gulag is intended to run on:

* Desktop PCs
* Laptops
* Developer workstations
* Low-power systems
* Raspberry Pi-class devices

Therefore the core runtime is designed around:

```text
Rust
+
Selective Go
+
Optional AI Workers
+
Optional Heavy Models
```

Heavy components must remain optional.

For example:

```text
Core Runtime       Lightweight
UI                 Lightweight
Scheduler           Lightweight
Storage             Lightweight
Activity Tracking  Lightweight

Vision              Optional
Whisper             Optional
LLM                 Optional
Large Models        Optional
```

---

# 🦀 Technology Direction

## Rust

Rust is the primary implementation language.

Expected responsibilities:

* Runtime
* SDK
* Tool registry
* Capability system
* Dependency resolution
* Workflow engine
* Lifecycle management
* System integration
* Storage integration
* Desktop integration
* Lightweight tools

## Go

Go may be used where it provides a clear advantage, especially for:

* networking
* infrastructure
* telemetry
* external services
* selected system workers

Go is not required merely for the sake of polyglot architecture.

## Python

Python is intentionally not the core runtime language.

It may be used for:

* machine learning
* experimental AI
* specialized models
* computer vision
* speech processing
* research-oriented components

Python-based components should integrate with Gulag through the Tool contract.

---

# 📦 Installation Model

The final product is intended to be distributed as an installable application.

The user should not need to manually assemble:

```text
Rust
Go
Python
NATS
DuckDB
Models
```

The installer/package manager should handle the required runtime components.

The target experience is:

```text
Download Gulag
      ↓
Install
      ↓
Launch
      ↓
Runtime starts
      ↓
Available Tools are discovered
      ↓
Gulag is ready
```

Optional components and large AI models should be installable separately.

---

# 🗂️ Repository Structure

The project is maintained as a **single repository**.

The expected architecture is approximately:

```text
gulag/
│
├── runtime/
│   ├── registry/
│   ├── capabilities/
│   ├── execution/
│   ├── lifecycle/
│   ├── events/
│   ├── scheduler/
│   └── context/
│
├── sdk/
│
├── protocols/
│
├── messaging/
│
├── storage/
│
├── knowledge/
│
├── tools/
│   ├── system/
│   ├── filesystem/
│   ├── activity/
│   ├── browser/
│   ├── vscode/
│   └── integrations/
│
├── ai/
│   ├── vision/
│   ├── speech/
│   ├── embeddings/
│   └── llm/
│
├── agents/
│   ├── coding/
│   ├── debugging/
│   ├── research/
│   └── productivity/
│
├── workflows/
│
├── ui/
│   └── desktop/
│
├── cli/
│
├── models/
│
├── tests/
│
└── Cargo.toml
```

The exact structure may evolve as the runtime matures.

---

# 🔐 Example: Safe Lock

Safe Lock is a good example of Gulag's architecture.

It requires:

```text
vision.face_identity
system.screen_lock
```

It does not know which implementation provides those capabilities.

```text
                    Safe Lock
                        │
               ┌────────┴────────┐
               │                 │
               ▼                 ▼
      vision.face_identity   system.screen_lock
               │                 │
               ▼                 ▼
        Face Recognition      OS Lock Tool
```

Runtime resolves both capabilities.

If the face recognition implementation changes:

```text
InsightFace
      ↓
ONNX Model
      ↓
Another Model
```

Safe Lock remains unchanged.

---

# 🎙️ Example: Voice Command

The user says:

> Lock my computer.

A possible execution path:

```text
Microphone
    │
    ▼
Speech-to-Text Tool
    │
    ▼
voice.command.received
    │
    ▼
Agent / Intent Resolver
    │
    ▼
system.screen_lock
    │
    ▼
OS
```

If the LLM is unavailable, a deterministic command resolver may still execute predefined commands.

---

# 👨‍💻 Example: Developer Activity

A developer starts working in VSCode.

```text
VSCode Activity Tool
        │
        ▼
activity.vscode.started
        │
        ├───────────────┐
        ▼               ▼
Activity Storage     Workflow
                        │
                        ▼
                    Notion Tool
```

At the same time an Agent may consume the same event:

```text
activity.vscode.started
        │
        ▼
Productivity Agent
        │
        ▼
Context Update
```

Multiple independent consumers can react to the same event.

---

# 🚀 Long-Term Possibilities

Because Gulag is runtime-oriented, future capabilities are not restricted to a fixed feature list.

Possible components include:

### Developer Intelligence

```text
Code Agent
Debugging Agent
Code Review Agent
Git Agent
Repository Analyzer
Documentation Agent
```

### System Intelligence

```text
System Monitor
Process Manager
Network Monitor
Battery Optimizer
Safe Lock
Security Monitor
```

### Personal Productivity

```text
Calendar
Task Manager
Reminder
Time Tracker
Focus Manager
Daily Report
```

### AI

```text
LLM
Vision
Speech
OCR
Embeddings
Local Models
Cloud Models
```

### Integrations

```text
GitHub
GitLab
Notion
Slack
Discord
Telegram
Jira
Google Calendar
```

### Dynamic Automation

```text
Workflow Builder
Event Router
Scheduler
Condition Engine
Parallel Execution
LLM-driven Automation
```

---

# 🛣️ Roadmap

The implementation should progress from the runtime outward.

## Phase 1 — Runtime Foundation

* [ ] Core Runtime
* [ ] Tool Manifest
* [ ] Tool Registry
* [ ] Capability Registry
* [ ] Dependency Resolver
* [ ] Tool Lifecycle
* [ ] Execution API
* [ ] Event System
* [ ] Gulag SDK

## Phase 2 — Process Architecture

* [ ] In-process Tool execution
* [ ] Out-of-process Tool execution
* [ ] IPC abstraction
* [ ] NATS transport
* [ ] Process health monitoring
* [ ] Crash recovery
* [ ] Graceful shutdown

## Phase 3 — Core Tools

* [ ] Filesystem
* [ ] OS control
* [ ] Screen locking
* [ ] Scheduler
* [ ] Activity tracking
* [ ] Application detection
* [ ] VSCode integration
* [ ] Browser activity

## Phase 4 — AI Runtime

* [ ] Vision Tool
* [ ] Face detection
* [ ] Face recognition
* [ ] Speech-to-text
* [ ] Embeddings
* [ ] LLM abstraction
* [ ] Local model support
* [ ] Remote model support

## Phase 5 — Agents

* [ ] Agent runtime
* [ ] Coding Agent
* [ ] Research Agent
* [ ] Productivity Agent
* [ ] Context-aware execution
* [ ] Tool selection

## Phase 6 — Dynamic Workflows

* [ ] Workflow engine
* [ ] Conditions
* [ ] Branches
* [ ] Parallel execution
* [ ] Scheduling
* [ ] Event triggers
* [ ] Dynamic workflow generation

## Phase 7 — Knowledge

* [ ] User knowledge
* [ ] Project knowledge
* [ ] Knowledge graph
* [ ] Long-term memory
* [ ] Context retrieval
* [ ] Behavior adaptation

## Phase 8 — Remote Platform

* [ ] Gulag Server
* [ ] Remote client
* [ ] Secure transport
* [ ] Mobile application
* [ ] Remote UI
* [ ] Synchronization

## Phase 9 — Distribution

* [ ] Linux packaging
* [ ] Windows packaging
* [ ] macOS packaging
* [ ] Raspberry Pi support
* [ ] Component management
* [ ] Model management
* [ ] Auto-update

---

# 🧭 Design Invariants

These rules are fundamental to Gulag.

### 1. Tools must not depend on concrete Tools.

```text
Tool → Capability
```

not:

```text
Tool → Concrete Tool
```

---

### 2. Tools must not directly depend on NATS.

```text
Tool
 ↓
SDK
 ↓
Runtime
 ↓
Transport
```

---

### 3. Agent is a Tool.

```text
Agent = Tool + Reasoning
```

---

### 4. Workflow is a Tool.

```text
Workflow = Tool + Composition
```

---

### 5. LLM is optional.

```text
LLM ≠ Runtime
```

---

### 6. UI is replaceable.

```text
UI ≠ Runtime
```

---

### 7. Remote Server is optional for core execution.

```text
Client ≠ Server dependency
```

---

### 8. Adding a Tool should not require modifying the Runtime.

This is one of the most important architectural invariants.

---

# 🎯 What Gulag Is Not

Gulag is not:

* just a chatbot
* just an LLM wrapper
* just an Agent framework
* just a plugin system
* just an automation engine
* just a desktop application
* just a monitoring application
* just a collection of AI models

Gulag is the **runtime that allows all of these capabilities to coexist and interact as independent components.**

---

# 🌌 The End Goal

The long-term goal is to make Gulag capable of evolving with the user.

A user should be able to say:

> "Whenever I start working on this project, track my activity, keep an eye on my focus time, summarize what I accomplished, and put the summary in Notion at the end of the day."

Gulag should be able to:

```text
Understand the request
        ↓
Inspect available capabilities
        ↓
Inspect user/project knowledge
        ↓
Select appropriate Tools
        ↓
Create or modify a Workflow
        ↓
Execute the Workflow
        ↓
Observe its results
        ↓
Learn from the resulting context
```

without the Gulag Runtime itself needing to be modified.

That is the fundamental idea behind Gulag.

---

# 🧠 Philosophy

> **The Runtime should remain stable while the intelligence around it evolves.**

Tools can change.

Models can change.

Agents can change.

Workflows can change.

UIs can change.

External services can change.

Even the LLM can change.

The Runtime remains the stable foundation that connects everything together.

---

# 📜 Project Status

Gulag is currently in the **early architecture and runtime development stage**.

The current implementation contains early Rust-based work around:

* Gulag Core
* Slint UI
* Camera access
* Face detection
* Face recognition
* Identity management
* Local model execution
* Vision processing

The architecture is actively evolving toward the full Dynamic Runtime described above.

---

# 🤝 Contributing

Gulag is intended to become an extensible platform.

Contributions should respect the core architectural principles:

1. Keep Tools decoupled.
2. Prefer capabilities over concrete dependencies.
3. Keep the Runtime generic.
4. Keep heavy workloads isolated.
5. Avoid making the LLM a mandatory dependency.
6. Keep the system local-first.
7. Prefer Rust for core infrastructure.
8. Keep interfaces stable and implementations replaceable.

---

# 📄 License

License information will be added as the project matures.

---

<p align="center">

**Gulag**

*The Runtime for Personal AI.*

</p>
