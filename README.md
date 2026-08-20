
# Gulag

> **The Runtime for Personal AI**

Gulag is a **local-first, dynamic, extensible runtime for building and running personal intelligent systems**.

It is designed around a simple idea:

> **AI assistants should not be a single application. They should be dynamic systems composed of tools, agents, workflows, models, context, and events — all managed by a runtime.**

Gulag provides that runtime.

The primary goal of Gulag is to build a powerful **personal AI system for developers** — a local system capable of understanding the user's environment, interacting with the operating system, executing tools, using AI models, creating workflows, tracking activity, and adapting its behavior based on projects and context.

The architecture is intentionally broader than developer assistance.

---

# Vision

Most AI assistants are structured approximately like this:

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
```

Gulag takes a different approach.

The LLM is not the center of the system.

The **Runtime** is.

```text
                         ┌─────────────────────┐
                         │        USER         │
                         └──────────┬──────────┘
                                    │
                                    ▼
                         ┌─────────────────────┐
                         │    GULAG RUNTIME    │
                         │                     │
                         │ Tool Discovery      │
                         │ Capabilities        │
                         │ Execution            │
                         │ Lifecycle            │
                         │ Events               │
                         │ Context              │
                         │ Scheduling           │
                         │ Communication       │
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
                         └─────────────────────┘
```

The fundamental distinction is:

```text
LLM = capability

Runtime = system
```

---

# What is Gulag?

Gulag is a **Dynamic Local-First Intelligent Runtime**.

Its job is to provide a stable environment where capabilities can be:

```text
discovered
installed
registered
resolved
composed
executed
monitored
stopped
restarted
replaced
```

without requiring changes to the Runtime itself.

The Runtime does not need to know how a particular Tool works.

It only understands the Tool's contract.

For example:

```text
vision.face_identity
system.screen_lock
developer.activity
filesystem.read
filesystem.write
llm.reasoning
external.notion.write
```

These are **capabilities**.

A Tool provides capabilities.

Another Tool can require capabilities.

The Runtime resolves those relationships.

---

# Everything is a Tool

One of the fundamental architectural decisions in Gulag is:

> **Tool, Agent, and Workflow are the same fundamental runtime entity.**

They differ in behavior, not in their fundamental runtime identity.

## Tool

A normal capability provider.

Examples:

```text
system.info
system.screen_lock
filesystem
calendar
browser_activity
vscode_activity
github
notion
```

## AI Tool

A Tool powered by an AI model or algorithm.

Examples:

```text
vision.face_detection
vision.face_identity
speech.to_text
ocr
embedding
llm
```

## Agent

An Agent is a Tool that uses reasoning capabilities.

Conceptually:

```text
Agent = Tool + Reasoning
```

Examples:

```text
coding-agent
debugging-agent
research-agent
productivity-agent
```

An Agent can use other Tools through capabilities.

## Workflow

A Workflow is a Tool that composes other capabilities.

Conceptually:

```text
Workflow = Tool + Composition
```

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

The Runtime does not need a separate execution model for Agents and Workflows.

---

# Core Architectural Principle

The most important rule in Gulag is:

> **The Runtime owns orchestration. Tools own behavior.**

The Runtime knows:

```text
Tool identity
Tool version
Tool type
Capabilities
Dependencies
Lifecycle
Execution contract
Health
Configuration
```

The Runtime does **not** know:

```text
How face recognition works
How an LLM works
How Telegram works
How VSCode activity is detected
How Notion works
How speech recognition works
How a browser integration works
```

Those are Tool implementation details.

---

# Dynamic Architecture

Adding a new Tool should not require modifying the Runtime.

Conceptually:

```text
                    GULAG RUNTIME
                          │
             ┌────────────┼────────────┐
             │            │            │
             ▼            ▼            ▼
          Tool A        Tool B       Tool C
             │            │            │
             └────────────┼────────────┘
                          │
                    Capability Graph
                          │
             ┌────────────┼────────────┐
             ▼            ▼            ▼
          Agent A      Workflow B    Agent C
