# Supported Checks

RepoPulse produces a 100-point score from core checks and adds advisory recommendations from supplemental checks.

The default score is 100 points. Projects can customize scored check weights or disable checks with `.repopulse.yml`.

## Scope of heuristics

| Stronger today | Weaker / advisory |
|---|---|
| Python package layouts (`pyproject.toml`, pytest, tox/nox/hatch) | Ecosystems without our markers (scores can look “low” unfairly) |
| JS/TS (`package.json` scripts, jest/vitest) | Custom CI without common runner tokens |
| Multi-package roots (`packages/`, `apps/`, pnpm/nx/turbo workspaces) | Very unusual monorepo layouts |
| File-name sensitive-file detection | Full secret scanning (out of scope) |

Checks stay **content-light** on purpose: deterministic, offline-friendly, no network inside check modules.

## Profiles

Named profiles apply ready-made `weights`, optional `disabled_checks`, and `fail_under` in `.repopulse.yml`:

```yaml
profile: strict
```

| Profile | fail_under | Notes |
|---|---:|---|
| `strict` | 85 | CI gate preset; tests and GitHub Actions at 20 each. |
| `library` | 75 | Higher tests/license; lower activity; `package_scripts` weight 0. |
| `docs` | 70 | README at 35; `package_scripts` weight 0. |
| `release` | 90 | Release readiness; tests 25, Actions 20, license 15. |

Overrides when a profile is set:

- `weights`: merge over the profile (your keys win).
- `disabled_checks`: your list replaces the profile list.
- `fail_under`: your value replaces the profile threshold.

Weight `0` keeps the check in the report but zeros its score contribution. Omitting `profile` leaves empty defaults (unchanged behavior). See [USAGE.md](../USAGE.md) and `examples/profiles/`.

## Core Scored Checks

| Check | Points | What It Looks For |
|---|---:|---|
| README Quality | 20 | README file, clear description, installation, usage, features, and tech stack. |
| License | 10 | Root license file: `LICENSE`, `LICENSE.md`, `LICENSE.txt`, `LICENCE*`, `COPYING`, etc. |
| .gitignore | 10 | `.gitignore` plus common patterns such as `.env`, caches, dependencies, and build outputs. |
| Tests | 15 | Test directories/files, framework signals (pytest, jest, vitest, …), a package/pyproject test command, **or** a CI workflow that runs a known test step. |
| GitHub Actions | 15 | Workflows that run tests and quality tools (lint/format/type-check). |
| Recent Activity | 10 | Recent `pushed_at` timestamp from GitHub. |
| Sensitive Files | 10 | Common sensitive names (`.env`, keys, credentials). Under `tests/` / `examples/` → warn (fixtures); at repo root/src → fail. |
| Project Structure | 5 | Package/`src`/`packages`/`apps` layout; monorepo roots get a higher clutter allowance; common OSS root docs ignored; no committed build artifacts. |
| Package Scripts | 5 | Node scripts, Python tooling/task sections, or project metadata (`pyproject` / `package.json` / requirements). Metadata alone can pass softly. |

## Advisory Checks

Advisory checks currently use `max_score=0`. They do not change the 100-point score, but they add recommendations.

| Check | What It Looks For |
|---|---|
| Dependencies | Manifest, lockfile, and optional Dependabot/**Renovate**. Lockfile alone is a pass with an optional update-bot tip. |
| Security Baseline | `SECURITY.md`, Dependabot, CodeQL and other scanners (Trivy, Semgrep, gitleaks, …). Per-gap recommendations. |

## Sensitive File Safety

RepoPulse checks sensitive file **names** only. It does not print sensitive file contents.

- **Production paths** (e.g. root `.env`): fail and recommend removal + credential rotation.
- **Fixture paths** (`tests/`, `examples/`, `fixtures/`, …): warn with reduced score; recommend confirming values are dummy data.

## README Quality Scoring

| Signal | Points |
|---|---:|
| README exists | 8 |
| Clear description | 3 |
| Installation section | 3 |
| Usage section | 3 |
| Features section | 2 |
| Tech stack section | 1 |

## Activity Scoring

| Last Push | Points |
|---|---:|
| Last 30 days | 10 |
| Last 6 months | 7 |
| Last year | 4 |
| More than a year | 1 |
| Unknown | 0 |

## Tests Scoring

Content-light heuristics only (no network, no test execution). Max remains 15.

| Condition | Points | Status |
|---|---:|---|
| Test dir/files **and** a test command/config | 15 | pass |
| Test dir **and** files **and** framework signal (e.g. conftest), no command file | 13 | pass |
| Test dir **and** files, no command/framework | 12 | warn |
| Only dir **or** only files | 7 | warn |
| Framework config only (no test files) | 4 | warn |
| Nothing | 0 | fail |

**Signals considered:**

- Directories: `tests/`, `test/`, `__tests__/`, `spec/`
- Files: `test_*`, `*_test.py`, `*.test.*`, `*.spec.*`
- Command/config files: `pytest.ini`, `tox.ini`, `noxfile.py`, `hatch.toml`, `jest.config.*`, `vitest.config.*`, `phpunit.xml`, …
- Python pyproject markers: `pytest`, `[tool.pytest…]`, `[tool.tox]`, `[tool.nox]`, `[tool.hatch]`, `[tool.coverage]`, `[tool.poe]`, …
- Node: `scripts.test` in package.json; runners `jest`, `vitest`, `mocha`, `ava`, `node:test`, …

## GitHub Actions Scoring

Only `.yml` and `.yaml` files directly inside `.github/workflows/` count. Markdown notes, disabled files and nested examples are ignored. Max remains 15.

Scoring uses **workflow content** first, then **basename hints** (`tests.yaml`, `run-tests.yml`, `ci.yml`, …) and CI plumbing (setup actions, PR/push triggers).

| Condition (simplified) | Points (typical) |
|---|---:|
| Content tests + quality | 15 |
| Content tests + setup/triggers | 13 |
| Content tests only | 12 |
| Quality + test-named workflow | 13 |
| Quality + setup + PR/push | 12 |
| Quality only / thin CI | 8–11 |
| Workflows only (no useful signals) | 6 |
| No workflows | 0 |

Status: **pass** if score ≥ 12, **warn** if 1–11, **fail** if 0.

**Test tokens (examples):** `pytest`, `python -m pytest`, `tox`, `nox`, `npm test`, `vitest`, `jest`, `cargo test`, `go test`, `make test`, `coverage run`

**Quality tokens (examples):** `ruff`, `eslint`, `flake8`, `mypy`, `pre-commit`, `lint`, `black`, `pyright`

**Recommendations** name the real gap (e.g. “add a test step”) instead of telling maintainers to add workflows when workflows already exist.
