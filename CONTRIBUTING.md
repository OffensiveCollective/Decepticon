# Contributing to Decepticon

Thank you for your interest in contributing to Decepticon! Whether you're a security researcher, AI engineer, or documentation enthusiast, we welcome your contributions.

## First-Time Contributors

This repository is Offensive Collective's fork of [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon). The original project has its own contributor approval process. Approval from one project does not imply approval by the other.

The inherited vouch system and its automated checks remain unchanged. Do not bypass these checks or assume that a maintainer has approved a contribution. While the fork's Discussions feature is unavailable, prospective first-time contributors should contact **offensivecollective@protonmail.com** with the subject `Decepticon contribution inquiry` and a brief, non-sensitive proposal written in their own words. Wait for a maintainer to clarify the applicable process before opening a pull request. Email contact alone is not vouch approval.

If a vouch request category is available in this fork, follow its instructions and wait for an authorized maintainer to review the request. The upstream [Vouch Request process](https://github.com/BitterSecurity/Decepticon/discussions/new?category=vouch-request) is for contributions to BitterSecurity's project; do not use it to request approval for work on this fork.

AI-assisted contributions remain subject to the [AI assistance rules](#working-with-ai-assistants). Vouch requests must be written by the human contributor, and there is no guaranteed turnaround.

## Getting Started

### Prerequisites

- Python 3.13+
- Docker & Docker Compose v2
- Node.js 22+ (for CLI client)
- [uv](https://docs.astral.sh/uv/) (Python package manager)

### Development Setup

```bash
# The benchmark suite uses git submodules (xbow-validation-benchmarks,
# MHBench). Clone with --recursive to fetch them; they are optional —
# the main tool builds and runs without them.
git clone --recursive https://github.com/OffensiveCollective/Decepticon.git
cd Decepticon

# Start with hot-reload (builds Docker images + watches for source changes)
make dev

# In a separate terminal — open the interactive CLI
make cli-dev
```

### Running Tests & Linting

```bash
make test          # Run pytest inside container
make test-local    # Run pytest locally (requires: uv sync --dev)
make lint          # Lint + typecheck locally
make lint-fix      # Auto-fix lint issues
```

## How to Contribute

### Reporting Bugs

Report vulnerabilities [privately](SECURITY.md). For ordinary defects, use
the [fork's public bug form](https://github.com/OffensiveCollective/Decepticon/issues/new?template=bug_report.yml) when enabled. If Issues is unavailable, email **offensivecollective@protonmail.com** with a brief, non-sensitive support inquiry.
Include the installed version, channel, platform and upgrade history. Use
synthetic reproduction steps. If available, preview `doctor --share` locally
and review each field before posting. Never attach raw logs or environment files.

### Maintainer triage

New reports start with `needs-triage`. The triager records the next decision,
asks a willing owner to accept assignment and adds an area label. Use the
assignee for ownership, not the reporter by default. Remove `needs-triage`
only after recording a disposition:

- Priority: `P0` (urgent safety or data loss), `P1` (major disruption),
  `P2` (ordinary defect), `P3` (improvement).
- Status: `needs-evidence`, `confirmed`, `blocked` (link the dependency),
  or `needs-verification`. Replace the previous status as evidence changes.
- Release: `release-blocker` for an identified candidate, `merged-unreleased`
  for source only, `released` only with a published version and evidence.
- Area and platform as applicable: `cli`, `desktop`, `storage`, `privacy`,
  `github_actions`, `documentation`, `windows`, `macos`, `linux`, `arm64`.

Link a replacement before retiring a draft. A closed PR is not proof of a fix.
Do not put private incident details into public labels or comments.

### Suggesting Features

Use the [fork's Feature Request](https://github.com/OffensiveCollective/Decepticon/issues/new?template=feature_request.yml) issue template when Issues is enabled. Otherwise, send a concise, non-sensitive proposal to the official email address. Use the original project's contribution process for upstream requests.

### Submitting Pull Requests

1. **Fork** the repository and create your branch from `main`.
2. **Write code** following the conventions below.
3. **Test** your changes — ensure `make lint` and `make test-local` pass.
4. **Commit** with clear, descriptive messages using [Conventional Commits](https://www.conventionalcommits.org/) format:
   - `feat(scope):` — new feature
   - `fix(scope):` — bug fix
   - `docs:` — documentation only
   - `chore:` — maintenance
   - `refactor:` — code restructuring
5. **Do not edit [CHAGELOG.md](CHAGELOG.md) by hand.** The changelog is
   generated from merged PRs by `scripts/changelog/sync.py` in an ordinary
   sync or release PR. Add `skip-changelog` to opt out. Maintainers curate
   entries into a dated section at release.
6. **Open a PR** against `main` with a clear description of what and why.

## Code Conventions

- **Python**: Pydantic v2, Ruff for formatting/linting, basedpyright for type checking
- **Line length**: 100 characters
- **Imports**: Absolute imports, public API re-exported through `__init__.py`
- **Logging**: `from decepticon_core.utils.logging import get_logger; log = get_logger("module.sub")`
- **Runtime knowledge skills**: `packages/decepticon/decepticon/skills/**/SKILL.md`
- **External CLI wrapper skills**: see [external-agent integration](docs/integrations/external-agents.md)
- **CLI (TypeScript)**: Ink.js components in `clients/cli/src/`

## Project Structure

```
packages/            Python core, framework, and SDK packages
clients/launcher/    Go launcher (installed decepticon command)
clients/cli/         Ink.js terminal UI (TypeScript)
clients/shared/      Shared TypeScript streaming support
benchmark/           Benchmark harnesses and adapters
containers/          Dockerfiles
config/              Runtime configuration
scripts/             Installer and utilities
docs/                Current guides and historical records (see docs/README.md)
```

See [the documentation index](docs/README.md) for maintained entry points and
the distinction between runtime knowledge and external-agent CLI wrappers.

## Authoring Skills

Every `packages/decepticon/decepticon/skills/**/SKILL.md` file must
conform to the schema in [docs/skill-schema.md](docs/skill-schema.md).
Before opening a PR, run `make audit-skills` locally and fix any
reported violations. CI runs the same check on every PR.

For the historical cleanup of skills that pre-dated the schema, see
[archived Phase 0 process](docs/archive/skill-cleanup/process.md). New
authors writing skills against the schema do not need to read the
cleanup process — only the schema doc.

## Working with AI assistants

If any material part of your contribution was produced with an AI
coding agent (Claude, Codex, Copilot, Cursor, etc.), read
[CONTRIBUTING_AGENT.md](CONTRIBUTING_AGENT.md) before opening a PR. It
restates a few [docs/COWORK.md](docs/COWORK.md) rules in their
AI-contributor framing and adds a short self-review checklist. The
checklist is not enforced by CI; it is the bar a maintainer reviews
against.

## Architecture decisions

Non-obvious architectural decisions — middleware composition order,
sandbox transport mechanism, C2 framework selection, network-isolation
invariants — are recorded as numbered, append-only ADRs under
[docs/adr/](docs/adr/). See [docs/adr/README.md](docs/adr/README.md)
for when to write one and the format. If your PR depends on or reverses
an architectural decision, link the ADR from the PR description.

## Releases

Maintainers: see [RELEASE.md](RELEASE.md) for the versioning model and the release process.

## Security

If you discover a security vulnerability, please follow our [Security Policy](SECURITY.md) instead of opening a public issue.

## License

By contributing, you agree that your contributions will be licensed under the [Apache License 2.0](LICENSE).
