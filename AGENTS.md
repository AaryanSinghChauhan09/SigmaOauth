# AGENTS.md

## Build & Test

```sh
cargo build
cargo test
cargo clippy -- -D warnings
cargo fmt --check
```

## Rules

- No `unsafe` code.
- No hardcoded secrets — env vars or secret manager only.
- Fail-fast errors; secure defaults.
- Single `main` branch; feature branches only for work needing tests.
- Tests follow AAA pattern.
- NO DEMO & NO STUB — replace the scaffold with real working code.
- SigmaOS identity only.

## Repository Skill

- Read `~/.agents/skills/sigmaos-universal-component-maintenance/SKILL.md` before changing code, tests, or manifests.
