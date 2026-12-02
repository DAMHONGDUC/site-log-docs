# Improvements from the 2026-12-02 review

Review of `site-log-be`, `site-log-ios`, `site-log-android`; each point, where it stands, and who does it.

## Backend: done

| # | Point | Change | Where |
|---|---|---|---|
| 1 | Per-member resync flag reached only the first device; lost if the response was lost | Resync judged per device by `baseRev` vs `members.access_changed_rev` | Branch `fix/sync-consistency`, migration `0013` |
| 1b | A device paging from `0` was sent back forever once the purge passed its cursor | Purge check also needs `baseRev < sync_counter.purge_marker_rev` | Same |
| 2 | `move-keys` renamed keys without a new `rev`: devices never pulled the new key | Each renamed row takes a rev under the counter lock | Same |
| 3 | Deploy ran without waiting for CI | `deploy.yml` calls `ci.yml` first; image builds only when it passes | Same |
| 8 | Every request asked Firebase whether the token was revoked | Only role-gated routes, account, invitations and the WebSocket ask | Same |
| 9 | One counter row serializes every push | Kept; limit and revisit trigger written as [B11](../architecture/backend/00-overview.md#xi-b11--one-locked-counter-row-serializes-every-push) | Docs |
| 14 | `413` and `429` answered without a log line | Both log a warning with URL and size or IP | Same branch |
| 15 | Every 4xx from Fastify became `400` | Status kept (`415`…); body still `bad_request` | Same branch |

## Docs: done

| # | Point | Change |
|---|---|---|
| 5 | App specs copied the API by hand and drifted | Team calls added to both [iOS](../plans/ios/03-backend.md) and [Android](../plans/android/03-backend.md) specs; generation proposed in [api-client-generation](../guides/api-client-generation.md) |
| 6 | Sync logic written twice | Native apps, one contract: [sync fixtures](../api/sync-fixtures.md) both apps must pass |
| 7 | Docs duplicated across three repos | Every doc moved here; each repo keeps `README.md` and a `docs/README.md` pointer |

## Apps: for the owner

Claude does not write app code; each row is ready to pick up.

| # | App | Point | Do | Done when |
|---|---|---|---|---|
| 4 | iOS | Backend contract never run by a client | Build F02–F04 (sign-in, pull/push) against the local backend ([local-testing-with-ios](../guides/backend/local-testing-with-ios.md)) | Fixtures 01–06 pass; a project made on the simulator shows in `/docs` pull |
| 5 | Both | Hand-typed API | Pick a generator from [api-client-generation](../guides/api-client-generation.md) | No path string in app code |
| 6 | Both | Sync engines | Run [sync fixtures](../api/sync-fixtures.md) in unit tests | Same cases green on both |
| 11 | iOS | 17 empty `.gitkeep` folders (12 in `Packages/PlatformKit`) | Delete them; make a folder with its first file | `git ls-files '*.gitkeep'` empty |
| 12 | iOS | `TestFailStartupStep` is never used | Delete it, or move it to the test target | No reference outside tests |
| 13 | iOS | `StartupSequence` logs only the error type | Log the error itself (`privacy: .public` on the step, `.private` on the message) | A failed step names its cause in Console |
| 16 | Android | Template project: R8 off, Java 11, no CI | Turn on `optimization` for release, target JVM 17, add a CI like iOS `pr-checks.yml` (lint, build, unit tests, gitleaks) | Release build minified; CI green on a PR |
| 17 | Both | The Xcode project and README still point at the old `docs/` paths | Run `xcodegen` (the `docs` file group now holds only the pointer); update links in `.gitignore`, `Fastfile`, `project.yml`, CI comments to this repo | No link to a missing doc |

## Contract change the apps must follow

| Before | After |
|---|---|
| `POST /sync/pull { since, limit }` | `{ since, limit, baseRev }` once `since > 0` |
| Response `{ changes, nextRev, hasMore }` | Adds `baseRev`; store it with the cursor |
| `resyncRequired` from a per-member flag | Per device, from `baseRev`; a pull from `0` never gets it |
