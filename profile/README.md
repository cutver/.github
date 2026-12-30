<div align="center">

# Cutver

Two-phase release platform for polyglot repositories. Atomic SemVer bumps, fail-closed CI gates, sandboxed WASM plugins, MCP server, and SLSA build provenance.

[cutver.dev](https://cutver.dev) · [cutver/cutver](https://github.com/cutver/cutver) · [Crates.io](https://crates.io/crates/cutver) · [Plugin Registry](https://github.com/cutver/registry) · [Agent Skills](https://github.com/cutver/skills)

</div>

Cutver replaces ad-hoc release scripts with one declarative `cutver.toml` and a strict two-phase lifecycle. Preflights, credentials, gates, and release notes are verified before writing disk; the bump commit can be built, smoked, and attested before tagging and publishing.

## Platform Ecosystem

| Repository | Role |
| :--- | :--- |
| [cutver/cutver](https://github.com/cutver/cutver) | Core CLI, embeddable `cutver-core` Rust crate, and sibling `cutver-mcp` stdio server (21 tools on MCP `2026-07-28`). |
| [cutver/cutver.dev](https://github.com/cutver/cutver.dev) | Official website, documentation, and remote docs MCP server. |
| [cutver/setup](https://github.com/cutver/setup) | GitHub Action installing `cutver` and `cutver-mcp` across Linux, macOS, and Windows with `SHA256SUMS` and opt-in Cosign verification. |
| [cutver/release-pr](https://github.com/cutver/release-pr) | Rolling Release PR GitHub Action built over the two-phase `--json` contract. |
| [cutver/plugins](https://github.com/cutver/plugins) | 8 official first-party plugins (`github-publish`, `gitlab-publish`, `gitea-publish`, `webhook-notify`, `helm-chart`, `calver`, `keepachangelog`, `github-releases`). |
| [cutver/registry](https://github.com/cutver/registry) | Declarative plugin index with capabilities, release URLs, and SHA-256 digests. |
| [cutver/skills](https://github.com/cutver/skills) | Official AI coding agent skills catalog for Cutver 2.x workflows. |
| [cutver/homebrew-tap](https://github.com/cutver/homebrew-tap) & [cutver/scoop-bucket](https://github.com/cutver/scoop-bucket) | Package manager distribution channels for macOS, Linux, and Windows. |

## Core Guarantees

- **Format-preserving edits**: `toml_edit` and byte-span JSON editors preserve comments, indentation, quotes, and key order.
- **Two-phase atomic releases**: `cutver release bump --defer-publish` stops before tagging; `cutver release publish --resume --commit <SHA>` continues past attested `[publish]` steps after a partial failure.
- **Fail-closed prerequisites**: `[preflight]`, `[needs.<phase>]`, `[gates]`, and `[release_notes]` reject missing inputs before mutating the repository.
- **Sandboxed extensibility**: typed `manifest.v1`, `lifecycle.v1`, `changelog.v1`, `versioning.v1`, and `forge.v1` slots over WASM or isolated subprocesses with SHA-256 verification on install and load.
- **Signed supply chain**: SSH-signed release commits and tags, keyless Cosign `SHA256SUMS.bundle`, and SLSA Build Provenance attestations (`actions/attest@v4`).

## Quick CI Integration

For protected branches using rolling Release PRs, use `cutver/release-pr@v1`:

```yaml
- uses: cutver/release-pr@v1
  with:
    token: ${{ secrets.GITHUB_TOKEN }}
```

For manual two-phase release workflows (`workflow_dispatch`), install the CLI with `cutver/setup@v1` and drive the bump and publish steps separately:

```yaml
- uses: cutver/setup@v1
  with:
    plugins: "true"
- run: cutver plugin restore
- run: cutver release bump auto --defer-publish
```

## Contact

| Purpose | Address |
| :--- | :--- |
| General inquiries | `hello@cutver.dev` |
| Security reports | `security@cutver.dev` (or [GitHub Security Advisory](https://github.com/cutver/cutver/security/advisories/new)) |
| Code of conduct | `conduct@cutver.dev` |
| Legal and licensing | `legal@cutver.dev` |

Full guides, CLI references, and configuration specs live at [cutver.dev](https://cutver.dev) and [cutver/cutver](https://github.com/cutver/cutver).
