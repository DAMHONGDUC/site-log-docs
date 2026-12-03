# Sync contract fixtures

<dl><dd>

Each app writes its own sync engine (Swift, Kotlin); both must pass these cases, fed through a fake HTTP transport.

</dd></dl>

## Cases

<dl><dd>

| File | Rule it pins |
|---|---|
| [01-pull-from-zero-keeps-baserev](sync-fixtures/01-pull-from-zero-keeps-baserev.json) | A pull from `0` stores `nextRev` and `baseRev`; later pulls send `baseRev` |
| [02-pull-pages-until-done](sync-fixtures/02-pull-pages-until-done.json) | `hasMore: true` → pull again with `since = nextRev`, same `baseRev`; cursor moves per applied page |
| [03-pull-tombstone-deletes-locally](sync-fixtures/03-pull-tombstone-deletes-locally.json) | A row with `deletedAt` set is deleted locally |
| [04-pull-resync-wipes-and-restarts](sync-fixtures/04-pull-resync-wipes-and-restarts.json) | `resyncRequired` wipes synced tables and cursor, keeps the outbox, pulls from `0` |
| [05-push-results](sync-fixtures/05-push-results.json) | `applied` leaves the outbox; `superseded` adopts `serverRow`; `rejected` leaves and logs `reason` |
| [06-token-refresh-once](sync-fixtures/06-token-refresh-once.json) | `401` refreshes the token once and retries |

</dd></dl>

## Case shape

<dl><dd>

| Key | Holds |
|---|---|
| `given.cursor` | `{ since, baseRev }` before the run; `null` = never synced |
| `given.local` | Table → row ids in the local store |
| `given.outbox` | Pending mutations, in order |
| `exchange[]` | Each request the engine must send, and the response the fake returns |
| `expect` | Cursor, local ids, outbox and log lines after the run; `nextRequest` = the next pull it would send |

</dd></dl>

## Running them

<dl><dd>

```mermaid
flowchart LR
    Case["05-push-results.json"] --> Seed["seed store:<br/>projects 1111…, outbox 3"]
    Seed --> Run["engine.syncNow()"]
    Run --> Fake["fake transport:<br/>expects push, answers serverRev 52"]
    Fake --> Check["assert outbox 0,<br/>location code L1-server"]
```

| App | Where the runner lives | Plan |
|---|---|---|
| iOS | `DataLayer` tests, Swift Testing | [F04 sync engine](../../ios/guides/feature-guide/S2-sync-engine/F04-sync-engine.md) |
| Android | `data` unit tests, JUnit | [F04 sync engine](../../android/guides/feature-guide/S2-sync-engine/F04-sync-engine.md) |

- The fixtures are the source; copy them into each app's test resources at build time, never edit the copy.
- A contract change edits [01-api](01-api.md) and the fixtures in the same commit.

</dd></dl>
