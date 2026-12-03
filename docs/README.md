# Docs index

<dl><dd>

| Folder | Holds |
|---|---|
| [backend/](backend/architecture/00-overview.md) | [api](backend/api/01-api.md) (every endpoint, error and message; [sync fixtures](backend/api/sync-fixtures.md) both apps pass), [architecture](backend/architecture/00-overview.md), [guides](backend/guides/feature-guide/README.md) S0–S10 with [local development](backend/guides/local-development.md) and [local testing with iOS](backend/guides/local-testing-with-ios.md), [release](backend/release/04-aws-operations.md), [roadmap](backend/status/backend-roadmap.md) |
| [ios/](ios/plans/00-overview.md) | [plans](ios/plans/00-overview.md) 00–06, [guides](ios/guides/feature-guide/README.md) S0–S10, [SwiftUI rules](ios/rules/swiftui-rules.md), [CI/CD diagram](ios/release/ios-ci-cd-pipeline.svg), [roadmap](ios/status/ios-roadmap.md) |
| [android/](android/plans/00-overview.md) | [plans](android/plans/00-overview.md) 00–06, [guides](android/guides/feature-guide/README.md) S0–S10, [Compose rules](android/rules/compose-rules.md), [roadmap](android/status/android-roadmap.md) |
| [design/](design/00-design-plan.md) | [Design plan](design/00-design-plan.md); pages [foundation](design/foundation/1-foundations.html), [ios](design/ios/2-ios.html), [android](design/android/3-android.html), [flows](design/flows/4-flows.html), [system-design](design/system-design/5-system-design.html); [shared](design/shared/tokens.js) tokens and kit; [app-icon](design/app-icon/preview.html); [Figma sync](design/figma-sync/README.md) |
| [status/](status/improvements-2026-12.md) | [Improvements from the 2026-12-02 review](status/improvements-2026-12.md), across all three repos |

</dd></dl>

## Inside each platform folder

<dl><dd>

| Subfolder | Holds | backend | ios | android |
|---|---|---|---|---|
| `api/` | Contract the apps code against | ✓ | | |
| `architecture/` | Structure, database, sync, roles | ✓ | | |
| `plans/` | App specs 00–06 | | ✓ | ✓ |
| `guides/` | Sprint guides S0–S10, how-tos | ✓ | ✓ | ✓ |
| `rules/` | UI framework rules for agents | | ✓ | ✓ |
| `release/` | Deploy, CI/CD | ✓ | ✓ | |
| `status/` | Roadmap with ticks | ✓ | ✓ | ✓ |

</dd></dl>