```

A new capability is introduced by adding a Tool that provides it.

The Runtime remains unchanged.

---

# Core Runtime

The Runtime is the stable control plane of Gulag.

Its responsibilities include:

```text
Tool Discovery
Tool Registry
Capability Resolution
Dependency Resolution
Execution
Lifecycle Management
Event Dispatch
Messaging
Configuration
Health Monitoring
Scheduling
Runtime Context
```

The Runtime does not contain business logic for individual Tools.

---

# Core Architecture

The Core Runtime is implemented in **Go**.

```text
                    ┌──────────────────────┐
                    │    GULAG CORE        │
                    │        Go            │
                    └──────────┬───────────┘
                               │
       ┌───────────────────────┼────────────────────────┐
       │                       │                        │
       ▼                       ▼                        ▼
 ┌──────────┐          ┌──────────────┐          ┌──────────┐
 │ Registry │          │ Capabilities │          │Lifecycle │
 └──────────┘          └──────────────┘          └──────────┘
       │                       │                        │
       └───────────────────────┼────────────────────────┘
                               │
                      ┌────────▼────────┐
                      │ Execution Engine│
                      └────────┬────────┘
                               │
                ┌──────────────┼──────────────┐
                ▼              ▼              ▼
              Tools          Agents       Workflows
```

Go was selected for the Core because the Runtime is primarily a systems/orchestration problem involving:

* concurrency
* process management
* IPC
* networking
* service integration
* scheduling
* observability
* cross-platform system integration

The Core does not require Rust-specific guarantees to fulfill these responsibilities.

---

# Rust and the Desktop UI

Rust remains part of Gulag.

However, Rust is **not the Core Runtime language**.

The desktop UI is planned to use **Slint + Rust**.

The relationship is:

```text
┌──────────────────────┐
│    Rust / Slint UI   │
└──────────┬───────────┘
           │
           │ Runtime API
           ▼
┌──────────────────────┐
│      Go Runtime      │
└──────────────────────┘
```

The UI is a client of the Runtime.

The Runtime must never depend on Slint.

This keeps the UI replaceable.

Future clients may include:

```text
Rust / Slint Desktop UI
CLI
Web UI
Mobile Application
IDE Integration
```

---

# Polyglot Architecture

Gulag is intentionally polyglot.

The Core language and Tool implementation language are independent.

A Tool may be implemented in:

```text
Go
Rust
Python
C/C++
External executable
```

provided that it follows the Gulag Tool contract.

For example:

```text
                    GULAG RUNTIME
                          │
          ┌───────────────┼────────────────┐
          │               │                │
          ▼               ▼                ▼
      Go Tool         Rust Tool       Python Tool
          │               │                │
          └───────────────┼────────────────┘
                          │
                    Tool Contract
```

This is important for AI workloads.

For example:

```text
Vision
   └── Python

Local OS Tool
   └── Go

High-performance native Tool
   └── Rust

External Integration
   └── Go / Python / Rust
```

The Runtime does not care which language implements the Tool.

---

# Tool Contract

Every Tool exposes a runtime contract.

Conceptually:

```yaml
id: vision.face_identity

name: Face Identity

version: 1.0.0

type: tool

runtime:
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

The Runtime uses this metadata for:

```text
Discovery
Registration
Dependency Resolution
Lifecycle
Execution
Health
Configuration
```

It does not need to understand the Tool's internal implementation.

---

# Capability System

Capabilities are stable contracts between Tools.

Examples:

```text
system.info
system.screen_lock
filesystem.read
filesystem.write
vision.face_detection
vision.face_identity
activity.vscode
activity.browser
speech.to_text
llm.reasoning
```

A Tool can:

```text
provide capabilities
require capabilities
optionally require capabilities
```

For example:

```text
Safe Lock

requires:
    vision.face_identity
    system.screen_lock
```

The Safe Lock Tool does not depend on:

```text
InsightFace
ONNX
DeepFace
OpenCV
```

It depends on:

```text
vision.face_identity
```

The Runtime chooses the provider.

---

# Capability Resolution

Multiple Tools can provide the same capability.

