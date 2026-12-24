# Transport maintenance fork

This distribution starts from upstream commit
`28f3d8b9a21470c35269fa24f3907626270ab1dc` (CycleTLS 2.0.5).
Changes prepared on 2026-10-20. The source and modifications are licensed under
GPL-3.0-only; see LICENSE. Original authorship notices are retained.

## Changes

- CONNECT response reads and proxy TLS handshakes obey request cancellation.
- SOCKS operations obey request cancellation; late connections are closed.
- TLS handshakes obey request context and failed connections are closed.
- HTTP/2 redials use a bounded timeout when the callback has no request context.
- Disabling connection reuse closes idle connections after every exchange.
- Transport errors retain a static connection phase.
- Wrapped syscall, DNS and address failures preserve their upstream status
  and error prefix. Unknown errors return 502; no error returns status zero.
- Error responses redact URL credentials and no longer append the raw cause.
- Release builds package seven pinned native binaries with SHA256 checksums.
- Since `2.0.5-ic.4`, `http2Fingerprint` sets the initial HTTP/2 SETTINGS frame
  and connection WINDOW_UPDATE, and its last field sets the pseudo-header order.
  Upstream parsed the option but fhttp's Navigator preset replaced it on every
  connection. PRIORITY frames are not parsed; Chrome sends none.
- Since `2.0.5-ic.5`, the optional `taskName` of `initCycleTLS` adds
  `--task=<taskName>` to the helper command line. The helper ignores it; a
  restarted owner can find and stop helpers left by a terminated worker.
  Only letters, digits, `_`, `.` and `-` are accepted, because the helper
  starts through a shell outside Windows. Clients on one port share the helper
  and the label of the first client.

ClientHello/JA3, regular header ordering, HTTP/2 settings when `http2Fingerprint`
is not set, certificate validation, and the WebSocket protocol are unchanged.
The JavaScript API is unchanged except for the added optional `taskName`.
Dependency versions in Go modules are unchanged; only toolchain directives pin
Go 1.24.13.

The changes are preserved as separate commits for upstream review and rebasing:

- [Add cancellable transport primitives and phase error metadata](https://github.com/k0t0fey/CycleTLS/commit/cbc46cf81db386c5f84262a4c3249ddadd1f0078)
- [Preserve wrapped syscall statuses and redact error credentials](https://github.com/k0t0fey/CycleTLS/commit/105a450f61318aa7d4ce93c0a6fa2642c30531e9)
- [Bound HTTP CONNECT and HTTPS proxy establishment by context](https://github.com/k0t0fey/CycleTLS/commit/60a183ec826a340bc1a314ba59b76823fbcc2ecf)
- [Cancel SOCKS waits and close connections returned after cancellation](https://github.com/k0t0fey/CycleTLS/commit/12bff86a221e9039e209a95b1dd14468b10c084e)
- [Apply request context to TLS handshakes and close failed sockets](https://github.com/k0t0fey/CycleTLS/commit/b6252424296c338567c4112fb99ee389f257fd82)
- [Bound detached HTTP2 redials by the configured request timeout](https://github.com/k0t0fey/CycleTLS/commit/1cf9636c372db9918567696b113013157e6b20ed)
- [Close all idle connections when connection reuse is disabled](https://github.com/k0t0fey/CycleTLS/commit/7de2e764d7a878bb4a57a7d736986ca0bc6b5249)
- [Cover transport cancellation error envelopes and no-reuse cleanup](https://github.com/k0t0fey/CycleTLS/commit/5fddec306efd19bc0ef2baf532069c45b12c030a)
- [Build and validate the scoped package with seven pinned helpers](https://github.com/k0t0fey/CycleTLS/commit/018764588133f03018667950047bf6fce996c93a)
- [Apply http2Fingerprint to HTTP/2 SETTINGS and WINDOW_UPDATE](https://github.com/k0t0fey/CycleTLS/commit/9b9a5dadf64a9f37abeaaf4436239e6b48043a7f)
- [Add taskName to label the helper process by command line](https://github.com/k0t0fey/CycleTLS/commit/966d4f66d6aa225f07f162d05054b42ee008d9b0)

The initial `2.0.5-ic.2` release is publicly available from npm and GitHub Releases.
Its public package passed the Linux and Windows consumer checks.
Publication follows the gated workflow below.

## Validation

`cd cycletls && go test ./... -count=1` runs local Go tests. All upstream Go
integration tests are consistently behind the `integration` build tag. Upstream
applied this tag only to some files; the remaining integration files received
the same tag to keep the mandatory gate independent of external services.
External Jest tests are not part of the release gate.

`npm ci && npx tsc` builds the SDK. `node scripts/build-native.mjs`
builds all seven platforms with Go 1.24.13, CGO disabled, `-trimpath` and
`-buildvcs=false`. The release workflow builds twice and compares checksums.

`node scripts/smoke-local.cjs` performs ten HTTPS requests through one helper
and checks that no server connections remain after each response. Its existing
upstream test certificate and disabled certificate validation are restricted
to the loopback fixture. It then starts a helper with `taskName`, finds it by
command line and checks that unsafe labels are rejected.

## Release procedure

1. Keep `main` as the upstream mirror. Develop on `ic/2.0.5` from the pinned
   commit; require a reviewed pull request and the validation workflow.
2. Disable upstream publishing/testing workflows in the repository Actions
   settings before pushing branches or syncing main. Keep `ic-release.yml`
   enabled. This repository setting cannot be enforced by source files.
3. Confirm the intended npm scope, repository ownership and public access.
   After the initial package exists, configure npm trusted publishing as
   described below. The release workflow uses OIDC without an npm secret.
4. Set matching versions in package.json and package-lock.json. Review the diff,
   local tests, seven binary checksums, package contents and Linux/Windows smoke.
5. Merge without squash to preserve the individual fixes. Create a new immutable
   tag matching the package version, for example `v2.0.5-ic.5`.
6. `ic-release.yml` publishes the packed artifact with provenance after all gates
   pass, then creates a GitHub Release containing the tarball and checksums.
   Publication and tags must never be overwritten.
7. The `consumer` jobs install the public version on Linux and Windows without
   npm credentials in an isolated temporary project. They generate a lock for
   the exact npm alias, run a clean `npm ci` and `npm audit signatures`, verify
   all seven packaged SHA256 checksums, and perform ten localhost HTTPS requests
   through one SDK-selected helper with no surviving connections. These checks
   run after publication; failure requires investigation, never overwriting the
   released version. Consumers use the same exact alias and signature check.

`ic-consumer.yml` independently targets `2.0.5-ic.2` on pushes and pull requests,
and accepts an exact published version when dispatched. Registry availability
is required; a staging-only package cannot pass public installation checks.
It never publishes or changes a release tag. Consumer checkouts remove and
verify the local GitHub HTTP credential before running npm: upstream's
`reference/ja3` gitlink has no `.gitmodules` URL, so checkout's recursive
credential cleanup cannot be used at the end of the checkout step.

Consumers do not need Go or a package lifecycle build script. FORK.md is explicitly
included alongside `/dist` in the npm files list because npm does not include
arbitrary Markdown automatically; LICENSE is also verified in the tarball.

## Trusted publishing after the initial release

In npm package settings for `@k0t0fey/cycletls`, add a GitHub Actions trusted
publisher: user `k0t0fey`, repository `CycleTLS`, workflow filename
`ic-release.yml` (without its directory). Leave Environment empty while the
workflow has no deployment environment. Explicitly allow `npm publish`;
new configurations default to staged publishing, which this workflow does
not use. Dist-tag management permission is unnecessary.

The publish job alone uses Node 24 and pinned npm 11.21.0. OIDC requires npm
11.5.1+ and Node 22.14.0+. Build and consumer validation remain on Node 20.
Keep `id-token: write`, existing release gates and the exact checked tarball.
Explicit `--tag latest` is needed for the `-ic.N` prerelease versions on npm 11.
`--provenance` remains explicit; `NODE_AUTH_TOKEN` is not supplied.

Create the trust configuration when the next approved release is ready:
its first successful OIDC publish must occur within two days, otherwise the
configuration expires and must be recreated. Do not invent a version or
overwrite an existing release just to validate OIDC.

Saving the setting, `npm whoami`, or a successful `npm publish --dry-run`
does not prove publishing works. A package-scoped OIDC token exchange would
only check authentication, not publishing permission or the first-publish
deadline. No such diagnostic job is required. The next approved real OIDC
release and its public consumer jobs provide the end-to-end validation.

After successful migration, remove the bootstrap `CYCLETLS` GitHub secret,
revoke its npm token, and set npm Publishing access to
`Require two-factor authentication and disallow tokens`. OIDC remains enabled.
The release job has no token fallback; do not keep an unused bootstrap token
after verifying the transition. The temporary `ic-stage-diagnostic.yml` workflow
was removed because it used that bootstrap token and did not validate OIDC.
Read-only public
consumer checks remain available without npm credentials.
See [npm trusted publishing](https://docs.npmjs.com/trusted-publishers/),
[npm OIDC exchange API](https://api-docs.npmjs.com/), and
[npm 11 prerelease tag checks](https://github.com/npm/cli/blob/v11.21.0/lib/commands/publish.js#L118-L122).

## Updating upstream

Sync the mirror branch, review upstream releases and dependency changes, then
create a new `ic/<upstream-version>` branch. Rebase the separate transport fixes,
resolve conflicts, rerun all gates and examine ClientHello equality before
releasing a new version. Submit independent fixes upstream after acceptance.
Use a GitHub noreply author address and keep private infrastructure and
credentials out of commits and fixtures.
