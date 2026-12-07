# Changelog

## [Unreleased]

## [1.0.0-rc.5] - 2026-12-07

### Changed

- Go toolchain 1.26.10 → 1.26.11 (go.mod `toolchain`, CI and release `GO_VERSION`, Dockerfile `golang:1.26.11-alpine`); go1.26.11 includes security fixes to cgo, the go command, the compiler, the linker and net/http.

## [1.0.0-rc.4] - 2026-10-26

### Changed

- Go toolchain 1.26.9 → 1.26.10 (go.mod `toolchain`, CI and release `GO_VERSION`, Dockerfile `golang:1.26.10-alpine`); 1.26.9 lacks the crypto/x509 fix for GO-2026-6809.

## [1.0.0-rc.3] - 2026-10-19

### Changed

- Go toolchain pinned to go1.26.9 (go.mod `toolchain`, CI and release `GO_VERSION`, Dockerfile); 1.26.0–1.26.8 lack current stdlib security fixes, most recently the Go 1.26.9 fixes (GO-2026-6603 to -6605, -6607 to -6613 and -6617 in `net/http`, `net/textproto`, `mime/multipart`, `crypto/tls` and `os`). `golang.org/x/net` is not a dependency of this module.
- Web development dependency `source-map-js` updates from 1.2.1 to 1.2.2 (GHSA-68fv-2mgg-jv7q, high: event-loop denial of service through indexed source-map section offsets). Lockfile only; the built web assets are byte-identical.
- Web development dependency `undici` updates from 8.10.0 to 8.10.2 (via jsdom; GHSA-rfgv-xxqx-mfg5, GHSA-w293-vg96-wgc3 and GHSA-vp8m-p9jh-q5pm high, plus eight moderate or low undici advisories). Lockfile only; the built web assets are byte-identical.

### Fixed

- The release concurrency group is the same for a tag push and for a
  manual re-gate of that tag. A bare `workflow_dispatch` ref is
  prefixed with `refs/tags/`, so `vX.Y.Z` and `refs/tags/vX.Y.Z` share
  a group with each other and with the push of that tag. A ref that
  already starts with `refs/` is unchanged. `cancel-in-progress` stays
  false. Padded input is not trimmed, so it does not join that group.
- A manual release re-gate checks the tag against
  `^v[0-9]+\.[0-9]+\.[0-9]+(-[0-9A-Za-z.-]+)?$` before checkout and
  checks out only `refs/tags/<tag>`. The workflow fails unless `HEAD`
  is `refs/tags/<tag>^{commit}`, and that commit is the `-sha` passed
  to `release-gate`. A branch named like the tag can no longer win
  checkout. `release-gate` exits 75 only when that tag's CI run is
  missing or not completed, and the workflow retries only status 75.
  A pre-release tag such as `v1.0.0-pending` does not make any other
  error retry. `publish-image` checks out the same canonical tag,
  records the peeled commit, and builds only the commit `tag-gate`
  approved.
- A `workflow_dispatch` re-gate of a release tag checks that tag when
  started from a branch. GitHub ignores the release workflow's step-env
  overrides of `GITHUB_SHA`, `GITHUB_REF` and `GITHUB_REF_NAME`, so the
  gate saw the branch: from `main` it judged `main`'s own push run,
  which could pass while the tag's run was red or missing. The workflow
  now passes the tag and the checked-out commit to
  `release-gate -require-ci` as `-tag` and `-sha`; `-tag` without
  `-sha` uses `git rev-parse HEAD`. A tag read from the environment must
  match the release tag pattern, so a branch name fails at once.
- The tag release gate fails unless each required CI job name appears
  exactly once in that tag run and its conclusion is success. A later
  green copy no longer hides an earlier failure, two green copies of
  the same name fail, and a missing job still fails. Those results
  exit 1 and the workflow does not retry them.

### Security

- A present empty `allowClientCidrs` on `replaceAdmission` is
  deny-all. Omitted or null still becomes loopback.
- `GET /v1/metrics` requires `netconf.read`. Health live and ready
  stay unauthenticated.
- mcp-stdio keeps the startup bearer and drops that pin when the
  secret no longer authenticates after reset or apply.
- A successful apply or reset updates NETCONF access, RESTCONF users
  and admission, and the SSH allow-list and credential bytes. Sessions
  whose user, access, profile or profile datastore changed are closed,
  and SSH connections of users whose password or authorized keys changed are closed.
  Listener addresses and host keys are unchanged.
- `GET /v1/sessions` and `POST /v1/sessions/{id}:kill`, and the MCP
  tools `netconf_sessions_list` and `netconf_session_kill`, list and
  end live NETCONF sessions. Admin kill does not close the SSH
  connection.