```text
vision.face_identity
        │
        ├── InsightFace Provider
        ├── ONNX Provider
        └── Custom Provider
```

A consumer only sees:

```text
vision.face_identity
```

This makes providers replaceable.

Future provider-selection policies may consider:

```text
version
priority
health
availability
platform
performance
configuration
```

---

# Registry

The Registry is responsible for discovery and metadata.

It handles:

```text
Register Tool
Unregister Tool
Find Tool
List Tools
Find Capability Providers
Check Capability Availability
Detect Duplicate Tool IDs
Expose Tool Metadata
```

The Registry does **not** execute Tools.

This separation is intentional:

```text
Registry
    │
    └── What exists?

Execution Engine
    │
    └── What runs?
```

The first implementation will use in-memory state.

Persistent Tool metadata can be added later.

---

# Dependency Resolution

Tools depend on capabilities rather than concrete Tool IDs.

Example:

```text
SafeLock
    │
    ├── vision.face_identity
    └── system.screen_lock
```

The Runtime resolves:

```text
SafeLock
   │
   ├── vision.face_identity
   │       └── Face Identity Provider
   │
   └── system.screen_lock
           └── OS Lock Provider
```

The resolver must eventually support:

```text
Dependency Graphs
Version Constraints
Optional Dependencies
Multiple Providers
Provider Selection
Missing Dependency Detection
Circular Dependency Detection
```

The initial implementation should remain deterministic and small.

---

# Execution Engine

Registration and execution are separate concepts.

```text
Registry
   │
   └── discovers Tools

Execution Engine
   │
   └── executes Tools
```

The Runtime should support operations conceptually similar to:

```text
Execute Tool
Execute Capability
```

The execution boundary must support structured input and output.

The Runtime should not force every Tool into a rigid compile-time schema because Tools are dynamically extensible.

At the same time, the Core should preserve typed runtime concepts such as:

```text
Tool ID
Capability ID
Execution ID
Correlation ID
Errors
Lifecycle State
```

---

# Lifecycle

Lifecycle management belongs to the Runtime.

A Tool may move through states such as:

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
STOPPING
    ↓
STOPPED
```

The Runtime should eventually support:

```text
Start
Stop
Restart
Health Check
Crash Detection
Graceful Shutdown
Dependency-aware Startup
Dependency-aware Shutdown
```

This is particularly important for out-of-process Tools.

---

# In-Process and Out-of-Process

Gulag supports both execution models.

Lightweight components may run inside the Runtime:

```text
Go Runtime
 ├── Scheduler
 ├── Event Bus
 ├── Configuration
 └── Lightweight Tools
```

Heavy or isolated components can run as separate processes:

```text
Go Runtime
 │
 ├── Vision Process
 ├── Speech Process
 ├── LLM Process
 └── External Integration Process
```

The Tool contract remains the same.

The Runtime owns the execution mode.

---

# Messaging

Messaging is a Runtime abstraction.

Tools must not directly depend on a specific transport such as NATS.

The architecture is:

```text
Tool
 │
 ▼
Tool SDK / Contract
 │
 ▼
Runtime
 │
 ▼
Messaging Abstraction
 │
 ├── In-Process
 ├── Unix Socket / IPC
 └── NATS
```

NATS is therefore a **transport implementation**, not the Tool API.

The Core Runtime must be able to run without NATS.

---

# Event System

Events are generic and Runtime-owned.

Example:

```text
tool.started
tool.stopped
tool.failed
activity.vscode.started
vision.face.detected
system.locked
```

The Runtime does not hard-code application-specific events.

An Event contains concepts such as:

```text
Event Name
Timestamp
Source
Correlation ID
Causation ID
Structured Payload
```

Multiple consumers may subscribe to the same event.

For example:

```text
activity.vscode.started
           │
     ┌─────┼─────┐
     │     │     │
     ▼     ▼     ▼
 Storage  Agent  Workflow
