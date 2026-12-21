# Hookd — Testing and Release

## Declared commands
```bash
cd hooked-project/web
npm ci
npm run lint
npm run test
npm run build
```

The nested manifest declares these scripts. No results are claimed here.

## Required tests
- Skill manifest schema and invalid/malicious input.
- Prompt injection and instruction/data separation.
- Authentication and per-user project isolation, if accounts exist.
- PostgreSQL connection errors and transaction rollback.
- Output sanitization and safe rendering.
- Rate limits, large inputs and provider timeouts.
- Browser/device accessibility and responsive behavior.

## Release gate
Record commit SHA, Node version, test output, database migration state, deployment URL and rollback steps. Keep prototype status visible until production controls are verified.
