# Changelog

All notable changes to the reusable workflows. Tags follow `v<MAJOR>`. `v1` is moved by hand after a
change merges to `main`; "Unreleased" is what `main` has and the `v1` tag does not yet.

## Unreleased

- `r2-upload`: `actions/setup-node@v6` -> `@v7` (#47), the major `ci-node` and `ci-astro` have used since
  #22. v7's one breaking change (no dummy `NODE_AUTH_TOKEN` when `registry-url` is set) does not reach
  this action, which passes `node-version` only, and v7 still runs on `node24`, so the runner floor
  (v2.327.1) is unchanged. No workflow in the fleet calls `r2-upload` yet. See `DECISIONS.md`.

## v1 at `0191850` (#50; checked 2026-12-16)

Every entry in this section has reached callers; the tag's latest move put `v1` on `0191850`.

- `ci-dotnet`: `MSBUILDDISABLENODEREUSE=1` for every job. MSBuild keeps worker nodes alive after a build
  for the next one to reuse, and on a self-hosted box all runners are one user, so a build could attach
  to nodes another repo's job had started; when that job ended the runner killed them and the build
  failed with MSB4166 "Child node exited prematurely" (fairsquare, 2026-12-01 and 2026-12-15). Builds
  still use parallel nodes; only reuse across builds stops.

- `ci-dotnet`: three opt-out inputs, all boolean, `required: false`, default `true`, so existing callers
  see no change (backwards-compatible, stays under `v1`). `coverage: false` drops
  `--collect:"XPlat Code Coverage"` from the Test step and skips `Upload coverage`. `format-check: false`
  skips the non-blocking `Format (verify)` step. `enabled: false` skips all four jobs through their own
  job-level `if:` (`aot-publish` keeps `inputs.aot-rid != ''` alongside it), so each reports as skipped
  under its usual check name, which satisfies required status checks.

- `ci-node`, `ci-python`, `ci-go`: the Postgres service publishes its container port only, so Docker
  picks a free host port, and `DATABASE_URL` carries that port (`job.services.postgres.ports['5432']`).
  The service was fixed to host port 5432, which fails the second job to start on a shared self-hosted
  VM: trailtold already runs `ci-python` with Postgres on mini-linux, and no `ci-node` caller could move
  its database tests there. `ci-dotnet` has worked this way since certavoice and fairsquare moved. With
  `run-postgres` off the variable is the same string as before. A suite that hard-codes `localhost:5432`
  instead of reading `DATABASE_URL` would stop finding the service; the two callers that turn Postgres
  on (Kairis, trailtold) were run against this change before the tag moved. `ci-astro` is unchanged.

- `secret-scan`, `ci-dotnet`, `ci-node`, `ci-python`: one rule for every PEM private-key header,
  `-----BEGIN ([A-Z0-9]+ )*PRIVATE KEY( BLOCK)?-----`. The old rule named RSA, OPENSSH, EC and PGP. It
  missed the plain PKCS#8 header (App Store Connect `.p8` keys, Google service-account keys), the
  encrypted PKCS#8 and DSA headers, and every real PGP key: gpg writes `PRIVATE KEY BLOCK`, which the
  PGP alternative never matched. Kairis, synap-ecosystem and Qavren-Nexus had a key header written
  whole in tests and docs; those were split or reworded first.

- `ci-dotnet`, `ci-node`, `ci-python`: the secret step now leaves out the same files as `secret-scan`
  and as the consumers' `scripts/scan-secrets.ps1`: `.env.example`, `docs/**`, `.claude/**`,
  `.agents/**`, `skills/**` and `*scan-secrets*`. `ci-dotnet` used to leave out `.github/workflows/**`
  as well, so a key pasted into a workflow passed; workflows are read now. It used to read test files
  named `*scan-secrets*`; those are left out now, as they are locally.

- `ci-node`, `ci-python`: a `Secret-shape grep` step, the same one `ci-dotnet` has, right after checkout.
  A repo that called only these workflows had no secret scan in CI. Checked against the default branch of
  every caller before rollout.

- `secret-scan`: the `Banned-package scan` step reads every tracked `package.json` and `pyproject.toml`
  at any depth, `requirements*.txt` at any depth, and every `.txt` under a `requirements/` folder. The
  pathspecs `package.json` and `pyproject.toml` named the root file only, so a monorepo's
  `apps/*/package.json` was never read (`*.csproj` was already read at any depth). A `git grep` error
  now fails the job; it was `... 2>/dev/null || true`. Files git takes for binary are skipped. No caller
  has a banned package in a nested manifest today.

- This repo's `ci`: a `pattern-parity` job fails when the secret-shape list or the leave-outs differ
  between the four workflows that carry them.

- `ci-dotnet`: the `Secret-shape grep` step looks for the same nine shapes as `secret-scan` (it knew five:
  no `ASIA`, `sk_live_`, `sk-ant-`, `ghp_` or PGP key block), and a `git grep` error now fails the job. The
  step was `if git grep ... 2>/dev/null; then fail`, so an error counted as "no secrets". Checked against
  the default branch of all eleven callers before rollout; certavoice and fairsquare first had key-shaped
  test fixtures split into two pieces.

- `ci-dotnet`: the `Verify no banned telemetry packages` step reads every tracked `*.csproj`. It ran
  `grep -r ... src/ 2>/dev/null`, so in a caller with no `src/` (loadbearing, Qavren-Nexus,
  synap-ecosystem) the error was thrown away and the step passed having read nothing; elsewhere it
  skipped project files outside `src/`. A `git grep` error now fails the job. All eleven callers pass.

- `deploy-k3s-helm`: removed. Its only consumer, p1-opshub, stopped deploying to K3s when that
  cluster was decommissioned (2026-08-15; Proxmox + K3s in storage since 2026-07-05). No workflow in
  any `stevenfackley/*` repo references it (`gh search code` + every local checkout). It left `v1`
  at the tag's next move.

- `secret-scan`: the secret-shape scan was a no-op. It passed `inputs.paths` before `--`, so git read
  them as revisions (`fatal: unable to resolve revision`) and `2>/dev/null || true` swallowed the
  error; every consumer passed whatever was committed. Paths now go after `--`, and a git error
  (exit status other than 0 or 1) fails the job with git's stderr instead of passing.

- `ci-node`: new `cache-save` input (boolean, default `false`). setup-node's built-in `cache:` is replaced by
  `actions/cache/restore` (restore-only), so no post-job save runs by default. On `mini-linux` the post-job
  upload of a ~1.8 GB npm cache over Starlink stalled the single runner for 20-30 minutes after all steps
  had passed (haulcall #448 precedent). Set `cache-save: true` on hosted runners to re-enable saving.
- `ci-node`: the `Docker Build Validation` job now follows the `runs-on` input instead of being
  pinned to `ubuntu-latest`. It was the one job in the reusable lanes that ignored the input added
  in #30, so a private repo that routed its tests to a self-hosted runner still paid for hosted
  minutes on every docker validation. Consumers that pass no `runs-on` are unaffected.

## 2026-06-30 (#16; in `v1`)

### Added
- `wait-for-postgres` composite action: blocks until Postgres accepts
  authenticated connections (probed from the runner host via `pg_isready`, with
  `psql` and TCP fallbacks). Single shared home for the readiness logic that
  failed in the v1 `ci-astro` incident. Not wired into the reusable `ci-*`
  workflows — a reusable workflow can only reference a same-repo composite by a
  hardcoded `@ref`, which would couple it to the floating `v1` tag — so consumer
  workflows adopt it directly.

### Changed
- `r2-upload` composite finished for the upload path: per-file `Content-Type`
  guessing, null-safe directory walk, source/prefix normalization, configurable
  `wrangler-version`/`node-version`, `setup-node@v4` -> `@v6`. `delete-stale`
  remains unimplemented and now **fails fast** (was a silent no-op) because a
  reliable prune needs R2 S3-API credentials, not the Cloudflare API token.

### Notes
- The Postgres `services:` block (duplicated across `ci-dotnet`, `ci-go`,
  `ci-node`, `ci-python`, `ci-astro`) was **not** de-duplicated: Actions does not
  expand YAML anchors, composite actions cannot declare job-level `services:`,
  and a nested reusable workflow's service runs on a separate runner. README now
  documents the canonical stanza + intentional per-workflow variance. No `ci-*`
  workflow behavior changed.

## [v1] — 2026-05-31 (re-tagged)

### Fixed
- `ci-astro.yml`: postgres service healthcheck now passes `-U testuser -d e2etest`
  to `pg_isready`. Without those flags, `pg_isready` defaulted to the runner's
  OS user (root), repeatedly logged `FATAL: role "root" does not exist`, and
  eventually failed the service health gate — blocking the entire E2E job.

## [v1] — 2026-04-16

### Added
- Initial extraction from production repos:
  - `ci-dotnet.yml` from StackAlchemist + axon-main
  - `ci-python.yml` from undertow-engine
  - `ci-node.yml` from steveackleyorg
  - `ci-astro.yml` from steveackleyorg
  - `deploy-ec2-ssh.yml` from steveackleyorg
  - `deploy-k3s-helm.yml` from p1-opshub
  - `secret-scan.yml` from axon-main (banned telemetry packages + AKIA/PEM grep)
  - `triage-issues.yml` from p1-opshub
  - `release.yml` (new — tags `YYYYMMDD_<Project>_Release`)
- Composite actions: `setup-env`, `docker-build-push`, `verify-image`, `r2-upload` (v2 stub)
