<div align="center">

# Cutver

**Universal, format-preserving release orchestration engine. Every project, every language.**

[Documentation](https://github.com/cutver/cutver#documentation) • [Crates.io](https://crates.io/crates/cutver) • [GitHub Actions](https://github.com/cutver/setup)

---

</div>

Cutver is a standalone release engineering ecosystem designed to eliminate fragile bash scripts, heavyweight runtimes, and manual version errors from CI/CD pipelines. It delivers surgical version synchronization across polyglot manifests, byte-preserving edits, fail-safe preflight verification, and dynamic MiniJinja release notes.

### 📦 Core Projects & Ecosystem

| Repository | Description | Status |
| :--- | :--- | :---: |
| **[cutver/cutver](https://github.com/cutver/cutver)** | Standalone, format-preserving release engine written in Rust. Two-phase atomic transactions, MiniJinja release notes, and polyglot manifest sync. | [![Crates.io](https://img.shields.io/crates/v/cutver.svg?logo=rust&color=orange)](https://crates.io/crates/cutver) |
| **[cutver/setup](https://github.com/cutver/setup)** | Official GitHub Action to install, cache, and expose the Cutver CLI across Linux, macOS, and Windows runners. | [![Release](https://img.shields.io/github/v/release/cutver/setup?logo=github&color=blue)](https://github.com/cutver/setup) |
| **[cutver/release](https://github.com/cutver/release)** | Official GitHub Action orchestrating preflight checks, automated SemVer bumping, changelog updates, and release artifact export. | [![Release](https://img.shields.io/github/v/release/cutver/release?logo=github&color=blue)](https://github.com/cutver/release) |
| **[cutver/skills](https://github.com/cutver/skills)** | Autonomous procedural agent skills and harnesses for release engineering, audit, and dispatch. | `WIP` |

---

### 🛡️ Core Guarantees

- **Zero Runtime Dependencies**: Native precompiled binaries for Linux (GNU/Musl), macOS (Apple Silicon/Intel), and Windows. No Node.js runtime, Python interpreters, or CI bloat.
- **Byte-Preserving Surgical Edits**: Custom byte-span scanner for JSON and `toml_edit` for TOML. Comments, quotes, indentation, and key order are 100% preserved.
- **Fail-Safe Preflight**: Process-tree termination (`SIGKILL`) prevents hung tasks before any write occurs.
- **Dynamic Release Notes**: Powered by MiniJinja with rich context injection (contributors, commits, categorizations, diff links).
- **First-Party GitHub Actions**: Drop-in `cutver/setup@v1` and `cutver/release@v1` for 2-line CI/CD onboarding.

---

### 🚀 Getting Started

Add Cutver to your GitHub Actions release workflow:

```yaml
name: Release

on:
  push:
    branches: [main]

permissions:
  contents: write
  id-token: write

jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with:
          fetch-depth: 0

      - name: Setup Cutver CLI
        uses: cutver/setup@v1

      - name: Run Cutver Release
        uses: cutver/release@v1
        with:
          bump: auto
```

For full documentation and local CLI usage, visit **[cutver/cutver](https://github.com/cutver/cutver)**.
