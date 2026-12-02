# SiteLog docs

Every spec, guide, design page and roadmap of SiteLog: backend, iOS and Android. Code repos keep only their `README.md` and a `docs/README.md` pointer.

## Repos

| Repo | Holds | Docs here |
|---|---|---|
| [site-log-be](https://github.com/DAMHONGDUC/site-log-be) | API, worker, AWS CDK, `docs/openapi.json` | [api](docs/api/01-api.md), [architecture/backend](docs/architecture/backend/00-overview.md), [guides/backend](docs/guides/backend/feature-guide/README.md) |
| [site_log_swift_ui](https://github.com/DAMHONGDUC/site_log_swift_ui) (`site-log-ios`) | iOS app | [plans/ios](docs/plans/ios/00-overview.md), [guides/ios](docs/guides/ios/feature-guide/README.md) |
| [site-log-android](https://github.com/DAMHONGDUC/site-log-android) | Android app | [plans/android](docs/plans/android/00-overview.md), [guides/android](docs/guides/android/feature-guide/README.md) |

## Layout

```mermaid
flowchart LR
    API["api/<br/>01-api, sync fixtures"] --> Plans["plans/<br/>ios, android, design"]
    API --> Arch["architecture/backend"]
    Plans --> Guides["guides/<br/>backend, ios, android"]
    Arch --> Guides
    Guides --> Status["status/<br/>roadmaps, improvements"]
```

- Full index: [docs/README.md](docs/README.md).
- One source of truth per fact: the API contract is [01-api](docs/api/01-api.md) (generated detail: `site-log-be/docs/openapi.json`); app specs link to it.

## Working with it

| Task | Command or rule |
|---|---|
| Check out next to the code repos | `site-log-work-space/site-log-docs`; agent files in the app repos link here as `../site-log-docs/…` |
| Preview the design pages | `python3 -m http.server 8765 --directory docs/plans/design`, then `http://localhost:8765/html/1-foundations.html` |
| Re-indent after editing a `.md` | `python3 tools/indent-md.py README.md docs` |
| Change the API contract | Edit [01-api](docs/api/01-api.md) and [sync fixtures](docs/api/sync-fixtures.md) in one commit, with the backend change |
