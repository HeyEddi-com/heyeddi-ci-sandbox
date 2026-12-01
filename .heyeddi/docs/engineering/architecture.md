# Architecture

**Last updated:** 2026-11-30

This repository is a public sandbox for testing HeyEddi CI reviews. The code is small on purpose: example PRs change it so the Reviewer has something real to read.

## Stack

- Python package `sandbox_py` with pytest (`python/`)
- Node package with `node:test` (`js/`)
- Terraform examples (`infra/`, `modules/vpc/`)
- GitHub Actions run the Python and JavaScript tests; HeyEddi CI reviews PRs under `eddi-ci.yaml`

## Module map

| Path | Responsibility |
|------|----------------|
| `python/sandbox_py/` | Python helpers under test |
| `python/tests/` | pytest suite |
| `js/src/` | JavaScript helpers under test |
| `js/test/` | `node:test` suite |
| `shared/config.json` | Config read by both packages |
| `infra/`, `modules/vpc/` | Terraform samples for infra reviews |
| `eddi-ci.yaml` | HeyEddi Reviewer policy |

## Boundaries

- Python and JavaScript share data only through `shared/config.json`.
- Nothing here deploys. Terraform files exist to be reviewed, not applied.

## What not to build

See `reuse-catalog.md` before adding new abstractions.
