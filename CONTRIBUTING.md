# Contributing to ZVT

We welcome contributions! This guide summarizes how to propose changes and what is expected in pull requests.

## Principles

- Specs first: follow `docs/process/SPECS_DRIVEN_WORKFLOW.md`.
- Backwards compatibility: avoid breaking public APIs; document any changes.
- Tests and docs: required for all non-trivial changes.

## Workflow

1) Open an issue or draft an RFC (for sizable changes). Use `docs/rfcs/YYYY-MM-short-slug.md`.
2) Create a feature branch: `feature/<short-topic>` (or `docs/`, `fix/`, `chore/`).
3) Implement with tests; keep specs updated if scope shifts.
4) Open a PR and fill the template. Link issues and specs.

See also: `PULL_REQUEST_INSTRUCTIONS.md`.

## PR checklist

- [ ] Change spec or issue linked
- [ ] Unit/integration tests added or updated
- [ ] Docs updated (README and relevant files under `docs/`)
- [ ] No regressions in CI (tests, lint, build)
- [ ] Backwards compatibility considered and noted

## Commit and branch conventions

- Branches: `feature/*`, `fix/*`, `docs/*`, `chore/*`.
- Commits: conventional, e.g., `feat: ...`, `fix: ...`, `docs: ...`, `refactor: ...`.

## Running tests

```bash
python -m pytest -q
python -m pytest tests/crypto -q
```

## Code style and conduct

- Follow `code_of_conduct.md`.
- Prefer clear names and explicit interfaces.

## Security

- Never commit secrets. Use environment variables for credentials.
- Report security issues privately to maintainers.

