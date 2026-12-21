# Hookd — Architecture

**Evidence:** Root README, hooked-project/skill.md and nested web package manifest inspected.

## Repository layout
- hooked-project/planning/: planning material.
- hooked-project/skill.md and related files: agent skill profile and instructions.
- hooked-project/web/: Next.js application, source and tests.

## Web application stack
- Next.js 16.2.1, React 19.2.4.
- PostgreSQL client dependency (pg).
- TypeScript, ESLint, Tailwind CSS 4 and tsx test runner.

## Commands (run from web workspace)
```bash
cd hooked-project/web
npm ci
npm run dev
npm run lint
npm run test
npm run build
```

The manifest declares these scripts. They were not executed in this review.

## Trust boundaries
Skill files, user briefs and generated code are untrusted inputs. The system should parse and validate skill manifests, separate data from instructions, require confirmation for external side effects and never execute arbitrary imported code in the application server.
