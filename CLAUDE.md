# Quire

Publishing workspace for indie authors. Upload a manuscript, run editing passes, get a KDP AI-disclosure report, get metadata recommendations, export for KDP and IngramSpark, then track rank and get re-optimization recommendations tied to each metadata change.

## Stack
- Node (pnpm), Next.js, React, Fastify, Prisma, Zod, Vitest, Turborepo, TypeScript

## Commands
- `pnpm dev`: `turbo run dev`
- `pnpm build`: `turbo run build`
- `pnpm test`: `turbo run test`
- `pnpm lint`: `turbo run lint`
- `pnpm typecheck`: `turbo run typecheck`
- `pnpm format`: `prettier --write .`
- `pnpm db:deploy`: `pnpm --filter @quire/db run deploy`
- `pnpm db:migrate`: `pnpm --filter @quire/db run migrate`
- `pnpm db:seed`: `pnpm --filter @quire/db run seed`
- Prisma: `prisma migrate dev` locally, `prisma migrate deploy` in prod

## Layout
- `apps/`: `api`, `web`
- `packages/`: `compliance`, `core`, `db`, `discovery`, `editing`, `export`, `ingest`, `tracking`
- Root config: `package.json`, `pnpm-workspace.yaml`, `tsconfig.base.json`, `turbo.json`

## Environment
Vars from the env example (values live in `.env`, never commit it): `DATABASE_URL`, `QUIRE_API_PORT`, `QUIRE_WEB_ORIGIN`, `QUIRE_SESSION_SECRET`, `QUIRE_STORAGE_DIR`, `ANTHROPIC_API_KEY`, `QUIRE_MODEL_CHEAP`, `QUIRE_MODEL_STRUCTURAL`, `QUIRE_PLATFORM_SPEND_CAP_CENTS_DAILY`, `QUIRE_DISCOVERY_PROVIDERS`, `QUIRE_RANK_PROVIDER`, `QUIRE_API_URL`

## Decisions
- _(add as they're made)_
<!-- claude-state:start -->
## Current State
_Snapshot 2026-12-12, generated from the repo. Update this section at the end of every session._

- Branch: `build/v1` · remote: `https://github.com/wpf002/quire.git`
- Uncommitted changes at snapshot: 0 file(s)
- Recent commits:
  - 2026-11-18 Stop retries repaying finished batches and report every attempt's cost
  - 2026-11-18 Keep paid edits when the spend cap stops a pass partway
  - 2026-11-18 Reset rights confirmations on a new upload and stop flagging dialogue as quotations
  - 2026-11-18 Export the book's title and author instead of the upload's
  - 2026-11-18 Reject anthology, children's and dated discovery results
  - 2026-11-18 Require repeated mentions before a manuscript word counts as a topic
  - 2026-11-18 Drop category lists for subjects the book doesn't have
  - 2026-11-18 Test the Rank tab notice for a blocked rank check
- Working on now: _(next session fills this in)_
- Broken / blocked: _(next session fills this in)_
- Next steps: _(next session fills this in)_

## Session Protocol
- On start: read this file, then run `git log -10 --oneline` and `git status`. Don't re-explore the whole codebase unless the task needs it.
- On end (or when Will says "wrap up" / "handoff"): rewrite **Current State** with what changed, what's broken, decisions made, and the next 1–3 steps. Keep it short. Commit it with the work.
- Record lasting decisions (stack choices, naming, constraints) under **Decisions** so they aren't re-litigated.
<!-- claude-state:end -->
