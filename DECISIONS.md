# Decisions

Dated, newest first. A dependency major gets an entry here; what a change does to callers goes in
`CHANGELOG.md`.

## 2026-12-16 — actions/setup-node 6 -> 7 in the r2-upload composite (#47)

**Status:** accepted (awareness-only stub per the fleet Dependabot sweep policy). Holds once #47 merges.

**Decision:** take the major. Evidence:

- v7's one breaking change: the dummy `NODE_AUTH_TOKEN` is gone when `registry-url` is set (setup-node
  README, "What's new in V7"). `r2-upload` passes `node-version` only and installs wrangler from the
  public registry, so it does not apply. The move of the action's internals to ESM changes no input,
  output or behaviour. v7.1.0 and v7.2.0 add inputs and fixes only.
- v6 and v7 both declare `runs.using: node24`, so the runner floor stays v2.327.1. The self-hosted
  runners are above it: in trailtold run 49579577278 (2026-12-15) the OptiPlex ran 2.339.0 and the
  Mac mini 2.338.2, and the OptiPlex job ran `setup-node@v7` through `ci-node@v1`. `ci-node` and
  `ci-astro` have used v7 since #22 (2026-07-20).
- No caller: `gh search code r2-upload --owner stevenfackley` and a scan of every local checkout's
  `.github/` (509 YAML files) on 2026-12-16 found no workflow that uses the action.
- This repo's CI does not exercise it: actionlint reads `.github/workflows/` only, and no workflow here
  references the action, so a green check on #47 says nothing about the action itself.

**Watch:** the first caller's run. The `setup-node` step should resolve the `node-version` input and
`npm install -g wrangler@<wrangler-version>` should succeed.

**Reaches callers:** only after `v1` moves past the merge commit.
