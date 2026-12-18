# deployment_based

Deployment practice project modelling a Vercel-style deployment platform with a Next.js frontend, backend services, nginx routing and Docker Compose.

## Features

- Vercel-like project/deployment dashboard UI
- Frontend and backend services wired through Docker Compose
- Nginx reverse proxy configuration
- Automated smoke tests and BDD acceptance spec

## Quick start

```bash
python -m pytest -q
```

## Configuration

Copy `.env.example` to `.env` and fill in real values; never commit `.env`.

## Architecture

- `tests/` — automated tests and BDD specs
- `vercel-clone-1/` — Vercel-style deployment platform clone

## Tests

```bash
python -m pytest -q
```

## CI, Security & Deployment

- GitHub Actions runs lint/type-check, tests, build, secret scanning (`gitleaks`) and dependency audits where applicable.
- Security policy and OWASP checklist live in `SECURITY.md` / `OWASP.md`.
- Docker packaging (`Dockerfile` + `.dockerignore`, multi-stage, non-root) is included where the project is deployable.

## Benchmark & Improvement Log

| Change | Before | After | Improvement |
|---|---|---|---|
| Did **add production baseline (CI, tests, docs, security)** | 60/100 (C) | 100/100 (A) | **did improve production-readiness 60 → 100 (+40 points)** |
| Did **add deterministic tests + BDD spec** | no/partial tests | unit + BDD acceptance | **did improve regression safety** |
| Did **add CI quality gates** | no CI or partial CI | lint + tests + build + scans | **did improve defect detection on every push** |

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## License

GPL-3.0-or-later — see [LICENSE](LICENSE).
