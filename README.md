<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./hero-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./hero-light.svg" />
  <img src="./hero-dark.svg" width="100%" alt="Prrishat Sharma, Systems Architect and Full-Vertical Engineer" />
</picture>

> Engineering across the full computational vertical from bare-metal runtimes and OS internals to autonomous agent control planes and high-frame-rate interfaces. Active production repositories are private by default.

## Core Architecture

### Systems and Low-Level Runtimes
- Memory-bounded native services, workers, and IPC bridges in `C`, `C++`, `Rust`, and `C#`.
- Deterministic lifecycle control across Linux, POSIX sockets, Win32, and persistent `systemd` daemons.
- Lean compiled binaries engineered around explicit ownership, bounded memory footprints, and predictable latency.

### Native Mobile and OS Internals
- Production mobile systems built on `Flutter`, `Dart`, and native `Android SDK / NDK` bridges.
- Deep platform integration: Accessibility Service package interception, ADB telemetry, and OEM-resilient background isolates.
- Hardware-accelerated rendering via Skia and Impeller tuned for frame-budget consistency.

### Autonomous Agent Infrastructure
- Model-agnostic `MCP` servers (`stdio` and local HTTP) orchestrating multi-agent workflows without vendor lock-in.
- Deterministic pre-release gates: static AST contract auditing, local SQLite and DuckDB state graphs, and isolated Docker sandboxes.
- High-throughput `Python` and `Node.js` media pipelines integrating `FFmpeg` mastering and serverless GPU batch workers.

### Web Runtimes and Kinetic Interfaces
- High-contrast, tokenized dark interfaces built in `TypeScript`, `React 19`, `Next.js`, and Tailwind CSS.
- Vector compositors, canvas/SVG renderers, and physics-driven motion via `GSAP` and Framer Motion.

## Technical Matrix

| Layer | Primary Stack & Focus |
| --- | --- |
| **Core Systems** | `C` `C++` `Rust` `C#` (RAII lifetimes, native IPC, minimal dependencies) |
| **Mobile & Kernel** | `Flutter` `Dart` `Android NDK` `ADB` (Accessibility hooks, persistent isolates) |
| **Agent & Data** | `Python` `MCP` `DuckDB` `SQLite` (AST verification, hybrid context indexing) |
| **Web & Rendering** | `TypeScript` `React 19` `Next.js` `Skia` `GSAP` (Tokenized UI, 8ms frame budgets) |
| **Infrastructure** | `Docker` `Linux` `Firebase` `GCP` `Git` (Sandboxed builds, serverless GPU) |

## Engineering Standards

- **Controlled execution:** Explicit failure domains, bounded allocations, and measurable runtime overhead.
- **Verification before release:** Automated static analysis, contract validation, and clean-room integration suites.
- **Private repositories:** Active commercial applications, mobile internals, and studio pipelines remain private.

---

<sub>Prrishat Sharma, Systems Architecture and Core Engineering.</sub>