```

---

# SDK

The SDK is the primary interface between Tools and the Runtime.

A Tool should be able to use the SDK for:

```text
Execution Context
Events
Capability Requests
Configuration
Health Reporting
Logging
Runtime Services
```

A Tool should not access Runtime internals directly.

The SDK protects the Runtime boundary.

---

# Storage

Storage is a separate abstraction.

The Runtime should not initially be tightly coupled to a specific database.

Potential future storage implementations include:

```text
Filesystem
SQLite
DuckDB
Embedded databases
Remote storage
```

DuckDB is particularly suitable for analytical data such as:

```text
Activity
Telemetry
Workflow Execution
Tool Events
Agent Events
```

Large artifacts should remain filesystem/object-storage concerns.

---

# Installer and Application

The Runtime is part of an actual user-facing application.

The long-term application architecture is:

```text
                 Gulag Application
                        │
             ┌──────────┴──────────┐
             │                     │
       Desktop UI             Go Runtime
       Rust / Slint                │
                                   │
                      ┌────────────┼────────────┐
                      ▼            ▼            ▼
                   Tools        Storage      Services
```

The installer/application layer is responsible for things such as:

```text
Installation
Runtime startup
Component discovery
Configuration
Updates
Optional component installation
Model management
Process supervision
Application shutdown
```

It must not turn the Runtime into a UI-specific component.

---

# Low-Level and System Integration

Gulag's Core may need to interact with the operating system.

Examples:

```text
Process Management
File System
Signals
Environment
CPU / Memory
Application Detection
Screen Lock
System Services
IPC
Network Interfaces
```

These are considered **system integration capabilities**.

They are not special cases inside the Runtime.

For example:

```text
system.process.list
system.screen_lock
system.info
filesystem.read
```

can be normal Tool capabilities.

Go can implement many of these directly through its standard library and platform APIs.

Rust may still be used for specialized native components where it provides a concrete advantage, but Rust is not required for the Core architecture.

---

# Agents

Agents are Runtime-native Tools.

Conceptually:

```text
Agent
 │
 ├── Reasoning
 ├── LLM
 ├── Context
 ├── Memory
 ├── Tools
 └── Execution
```

Example:

```text
Coding Agent
 │
 ├── LLM
 ├── Git
 ├── Filesystem
 ├── Terminal
 ├── Code Search
 └── Test Runner
```

Agents must access other capabilities through the Runtime.

They must not bypass the Runtime.

---

# Workflows

Workflows are Tools that compose capabilities.

Example:

```text
VSCode Activity
       │
       ▼
Activity Timer
       │
       ▼
Daily Summary
       │
       ▼
Notion
```

A workflow may eventually support:

```text
Events
Conditions
Branches
Loops
Timers
Parallel Execution
Agent Decisions
Retries
Failure Handling
```

The Workflow Engine remains a Runtime capability rather than becoming a completely separate platform.

---

# Knowledge

Gulag will eventually maintain contextual knowledge about:

```text
User
Projects
Repositories
Technologies
Tools
Agents
Workflows
Tasks
Preferences
Activity Patterns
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
 └── Project: Gulag
        ├── Go
        ├── Rust / Slint
        └── AI Tools
```

Knowledge is an upper-level system.

It must not make the Core Runtime dependent on an LLM or vector database.

---

# LLM Is Optional

This is a hard architectural requirement.

Gulag must remain functional without:

```text
LLM
Internet
Cloud APIs
Remote Server
NATS
```

For example:

```text
LLM                    ❌
Safe Lock              ✅
Activity Tracking      ✅
Screen Lock            ✅
Scheduler              ✅
OS Integration         ✅
Local Workflow         ✅
System Information     ✅
```

AI enhances the system.

AI does not define the system.

---

# Local-First

The user's machine is the primary execution environment.

The local Runtime owns:

```text
Tools
Agents
Workflows
Models
Files
OS Integration
User Context
Local Knowledge
Activity
Local Events
```

A remote server is optional infrastructure.

The system must continue working when:

```text
Internet is unavailable
Server is unavailable
LLM is unavailable
Remote services are unavailable
```

---

# Remote Architecture

Future versions may contain:

```text
Gulag Client
Gulag Server
```

The Client remains the actual execution environment.

```text
                  USER MACHINE

              ┌─────────────────────┐
              │    Gulag Runtime    │
              │        Go           │
              │                     │
              │ Tools               │
              │ Agents              │
              │ Workflows           │
              │ Models              │
              │ Knowledge           │
              │ OS Integration      │
              └──────────┬──────────┘
                         │
                         │ Optional
                         ▼
              ┌─────────────────────┐
              │    Gulag Server     │
              │                     │
              │ Remote Access       │
              │ Synchronization     │
              │ Remote Services     │
              └─────────────────────┘
