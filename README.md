# SiteLog docs

<dl><dd>

Every spec, guide, design page and roadmap of SiteLog: backend, iOS and Android. Code repos keep only their `README.md` and a `docs/README.md` pointer.

</dd></dl>

## Repos

<dl><dd>

| Repo | Holds | Docs here |
|---|---|---|
| [site-log-be](https://github.com/DAMHONGDUC/site-log-be) | API, worker, AWS CDK, `docs/openapi.json` | [backend/](docs/backend/architecture/00-overview.md): [api](docs/backend/api/01-api.md), [architecture](docs/backend/architecture/00-overview.md), [guides](docs/backend/guides/feature-guide/README.md) |
| [site-log-ios](https://github.com/DAMHONGDUC/site_log_swift_ui) | iOS app | [ios/](docs/ios/plans/00-overview.md): [plans](docs/ios/plans/00-overview.md), [guides](docs/ios/guides/feature-guide/README.md) |
| [site-log-android](https://github.com/DAMHONGDUC/site-log-android) | Android app | [android/](docs/android/plans/00-overview.md): [plans](docs/android/plans/00-overview.md), [guides](docs/android/guides/feature-guide/README.md) |

- Full index: [docs/README.md](docs/README.md).
- One source of truth per fact: the API contract is [01-api](docs/backend/api/01-api.md) (generated detail: `site-log-be/docs/openapi.json`); app specs link to it.

</dd></dl>

## Working with it

<dl><dd>

| Task | Command or rule |
|---|---|
| Check out next to the code repos | `site-log-work-space/site-log-docs`; agent files in the app repos link here as `../site-log-docs/…` |
| Preview the design pages | `python3 -m http.server 8765 --directory docs/design`, then `http://localhost:8765/foundation/1-foundations.html` |
| Re-indent after editing a `.md` | `python3 tools/indent-md.py README.md docs` |
| Change the API contract | Edit [01-api](docs/backend/api/01-api.md) and [sync fixtures](docs/backend/api/sync-fixtures.md) in one commit, with the backend change |

</dd></dl>
