# Agent instructions

## Working agreement
- Deliver the requested outcome within the authorized scope. Start from current code and relevant approved project decisions; distinguish requirements from implementation, historical snapshots and hypotheses.
- Before resuming or editing, check the current branch/HEAD, relevant open work and local changes. Preserve other agents' work; reuse the existing task and coordinate overlapping file ownership. Never force-push or discard unrelated changes.
- Fix root causes with the simplest maintainable solution. Prefer existing components, interfaces and dependencies. Avoid parallel implementations and unrelated refactors.
- Match verification to the change: run relevant checks and critical regressions, reuse valid evidence tied to the same revision, and report skipped checks and blockers. Do not equate written code, a build, or a partial check with end-to-end acceptance.
- Keep secrets, personal data and production credentials out of code, logs and reports. Use isolated test data; respect authorization and rollback requirements. No unapproved production writes, paid services, destructive actions, deployment or scope expansion.
- For substantial changes, update the existing authoritative project record rather than creating competing trackers. Handoff: task/scope, branch or revision, changed paths, evidence, status, remaining work and blockers. Be explicit about what was actually verified.
- Communicate concisely in professional Egyptian Arabic when reporting to the owner; explain technical terms as needed. Keep source identifiers and code in their existing conventions.

## Learning platform rules
- Use [Master PRD V7](docs/MASTER_PRD_V7.md) for approved product requirements (unless explicitly superseded), [architecture](docs/ARCHITECTURE.md) for implementation boundaries, [brand identity](docs/BRAND_IDENTITY.md) for design and [project status](PROJECT_STATUS.md) for the recorded checkpoint. Verify code and deployment state rather than assuming the checkpoint is live.
- Current web UI is `netlify-app/` (React/Vite); preserve the existing Supabase Auth/PostgreSQL/RPC backend. The root archive/overlay build is a separate legacy lineage; do not duplicate changes across both paths without an approved need.
- Use the existing game registry, GameEngine, Quran corpus, review, reward and enrollment layers. Only games marked live may be exposed to children. Never manually rewrite Quran verses in components or generated corpus; use the existing verified generation path and check text integrity.
- Preserve child/parent/teacher boundaries, server-side authorization, child privacy and existing ledger/leaderboard invariants. Never put privileged Supabase credentials into the browser. Schema changes require controlled migrations and appropriate permission and data-integrity tests.
- For relevant current-app changes, run from `netlify-app/`: `npm run check`, `npm test`, `npm run build` as appropriate. Check responsive RTL, mobile input, accessibility and role-specific flows for affected UI. Follow the approved brand and content constraints, including no music or prohibited visual assets.
- Keep deployment lineage explicit; a successful local build is not a deployed feature. Avoid triggering live deployments or applying production migrations without authorization.
