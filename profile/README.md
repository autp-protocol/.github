<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/autp-logo-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/autp-logo-light.svg" />
    <img src="assets/autp-logo-light.svg" alt="AUTP — Agent UI Tree Protocol" width="76" />
  </picture>
</p>

<h1 align="center">Agent UI Tree Protocol (AUTP)</h1>

<p align="center">
  An open, transport-agnostic, framework-agnostic protocol for semantic UI perception and safe node-scoped actions by LLM agents
</p>

<p align="center">
  <a href="https://github.com/autp-protocol/autp/blob/main/spec/autp-v0.1.md">Specification</a> ·
  <a href="https://github.com/autp-protocol/autp/blob/main/schema/ui-tree.schema.json">JSON Schema</a> ·
  <a href="https://github.com/autp-protocol/autp#packages">SDKs</a> ·
  <a href="https://github.com/autp-protocol/autp-bench">Benchmarks</a> ·
  <a href="https://github.com/autp-protocol/.github/blob/main/CONTRIBUTING.md">Contributing</a> ·
  <a href="https://github.com/autp-protocol/.github/blob/main/CODE_OF_CONDUCT.md">Code of Conduct</a>
</p>

<p align="center">
  <strong>English</strong> · <a href="https://github.com/autp-protocol/.github/blob/main/profile/README.zh-CN.md">简体中文</a>
</p>

---

The **Agent UI Tree Protocol (AUTP)** lets pure-text LLM agents and external harnesses perceive live application UI state and execute node-scoped semantic actions safely — without relying on brittle CSS selectors or pixel-guessing screenshots.

AUTP bridges real-time tree perception and typed domain actions through a token-efficient **Compact DSL** (`# AUTP/0.1 rev=N`), **revision-guarded dispatch** (`expectedRevision`), explicit **action risk classes** (`read` / `reversible` / `confirm` / `destructive`), and **three-tier progressive adoption** — from zero-framework HTML/ARIA compilation (Level 0) to domain semantic overrides (Level 1) and lazy virtualized providers with optional node-local visual capture (`ui.capture`, Level 2).

## Getting Started

- Read the [AUTP v0.1 Specification](https://github.com/autp-protocol/autp/blob/main/spec/autp-v0.1.md) and machine-validated [JSON Schema](https://github.com/autp-protocol/autp/blob/main/schema/ui-tree.schema.json)
- Start building with our multi-language SDKs:
  - **TypeScript / JavaScript**: [`@autp/protocol`](https://github.com/autp-protocol/autp/tree/main/packages/protocol) and [`@autp/dom`](https://github.com/autp-protocol/autp/tree/main/packages/dom) (npm / JSR)
  - **Python**: [`autp`](https://github.com/autp-protocol/autp/tree/main/python) (PyPI, zero dependencies)
  - **Rust**: [`autp`](https://github.com/autp-protocol/autp/tree/main/rust) (crates.io)
- Evaluate GUI agent paradigms and reproduce benchmark results with [AUTP-Bench](https://github.com/autp-protocol/autp-bench)

## Project Structure

- [`autp`](https://github.com/autp-protocol/autp) — AUTP v0.1 protocol specification, canonical JSON Schema, zero-framework Level 0 DOM/ARIA compiler (`@autp/dom`), and TypeScript, Python, and Rust SDKs
- [`autp-bench`](https://github.com/autp-protocol/autp-bench) — Reproducible, interface-controlled dual-track GUI agent benchmark (Desktop & Web tracks), offline local Web apps, evaluation runners, and publication snapshots
- [`.github`](https://github.com/autp-protocol/.github) — Organization profile, community health guidelines, security policy, and default issue/PR templates

### Ecosystem & Reference Implementations

- [Tano](https://github.com/Dramwig/Tano) — Multi-pane desktop workbench serving as the reference host application for AUTP Level 0–2 adoption and the AUTP-Bench Desktop track

## Key Capabilities

- **Token-Efficient Compact DSL**: Encodes live semantic UI trees with ephemeral short refs (`[n1]`, `[n2]`), primitive state, legal actions, and lazy drill-down (`*hasMore`) in a fraction of raw DOM/AXTree tokens.
- **Zero-Framework Level 0 Adoption**: [`@autp/dom`](https://github.com/autp-protocol/autp/tree/main/packages/dom) compiles accessible HTML/ARIA out of the box with 4 zero-JS attributes (`data-autp-id`, `data-autp-risk`, `data-autp-ignore`, `data-autp-redact`) and active portal/dialog discovery.
- **Safety & Optimistic Concurrency**: Every action declares a risk class enforced by the host policy engine, and every mutation can be guarded with `expectedRevision` to reject stale-state execution.
- **Transport-Agnostic Primitives**: Four core methods (`ui.capabilities`, `ui.inspect`, `ui.query`, `ui.act`) plus optional `ui.capture` visual fallback, cleanly mappable to MCP tools, JSON-RPC 2.0, or in-process bridges.

## Contributing

We welcome contributions across the specification, SDKs, adapters, and benchmarks! Please review our [Contributing Guide](https://github.com/autp-protocol/.github/blob/main/CONTRIBUTING.md) before opening an issue or pull request.

We follow the [Contributor Covenant Code of Conduct](https://github.com/autp-protocol/.github/blob/main/CODE_OF_CONDUCT.md) and expect all community members, maintainers, and contributors to uphold these standards. To report a security vulnerability privately, see our [Security Policy](https://github.com/autp-protocol/.github/blob/main/SECURITY.md).

## Licensing & About

- **Code, SDKs, Benchmarks, and JSON Schema**: Dual-licensed under `MIT OR Apache-2.0`.
- **Protocol Specifications (`spec/`)**: Licensed under the Open Web Foundation Agreement Version 1.0 (`OWFa 1.0`), granting a perpetual, royalty-free patent license for compliant independent implementations.

AUTP is initiated by JiuyeTongqu (Shenzhen) Technology Co., Ltd. (lead developer: Zixi Wang, [@Dramwig](https://github.com/Dramwig)) and is open to contributions from the entire community.
