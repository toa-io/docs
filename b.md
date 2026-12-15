`identity.federation.linked` carries `email` beside `name` and `picture`, where the provider says it is verified (`email_verified` is `true`, or `"true"` as Apple writes it). An unverified address is not told.

Discussion: [federation-linked-email.md](discussions/federation-linked-email.md); it reverses decision 3 of [federation-linked.md](discussions/federation-linked.md). Documentation: `extensions/exposition/documentation/components.md`, published docs: https://github.com/toa-io/docs/pull/61aborted: you must first push the current branch to a remote, or use the --head flag

## Verified
- Unit: `profile.test.ts` (5) — failed before the change, passes after.
- `typecheck`, `lint`, `format:check`.
- The scenario added to `identity.federation.linked.feature` was **not run locally** (the local infrastructure's ports were unreachable); left to CI.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