- The tag gate accepts only the completed push CI run for that tag
  and SHA. Only the newest tag-push run (highest databaseId) counts,
  and a newer in-progress tag run stays pending even when an older
  tag run is green. The tag enters the shell as an environment
  variable.
- Release checkout sets `persist-credentials: false` on both checkouts,
  so the job token is not left in the worktree. The image build context
  excludes `.git`, `.github`, `docs`, and every `testdata` directory
  (`**/testdata`, including nested ones).

## [1.0.0-rc.2] - 2026-09-14

### Fixed

- `GET /v1/profiles` list items now use camelCase `name`, matching
  `GET /v1/profiles/{name}`, `GET /v1/users`, and MCP
  `netconf_profiles_list` ([#4](https://github.com/hilather/go-lab-netconf/pull/4)).
- Default `spec.netconf.sharedProfileDatastore` is now `true` so
  management/SPA/MCP profile datastores couple to the live
  data-plane store (Fixes #3; D28 revised to default true)
  ([#5](https://github.com/hilather/go-lab-netconf/pull/5)).
  Explicit `false` remains a valid opt-out for multi-tester
  isolation when combined with two users on two profiles.

## [1.0.0-rc.1] - 2026-09-05

### Security

- Pin `golang.org/x/crypto` to v0.56.0 so `govulncheck` is clean on
  `internal/netconfssh` (`ssh.NewServerConn`). v0.41.0 was affected
  by GO-2026-5017, GO-2026-5014, GO-2026-5013, GO-2025-4134,
  GO-2026-6355, GO-2026-6354, and GO-2026-6303.

### Added

- Design pack for LabNETCONF 1.0 (NETCONF over SSH + RESTCONF).
- Module `github.com/hilather/go-lab-netconf` (Go 1.26), Apache-2.0
  LICENSE, `cmd/labnetconf` (`version` via `internal/buildinfo`),
  package-comment stubs for the canonical map, `internal/notif`
  Sink/Waiter/Nop, and Dial / forbidden-module AST tests in
  `internal/testutil`.
- Fail-closed Makefile (LabNTP family target names) and required CI
  jobs: format, lint, unit, race, documentation, changelog,
  security-scan (`govulncheck` v1.1.4). Unimplemented targets exit 1.
- `labnetconf.dev/v1alpha1` fail-closed YAML (`internal/model`,
  `internal/config`, `internal/domainerr`). `labnetconf validate`
  and `canonicalize` load KnownFields camelCase documents, default
  omitted `allowClientCidrs` to loopback, treat `[]` as deny-all,
  and print a SHA-256 revision over secret paths (never bytes).
  `make test-config-compat` is a required CI job.
- NETCONF 1.0 EOM (`]]>]]>`) and 1.1 chunked (`\n#N\n` … `\n##\n`)
  framing in `internal/ncframing`, plus hello/RPC XML codec in
  `internal/ncrpc`. Advertised capabilities are base:1.0, base:1.1,
  candidate, startup, validate, and notification; writable-running
  and xpath are not emitted. `message-id` is preserved. Session
  goldens live under `testdata/sessions`. `make test-fuzz-smoke` is
  a required CI job.
- Compact path tree (`internal/yangtree`) and per-profile-instance
  running/candidate/startup stores (`internal/datastore`). NETCONF
  `edit-config` targets candidate; `Commit` publishes to running
  and increments `storeGeneration`. RESTCONF writes running through
  `WriteRunningIfCandidateClean` when candidate is clean and
  unlocked, else `candidate_dirty`. Locks are per profile-instance.
- RFC 5277 stream `NETCONF` config-change ring in `internal/notif`.
  `Ring` implements Sink and Waiter (OnCommit on commit only). Wait
  returns an existing or inserted record, or `wait_timeout` /
  `store_wiped`. Reset and restart wipe the log. Ids are ULIDs
  (`github.com/oklog/ulid/v2`).
- SSH NETCONF data plane (`internal/netconfssh`, `internal/ncserver`)
  listens on TCP, authenticates `spec.users` via `passwordFile`
  and/or `authorizedKeysFile`, and accepts only subsystem `netconf`.
  `internal/nctest` is the in-repo hello + get-config client.
  Admission omitted CIDRs default to loopback; an empty list is
  deny-all. `create-subscription` succeeds and does not write
  notification messages on the session.
- RFC 8040 JSON RESTCONF listener (`internal/restconf`) on a dedicated
  HTTP port (default `:8303`), not the management mux. Basic auth
  against `spec.users`; management bearer is rejected. Writes call
  `WriteRunningIfCandidateClean` (409 `candidate_dirty` if candidate
  is dirty or locked). Omitted admission CIDRs default to loopback;
  an empty list is deny-all. JSON `application/yang-data+json` only.
- Snapshot compiler (`internal/compiler`, `internal/snapshot`) and
  plan/apply/reset (`internal/app`). Closed apply ops from docs/04
  require `expectedRevision` and `Idempotency-Key`. Reset rereads
  bootstrap, restores running/candidate/startup, drops locks, and
  wipes notifications; the process never writes the bootstrap file.
  `datastore:set` / commit / discard are Service methods, not apply
  verbs.
- Management REST `/v1` adapter (`internal/control/rest`) over the
  shared capability registry. Every PARITY_REQUIRED row plus
  unauthenticated health live/ready; `application/problem+json`
  including `candidate_dirty`. `GET /` is 404 problem+json. `/restconf`
  is not mounted on management. `make generate` / `verify-generated`
  write and check `api/capabilities/v1.json`, `api/openapi/v1.json`,
  and `api/errors/v1.json`.
- slog JSON logging and hand-rolled OpenMetrics (`internal/observability`).
  Frozen series from docs/09 scrape at `GET /v1/metrics`. Ready is
  snapshot loaded plus enabled NETCONF/RESTCONF listeners bound plus
  (management bound or off). `labnetconf healthcheck --url=` probes
  `GET /v1/health/ready`. No Prometheus client.
- Management bearer (`spec.auth` file-ref, ≥32 bytes) and SPA cookie
  `labnetconf_session` with CSRF header `X-LabNETCONF-CSRF` on cookie
  POST. Origins exact-match `allowedOrigins`. Basic is rejected on
  `/v1` (401 Bearer); RESTCONF Basic against `spec.users` is unchanged.
  Administrator has all scopes; reader has `netconf.read`. Mutations
  append to an in-process audit ring. Secret bytes stay out of GET
  state, the users list, info logs, and metric labels.
- MCP Streamable HTTP adapter (`internal/control/mcp`) over the shared
  `app.Service`. Protocol `2026-07-28`, official SDK v1.7.0 only on
  this adapter, `POST /mcp`, Bearer only, `allowLegacyClients` default
  false. Every PARITY_REQUIRED `netconf_*` tool and `labnetconf://`
  resource is registered. MCP does not HTTP-call REST.
  `labnetconf mcp-stdio --config FILE --token-file FILE` requires
  `--token-file`. `make test-parity` is a required CI job and fails
  on a missing twin.
- `labnetconf serve` binds SSH NETCONF, RESTCONF, and optional
  management (`--management-listen` defaults off). `healthcheck`
  probes `GET /v1/health/ready`. `mcp-stdio` requires `--config` and
  `--token-file`. Scratch image `ghcr.io/hilather/labnetconf` runs
  UID 65532 with HEALTHCHECK ready and CMD
  `--management-listen=:8088`. `make test-container` smokes
  `:1830`/`:8303` with `cap_drop ALL`. `examples/compose.smoke.yaml`
  uses the testdata lab host key.
- Operator SPA (`web/` + `internal/web` `go:embed`): React/TS + Vite
  (Node **22.14.0**), login via bearer (`POST /v1/session`; no Basic),
  HttpOnly `labnetconf_session` + in-memory `X-LabNETCONF-CSRF`. Pages
  from docs/12: overview (listeners, sessions, revision, health),
  state, profiles (tree + leaf edit helper), users (secret paths only),
  datastores (running/candidate/startup + commit/discard), notification
  inbox + wait, session list, plan/apply/reset, audit. REST only. No
  localStorage tokens. No call-home or send-RPC-to-remote control.
  `spec.ui.enabled: false` → `GET /` is 404 problem+json. `make
  web-install web-test web-build web-embed` and CI job `web` are
  required. Committed `internal/web/dist` so the scratch image has no
  Node stage. Mira review is requested after this first UI lands.
- Integrator BOM under `examples/` (`labnetconf.yaml`, Jungle
  `labnetconf.json`, labinfo snippet with `urls` + `connection`,
  `profile.env` 10830/18303/18830) matching `docs/13`. Vendor pin
  `v1.0.0-rc.1` dest `third_party/go-lab-netconf` is documented;
  integrator pin is LAST (out of band after GA). No `vendor.go`.
- GA-001: production `serve` injects one `notif.Ring` into
  `datastore.New`, SSH, and APP (Nop is not wired). Live SSH
  `create-subscription` plus `/v1/notifications:wait` and MCP wait
  return the commit record. Soak tests cover session/commit/wait
  races. Release notes `docs/releases/v1.0.0-rc.1.md` and tag-gate
  (`scripts/release-gate`, `.github/workflows/release.yml`). Residual
  limitations documented; TLS/call-home are not claimed. Do not merge
  without the release manager.
