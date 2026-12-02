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
| 5 | App specs copied the API by hand and drifted | Team calls added to both [iOS](../plans/ios/03-backend.md) and [Android](../plans/android/03-backend.md) specs; [01-api](../api/01-api.md) stays the one contract the apps code against (client generation dropped 2026-12-02) |
| 6 | Sync logic written twice | Native apps, one contract: [sync fixtures](../api/sync-fixtures.md) both apps must pass |
| 7 | Docs duplicated across three repos | Every doc moved here; each repo keeps `README.md` and a `docs/README.md` pointer |

## Apps: for the owner

Claude does not write app code. Each row has its docs ready: the step lives in the roadmap and guide linked.

| # | App | Point | Do | Roadmap · guide | Done when |
|---|---|---|---|---|---|
| 4 | iOS | Backend contract never run by a client | Build F02–F04 against the local backend ([local-testing-with-ios](../guides/backend/local-testing-with-ios.md)) | F02, F03, F04 · [F04](../guides/ios/feature-guide/S2-sync-engine/F04-sync-engine.md) | Fixtures 01–06 pass; a project made on the simulator comes back in a pull |
| 6 | Both | Sync engines | Cursor holds `nextRev` and `baseRev`; run every [sync fixture](../api/sync-fixtures.md) in unit tests | iOS and Android F04.3, F04.5 · [iOS F04](../guides/ios/feature-guide/S2-sync-engine/F04-sync-engine.md), [Android F04](../guides/android/feature-guide/S2-sync-engine/F04-sync-engine.md) | Same cases green on both |
| 11 | iOS | 13 package folders hold only a `.gitkeep`: `Core/Crypto` and 12 under `PlatformKit/` | Delete them; a package folder arrives with its first file. The 4 app folders (`App/Config`, `DeepLinks`, `Notifications`, `SiteLogTests/Presentation`) keep theirs | F00.7 · [00-overview §E.I](../plans/ios/00-overview.md#i-repo-layout), [F00](../guides/ios/feature-guide/S0-foundation-access/F00-foundation.md) | `git ls-files 'Packages/*.gitkeep'` empty |
| 13 | iOS | `StartupSequence` logs only the error type | Log the error itself: `\(error, privacy: .private)` | F00.7 · [F00 step 4](../guides/ios/feature-guide/S0-foundation-access/F00-foundation.md) | A failed step names its cause in Console |
| 16 | Android | Template project: R8 off, Java 11, no CI | Already planned: `sitelog.android.application` sets Java 21 and R8 in release; CI and guards follow | F00.0–F00.3 · [F00](../guides/android/feature-guide/S0-foundation-access/F00-foundation.md), [05-platform](../plans/android/05-platform.md) | F00.0–F00.3 ticked |
| 17 | iOS | The Xcode project and config comments still point at the old `docs/` paths | Run `xcodegen`; point the comments in `.gitignore`, `Fastfile`, `project.yml`, `pr-checks.yml`, `check-imports.sh`, `init.lua`, `.vscode/launch.json`, `DSColor.swift` at site-log-docs | F00.7 | No link to a missing doc |

## Dropped after checking the docs

| # | Point | Why |
|---|---|---|
| 5 | Generate the app API clients | Owner decision, 2026-12-02 |
| 12 | Delete the unused `TestFailStartupStep` | Kept on purpose: [F00](../guides/ios/feature-guide/S0-foundation-access/F00-foundation.md) uses it to try the startup failure screen |

## Contract change the apps must follow

| Before | After |
|---|---|
| `POST /sync/pull { since, limit }` | `{ since, limit, baseRev }` once `since > 0` |
| Response `{ changes, nextRev, hasMore }` | Adds `baseRev`; store it with the cursor |
| `resyncRequired` from a per-member flag | Per device, from `baseRev`; a pull from `0` never gets it |
