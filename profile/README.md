<div align="center">

# Cutver

Two-phase release platform for polyglot repositories. Declarative bumps, signed gates, changelogs, and verified publishing across CLI, CI, and MCP.

[cutver.dev](https://cutver.dev) · [cutver/cutver](https://github.com/cutver/cutver) · [Crates.io](https://crates.io/crates/cutver) · [Plugin Registry](https://github.com/cutver/registry) · [Agent Skills](https://github.com/cutver/skills)

</div>

Cutver replaces ad-hoc release scripts with one `cutver.toml` and a two-phase lifecycle. Before touching disk, Cutver checks preflights, credentials, signed gates, and release notes. The release commit can be built, tested, and attested before anyone tags or publishes it.

## Ecosystem

| Project | Role |
| :--- | :--- |
| [cutver/cutver](https://github.com/cutver/cutver) | Core CLI, embeddable engine crate, and `cutver-mcp` server for coding agents. |
| [cutver.dev](https://cutver.dev) | Official website, guides, references, and remote docs MCP server. |
| [cutver/setup](https://github.com/cutver/setup) | GitHub Action that installs, caches, and verifies `cutver` and `cutver-mcp` across Linux, macOS, and Windows runners. |
| [cutver/release-pr](https://github.com/cutver/release-pr) | GitHub Action for rolling Release PRs built on Cutver's two-phase lifecycle. |
| [cutver/plugins](https://github.com/cutver/plugins) | Official first-party plugins extending Cutver across forges, changelogs, manifests, versioning, and checks. |
| [cutver/registry](https://github.com/cutver/registry) | Declarative catalog of verified Cutver plugins, capabilities, and release integrity digests. |
| [cutver/skills](https://github.com/cutver/skills) | Official AI coding agent skills for Cutver release workflows, gates, changelogs, and plugins. |
| [cutver/homebrew-tap](https://github.com/cutver/homebrew-tap) & [cutver/scoop-bucket](https://github.com/cutver/scoop-bucket) | Official package manager channels for macOS, Linux, and Windows. |

## Core guarantees

Manifest edits preserve comments, indentation, quoting, and key order, so release diffs only touch the version values you declared.

Releases run in two explicit phases. `cutver release bump --defer-publish` stops after the release commit, and `cutver release publish --resume --commit <SHA>` continues past attested publish steps after a partial failure.

Checks fail closed. Preflights, required credentials, release notes, and declared gates reject missing or invalid inputs before Cutver mutates repository state or publishes artifacts.

Extensions stay isolated and verifiable. Plugins run behind declared capabilities and explicit permissions, with integrity digests verified on install and load.

Supply-chain proofs travel with each release. Release commits, tags, gate verdicts, checksums, and build provenance are signed and verifiable before promotion.

## Quick CI integration

For protected branches using rolling Release PRs, use `cutver/release-pr@v1`:

```yaml
- uses: cutver/release-pr@v1
  with:
    token: ${{ secrets.GITHUB_TOKEN }}
```

For manual two-phase release workflows (`workflow_dispatch`), install the CLI with `cutver/setup@v1` and run the bump and publish steps separately:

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
