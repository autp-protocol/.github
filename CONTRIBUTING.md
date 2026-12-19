# Contributing to AUTP

Thank you for your interest in contributing to the **Agent UI Tree Protocol (AUTP)**! This document provides default guidelines for contributing to any repository in the `autp-protocol` organization.

## How to Contribute

### Issues and Proposals
- For bugs, SDK improvements, schema fixes, or actionable tasks, please open an issue in the relevant repository:
  - Protocol specification, JSON Schema, `@autp/protocol`, `@autp/dom`, Python SDK, or Rust crate: [`autp-protocol/autp`](https://github.com/autp-protocol/autp/issues)
  - Local WebSocket Bridge (`@autp/bridge`), MCP server (`@autp/mcp`), or CLI (`@autp/cli`): [`autp-protocol/autp-mcp`](https://github.com/autp-protocol/autp-mcp/issues)
  - Chrome/Edge MV3 extension, Tampermonkey userscript, `@autp/web-runtime`, or Site Recipes (`@autp/recipes`): [`autp-protocol/autp-browser`](https://github.com/autp-protocol/autp-browser/issues)
  - Host SDK (`@autp/host`) and React, Vue, Electron, or Tauri 2 adapters: [`autp-protocol/autp-adapters`](https://github.com/autp-protocol/autp-adapters/issues)
  - Rust native accessibility hosts (`autp-osd`, Windows UIA, Android ADB, macOS AX, Linux AT-SPI2): [`autp-protocol/autp-os`](https://github.com/autp-protocol/autp-os/issues)
  - Static linter (`@autp/linter`), live Web Inspector (`@autp/inspector-ui`), or VS Code extension (`autp-vscode`): [`autp-protocol/autp-devtools`](https://github.com/autp-protocol/autp-devtools/issues)
  - Benchmarks, offline Web apps, evaluation runners, or reproducibility issues: [`autp-protocol/autp-bench`](https://github.com/autp-protocol/autp-bench/issues)
  - Official website and live `@autp/dom` playground: [`autp-protocol/autp-protocol.github.io`](https://github.com/autp-protocol/autp-protocol.github.io/issues)
- Please search existing issues before creating a new one to avoid duplicates.

### Pull Requests
We welcome pull requests across all repositories in this organization. When submitting a PR:
- Fork the repository and create a focused branch
- Follow the repository's existing code style, formatting, and naming conventions
- Include automated unit or integration tests where applicable
- Ensure schema/protocol changes stay synchronized across `schema/ui-tree.schema.json` and the TypeScript, Python, and Rust SDKs
- Update documentation and READMEs as needed
- Link related issues in the PR description

## Getting Started

1. Fork the target repository
2. Clone your fork:
   ```bash
   git clone https://github.com/<your-username>/<repository-name>.git
   ```
3. Create a feature branch:
   ```bash
   git checkout -b my-feature
   ```
4. Make your changes, run the repository's local test suite, and commit:
   ```bash
   git commit -m "feat: concise description of changes"
   ```
5. Push your branch and open a Pull Request

## Development Guidelines

### Protocol & SDK Consistency
- Changes to AUTP v0.1 data structures, Compact DSL syntax, or risk policy semantics should clearly note whether they are backwards-compatible or breaking.
- Changes to the local Bridge wire contract (`docs/bridge-wire-spec.md`) should remain aligned across `autp-mcp`, `autp-browser`, `autp-adapters`, `autp-os`, and `autp-devtools`.
- Preserve deterministic behavior and zero-secret defaults in all benchmark runners, bridge configs, and host examples (load API keys and bridge tokens from environment variables or local discovery files, never commit secrets).

### Security
- Follow security best practices, validate untrusted inputs, and respect host action risk boundaries (`read` / `reversible` / `confirm` / `destructive`).
- Never report security vulnerabilities through public issues or pull requests — see [SECURITY.md](SECURITY.md).

## Code of Conduct

This organization adheres to the [Contributor Covenant Code of Conduct](CODE_OF_CONDUCT.md). By participating, you agree to uphold these standards.

## License

Unless otherwise noted in a specific repository:
- Contributions to **code, SDKs, benchmarks, and JSON Schemas** are dual-licensed under **MIT OR Apache-2.0**.
- Contributions to **protocol specifications (`spec/`)** are additionally governed by the **Open Web Foundation Agreement Version 1.0 (OWFa 1.0)**.