```

The Server must never become a mandatory dependency for local execution.

---

# Desktop UI

The first desktop UI is planned using:

```text
Rust
Slint
```

The UI communicates with the Go Runtime through a stable API.

```text
              Rust / Slint
                  UI
                   │
                   ▼
              Runtime API
                   │
                   ▼
              Go Runtime
```

The UI must not access:

```text
Registry internals
Execution internals
Event bus internals
Storage internals
Process manager internals
```

This makes the UI replaceable.

---

# Repository Structure

The project uses a **polyglot monorepo**.

The Core is Go.

The desktop UI is Rust/Slint.

Tools may use multiple languages.

An initial structure is:

```text
gulag/
│
├── core/
│   ├── runtime/
│   ├── registry/
│   ├── capability/
│   ├── execution/
│   ├── lifecycle/
│   ├── events/
│   ├── messaging/
│   ├── storage/
│   └── application/
│
├── sdk/
│
├── protocols/
│
├── tools/
│   ├── system-info/
│   ├── system-summary/
│   ├── filesystem/
│   ├── activity/
│   ├── browser/
│   └── vscode/
│
├── ai/
│   ├── vision/
│   ├── speech/
│   ├── embeddings/
│   └── llm/
│
├── agents/
│
├── workflows/
│
├── ui/
│   └── desktop/
│       ├── Cargo.toml
│       └── src/
│
├── models/
│
├── docs/
│
├── tests/
│
├── go.mod
├── go.sum
└── README.md
```

The exact directory structure may evolve.

The important boundary is:

```text
Go Core
    ≠
Rust UI
    ≠
Tool implementations
```

---

# Technology Direction

## Go

Go is the primary language for the Core.

Expected responsibilities:

```text
Runtime
SDK
Registry
Capability System
Dependency Resolution
Execution Engine
Lifecycle
Event System
Messaging
IPC
Process Management
Storage Integration
Application / Installer
System Integration
```

Go is especially suitable for:

```text
Concurrency
Networking
IPC
Process Management
Services
Cross-platform infrastructure
```

---

## Rust

Rust is used where it provides a concrete advantage.

The primary planned responsibility is:

```text
Desktop UI
Slint
```

Rust may also be used for specialized native Tools where required.

Rust is **not a mandatory dependency of the Core Runtime**.

---

## Python

Python is allowed for workloads where its ecosystem provides a strong advantage:

```text
Machine Learning
Computer Vision
Speech
Research
Model-specific workloads
```

Python components should integrate with Gulag as Tools.

---

# Example: Safe Lock

Safe Lock requires:

```text
vision.face_identity
system.screen_lock
```

It does not depend on a concrete face recognition implementation.

```text
                    Safe Lock
                        │
               ┌────────┴────────┐
               │                 │
               ▼                 ▼
      vision.face_identity   system.screen_lock
               │                 │
               ▼                 ▼
       Face Recognition       OS Lock Tool
```

The Runtime resolves both capabilities.

If the face recognition provider changes:

```text
InsightFace
      ↓
ONNX Provider
      ↓
Another Provider
```

Safe Lock remains unchanged.

---

# Example: Voice Command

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
Intent Resolver
    │
    ▼
system.screen_lock
    │
    ▼
Operating System
```

The intent resolver may use an LLM.

But it does not have to.

Deterministic commands should remain possible without an LLM.

---

# Example: Developer Activity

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

An Agent may independently consume the same event:

