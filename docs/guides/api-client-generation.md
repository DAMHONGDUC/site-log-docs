# API client generation

A generator reads the backend's `openapi.json` and writes the request and response types and calls, so no app types a path or a JSON field by hand.

## Why

| Today (hand-written) | Generated |
|---|---|
| Each app copies paths and fields from [01-api](../api/01-api.md) | Types come from [openapi.json](https://github.com/DAMHONGDUC/site-log-be/blob/main/docs/openapi.json) |
| The iOS and Android specs drifted: on 2026-12-02 neither listed `POST /invitations` or `PUT /projects/:id/members` | A new route shows up as a new method on the next build |
| A renamed field fails at runtime, on a device | A renamed field fails the app build |

## Flow

```mermaid
flowchart LR
    Routes["site-log-be route schemas"] -->|"npm run openapi"| Spec["docs/openapi.json<br/>(CI: openapi:check)"]
    Spec -->|build plugin| Swift["iOS DataLayer:<br/>Client.postSyncPull(body: since 41, baseRev 37)"]
    Spec -->|Gradle task| Kotlin["Android data:<br/>SyncApi.postSyncPull(PullBody(41, 500, 37))"]
```

## Candidates

Not added yet: each is a third-party dependency and needs the owner's yes, then a line in the app's decisions.

| App | Generator | Runtime it adds | Where it plugs in |
|---|---|---|---|
| iOS | `apple/swift-openapi-generator` (SwiftPM build plugin) | `swift-openapi-runtime`, `swift-openapi-urlsession` | `Packages/DataLayer` remote data sources; `PlatformKit/Networking` keeps retry, auth header, logging |
| Android | `org.openapi.generator` Gradle plugin, `kotlin` + `kotlinx_serialization` | Retrofit or Ktor client (one, pick with F02) | `data/remote`; DTOs stay internal, mappers turn them into domain types |

## Rules once adopted

| Rule | Why |
|---|---|
| Generated code is never edited and never committed | Regenerated on every build from one spec |
| The spec is pinned by commit (submodule or copied by a script with the BE commit id) | An app build is reproducible |
| Generated types stop at the data layer | Domain and UI keep their own types |
| `changes` in a pull stays `table → [JSON]`; each table decodes its own DTO | The spec types it as a free map |
