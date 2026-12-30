# Cutver Ecosystem Governance

This document defines how decisions, releases, permissions, and plugin registry entries are governed across the `cutver` GitHub organization. Technical invariants for the engine live in [CONTRACT.md](https://github.com/cutver/cutver/blob/main/CONTRACT.md). Versioning rules live in [versioning-policy.md](https://github.com/cutver/cutver/blob/main/docs/reference/versioning-policy.md).

## Scope and repositories

| Repository | Purpose | Release cadence |
| :--- | :--- | :--- |
| `cutver/cutver` | CLI (`cutver`), release engine (`cutver-core`), plugin contract (`cutver-pdk`), and MCP server (`cutver-mcp`) | Primary SemVer (`vX.Y.Z`); crates on independent `0.x` schedules |
| `cutver/plugins` | Official first-party WebAssembly plugins | Independent `<plugin>-vX.Y.Z` tags |
| `cutver/registry` | Plugin catalog TOMLs and generated `plugins/index.json` | Continuous via validated PRs |
| `cutver/setup` | GitHub Action installing verified `cutver` and `cutver-mcp` binaries | Independent SemVer + moving major tag |
| `cutver/release` | Composite GitHub Action wrapping release steps | Independent SemVer + moving major tag |
| `cutver/release-pr` | Rolling Release PR GitHub Action over the two-phase `--json` contract | Independent SemVer + moving major tag |
| `cutver/skills` | Agent skills for Cutver workflows | Independent rolling Release PR |
| `cutver/homebrew-tap` | Official Homebrew tap formula | Updated on `cutver` releases |
| `cutver/scoop-bucket` | Official Scoop bucket manifest | Updated on `cutver` releases |
| `cutver/cutver.dev` | Documentation website and setup prompt | Continuous deployment |
| `cutver/.github` | Organization profile, default PR/issue templates, and this governance document | Continuous |

## Roles and authority

| Role | Current holders | Authority |
| :--- | :--- | :--- |
| Maintainer | [`@Row0902`](https://github.com/Row0902) (founder) | Merges PRs, sets scope boundaries, cuts releases, publishes crates.io packages, manages org settings and registry tiers |
| Trusted Reviewer | None yet (open) | Reviews PRs in assigned areas, triages issues, and recommends readiness for merge |
| Contributor | Anyone submitting an issue, PR, or plugin entry | Proposes changes, writes code/docs/tests, and participates in RFC/ADR discussions |

### Adding and stepping down as a maintainer

A contributor may be invited to become a maintainer after a sustained track record of merged pull requests, accurate reviews aligned with `CONTRACT.md`, and demonstrated respect for scope boundaries across at least one release cycle. GitHub two-factor authentication (2FA) is mandatory for all maintainers and trusted reviewers.

Maintainers who step back from active work move to emeritus status voluntarily, or after six months of inactivity without notice so repository permissions stay least-privilege.

## Decision making

Routine bug fixes, documentation updates, and refactors that stay inside existing contracts proceed through a normal pull request with green CI and one maintainer review.

Changes that add or remove a capability, CLI verb, config table, JSON schema field, MCP tool, or cross-repository contract require a written ADR or RFC under `cutver/cutver/docs/adr/` or `cutver/cutver/docs/rfcs/` before implementation merges.

When the project has multiple active maintainers, non-trivial decisions use lazy consensus with a 72-hour review window on the PR or issue. Any maintainer may raise a technical objection citing concrete evidence or a clause of `CONTRACT.md` (including Pillar VII.1 scope boundaries: GitHub is a channel rather than core identity, the engine carries no provider SDK, and plugins extend typed capability slots). Unresolved disagreements are settled by the project founder (`@Row0902`) with the rationale recorded in the ADR or PR thread.

## Release and compatibility policy

Major, minor, and patch rules follow the [Ecosystem Versioning Policy](https://github.com/cutver/cutver/blob/main/docs/reference/versioning-policy.md). Key governance constraints:

- **Two-release deprecation window**: Under `CONTRACT.md` Pillar VII.2, a public CLI flag, config key, or contract field is never removed in the release that deprecates it. `PROTOCOL_VERSION` changes follow the explicit single-version rule in `plugin-compatibility.md`.
- **API and machine contract gates**: `cutver-core` and `cutver-pdk` public surfaces are pinned in `api-signatures.txt`; CLI machine outputs hold `schemaVersion: 1` until a breaking major release.
- **Release and crates.io authority**: Only maintainers with repository and registry credentials may push release tags, promote container digests, or run `cargo publish`. Cross-repository releases ship in dependency order: `cutver-pdk`, `cutver-core`, `cutver`, `plugins` and `registry`, GitHub Actions, and `skills`.

## Plugin registry governance

Entries in `cutver/registry` are classified into three tiers:

| Tier | Criteria |
| :--- | :--- |
| `official` | Maintained inside `cutver/plugins` under Cutver org CI, pinned toolchain, and release review |
| `verified` | Third-party plugin whose source repository is public, uses reproducible CI releases, has no undocumented network or filesystem scope, and passed maintainer review |
| `community` | Third-party plugin passing automated validation (`scripts/validate.py --index`), HTTPS release URLs, and valid SemVer entries |

All registered plugins must satisfy three baselines:

1. Every `[[release]]` entry pins a 64-character lowercase SHA-256 digest generated by CI, never from an unverified local build.
2. Plugins declare only the capabilities (`manifest.v1`, `lifecycle.v1`, `changelog.v1`, `versioning.v1`, `forge.v1`) they actually implement and contain no hidden telemetry.
3. Entries must keep `plugins/index.json` sorted and synchronized with `plugins/*.toml`.

A maintainer may immediately revert a registry entry or yank a release if a binary fails integrity checks, abuses permissions beyond its documentation, or carries a confirmed security defect. Restoration requires a patched release and a fresh SHA-256 digest.

## Security and conduct

Report vulnerabilities privately through the [GitHub Security Advisory form](https://github.com/cutver/cutver/security/advisories/new) described in [SECURITY.md](https://github.com/cutver/cutver/blob/main/SECURITY.md), or email `security@cutver.dev` if you cannot use the form. Do not open public issues or pull requests for undisclosed security defects.

All participants across issues, pull requests, and reviews are expected to keep feedback technical, factual, and respectful. Critique ideas, designs, and diffs directly without attacking people. Maintainers may lock threads, remove abusive comments, or restrict access for repeated violations. Report conduct concerns privately to `conduct@cutver.dev`.

For general organization inquiries email `hello@cutver.dev`; for legal or licensing inquiries email `legal@cutver.dev`.