```text
activity.vscode.started
        │
        ▼
Productivity Agent
        │
        ▼
Context Update
```

Multiple consumers can react to the same event.

---

# Installation Model

The final product should be distributed as an installable application.

The user should not need to manually install and configure:

```text
Go
Rust
Python
NATS
Databases
AI Models
```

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
Tools are discovered
      ↓
Gulag is ready
```

Optional components and large AI models should be installed separately.

---

# Failure Isolation

A failing Tool must not automatically bring down the entire system.

For example:

```text
Telegram Tool       ❌
        │
        ├── Runtime          ✅
        ├── Activity         ✅
        ├── Safe Lock        ✅
        └── Desktop UI       ✅
```

This becomes especially important for:

```text
Out-of-process Tools
AI Models
External Integrations
Network Services
```

---

# Design Invariants

These rules are fundamental to Gulag.

### 1. Tools depend on capabilities.

```text
Tool → Capability
```

Not:

```text
Tool → Concrete Tool
```

---

### 2. Registry does not execute Tools.

```text
Registry → Discovery
Execution → Execution
```

---

### 3. Runtime owns lifecycle.

Tools implement behavior.

Runtime manages their lifecycle.

---

### 4. Tools do not depend directly on NATS.

```text
Tool
 ↓
SDK
 ↓
Runtime
 ↓
Messaging
 ↓
Transport
```

---

### 5. Agent is a Tool.

```text
Agent = Tool + Reasoning
```

---

### 6. Workflow is a Tool.

```text
Workflow = Tool + Composition
```

---

### 7. LLM is optional.

```text
LLM ≠ Runtime
```

---

### 8. UI is replaceable.

```text
UI ≠ Runtime
```

---

### 9. Server is optional.

```text
Client ≠ Server dependency
```

---

### 10. Tool language is independent from Core language.

```text
Core = Go

Tool = Go / Rust / Python / Other
```

---

### 11. Adding a Tool must not require modifying the Runtime.

This is one of the most important architectural invariants.

---

### 12. Core must work offline.

The Runtime must not require:

```text
Internet
LLM
NATS
Remote Server
```

for basic operation.

---

# What Gulag Is Not

Gulag is not:

* just a chatbot
* just an LLM wrapper
* just an Agent framework
* just a plugin marketplace
* just an automation engine
* just a desktop application
* just a monitoring application
* just a collection of AI models

Gulag is the **runtime that allows these capabilities to coexist as independent components.**

---

# Roadmap

## Phase 1 — Go Runtime Foundation

* [ ] Go module
* [ ] Core Runtime
* [ ] Tool Contract
* [ ] Tool Registry
* [ ] Capability System
* [ ] Dependency Resolver
* [ ] Execution Engine
* [ ] Lifecycle Management
* [ ] Event System
* [ ] Messaging Abstraction
* [ ] SDK
* [ ] Storage Abstraction
* [ ] Example Tools
* [ ] Integration Tests

---

## Phase 2 — Process Architecture

* [ ] In-process Tools
* [ ] Out-of-process Tools
* [ ] Process Supervisor
* [ ] IPC abstraction
* [ ] Health Monitoring
* [ ] Crash Detection
* [ ] Crash Recovery
* [ ] Graceful Shutdown
* [ ] Dependency-aware Startup

---

## Phase 3 — Core Tools

* [ ] System Information
* [ ] Filesystem
* [ ] OS Control
* [ ] Screen Lock
* [ ] Scheduler
* [ ] Activity Tracking
* [ ] Application Detection
* [ ] VSCode Integration
* [ ] Browser Activity

---

## Phase 4 — Desktop Application

* [ ] Rust / Slint UI
* [ ] Runtime API
* [ ] Application Shell
* [ ] Tool Management
* [ ] Runtime Monitoring
* [ ] Configuration UI

---

## Phase 5 — AI

* [ ] Vision Tools
* [ ] Face Detection
* [ ] Face Recognition
* [ ] Speech-to-Text
* [ ] Embeddings
* [ ] LLM Abstraction
* [ ] Local Models
* [ ] Remote Models

---

## Phase 6 — Agents

* [ ] Agent Runtime
* [ ] Coding Agent
* [ ] Research Agent
* [ ] Productivity Agent
* [ ] Context-aware Execution
* [ ] Tool Selection

---

## Phase 7 — Workflows

* [ ] Workflow Engine
* [ ] Conditions
* [ ] Branches
* [ ] Parallel Execution
* [ ] Scheduling
* [ ] Event Triggers
* [ ] Dynamic Workflow Generation

---

## Phase 8 — Knowledge

* [ ] User Knowledge
* [ ] Project Knowledge
* [ ] Long-term Memory
* [ ] Knowledge Graph
* [ ] Context Retrieval
* [ ] Behavior Adaptation

---

## Phase 9 — Remote Platform

* [ ] Gulag Server
* [ ] Remote Access
* [ ] Secure Transport
* [ ] Synchronization
* [ ] Mobile Application
* [ ] Remote UI

---

## Phase 10 — Distribution

* [ ] Linux Packaging
* [ ] Windows Packaging
* [ ] macOS Packaging
* [ ] Raspberry Pi Support
* [ ] Component Management
* [ ] Model Management
* [ ] Auto Update

---

# Current Project Status

The current implementation is being rebuilt around the **Go Runtime architecture**.

The previous Rust Runtime prototype has been rolled back.

The new foundation will establish:

```text
Go Core
 │
 ├── Runtime
 ├── SDK
 ├── Registry
 ├── Capability System
 ├── Dependency Resolution
 ├── Execution
 ├── Lifecycle
 ├── Events
 ├── Messaging
 ├── Storage
 └── Application
```

The desktop UI will remain a separate Rust/Slint project.

The first implementation target is intentionally small.

The first successful end-to-end scenario will be:

```text
Tool A
   │
   ▼
Register
   │
   ▼
Capability
   │
   ▼
Tool B requires Capability
   │
   ▼
Dependency Resolution
   │
   ▼
Execution
   │
   ▼
Event
   │
   ▼
Subscriber
```

This foundation must work without:

```text
NATS
LLM
Internet
Remote Server
Python
Rust Core
```

---

# First Example

The first example Tools are intentionally simple.

## `system.info`

Provides:

```text
system.info
```

Possible output:

```text
OS
Architecture
Hostname
CPU Count
Memory
```

## `system.summary`

Requires:

```text
system.info
```

It must consume the capability rather than importing the implementation of `system.info`.

This proves the core architectural principle:

```text
system.summary
      │
      │ requires
      ▼
system.info
      │
      │ provides
      ▼
system.info capability
```

---

# Philosophy

> **The Runtime should remain stable while the intelligence around it evolves.**

Tools can change.

Models can change.

Agents can change.

Workflows can change.

UIs can change.

External services can change.

Even the LLM can change.

The Runtime remains the stable foundation connecting them together.

---

# End Goal

The long-term goal is for Gulag to evolve with its user.

A user should eventually be able to say:

> "Whenever I start working on this project, track my activity, keep an eye on my focus time, summarize what I accomplished, and put the summary in Notion at the end of the day."

Gulag should be able to:

```text
Understand the request
        ↓
Inspect available capabilities
        ↓
Inspect user/project context
        ↓
Select appropriate Tools
        ↓
Create or modify a Workflow
        ↓
Execute the Workflow
        ↓
Observe results
        ↓
Update context
```

without modifying the Core Runtime.

That is the fundamental idea behind Gulag.

---

# Contributing

Contributions should respect the architectural invariants:

1. Keep Tools decoupled.
2. Prefer capabilities over concrete dependencies.
3. Keep the Runtime generic.
4. Keep heavy workloads isolated.
5. Keep LLM optional.
6. Keep the system local-first.
7. Keep the UI independent from the Runtime.
8. Keep Tool implementation language-independent.
9. Keep interfaces stable.
10. Avoid unnecessary abstraction.

---

# License

License information will be added as the project matures.

---

<p align="center">

**Gulag**

*The Runtime for Personal AI.*

</p>