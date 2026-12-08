---
title: Server Configuration
description: Every PhoenixmlDb server setting — storage, full-text indexing, schema validation — with defaults, startup validation, legacy keys and the startup summary
sort: 3
---

# Server Configuration

Both servers, the gRPC server and the REST server, read standard .NET configuration:
`appsettings.json`, `appsettings.<Environment>.json`, environment variables and command-line
arguments, later sources winning. As environment variables, write `__` between levels:
`PhoenixmlDb:Storage:DataPath` becomes `PhoenixmlDb__Storage__DataPath`.

**Settings are validated at startup.** A bad value stops the server, and the error names the key.

Other sections are documented with their features:
[Authentication](server-mode.md#authentication) (`Auth`, `PhoenixmlDb:Auth`),
[Resource Access](../resource-access.md) and [XQuery Library Modules](../xquery-modules.md#settings)
(`PhoenixmlDb:ResourceAccess`),
[gRPC endpoints](server-mode.md#grpc-server) (`PhoenixmlDb:Endpoints`) and
[Cluster Mode](cluster-mode.md) (`PhoenixmlDb:Raft`).

## Storage

`PhoenixmlDb:Storage` applies to **both** servers.

| Setting | Default | Notes |
|---|---|---|
| `DataPath` | `{ContentRoot}/data` | A relative path resolves against the content root. |
| `MapSizeMb` | the engine default: 50 GiB in a 64-bit process, 1 GiB in a 32-bit process | The storage map size in MB. If an existing store already holds that much data or more, the server refuses to start: a smaller map would make it read-only. |
| `MaxReaders` | `126` | Reader slots: read transactions of every kind open at one moment. At least 1. See [Reads During Writes: Limits on readers](../reads-during-writes.md#limits-on-readers). |
| `MaxReadTransactions` | a quarter of `MaxReaders`, at most 32: `31` | Read transactions from `BeginRead` open at one moment. At least 1, at most half of `MaxReaders`; another value stops startup. |
| `MaxConcurrentQueries` | half of `MaxReaders`: `63` | Queries running at one moment. At least 1, and at most `MaxReaders` less `MaxReadTransactions` and a reserve of an eighth of `MaxReaders` (with the defaults at most 80); another value stops startup. |
| `ReadTransactionMaxLifetimeSeconds` | unset: no limit | The longest a read transaction from `BeginRead` stays open. |
| `CreateIfMissing` | `true` | When `false`, a missing data directory stops startup and nothing is created. |

In an embedded host, `DocumentDatabase` throws `ArgumentException` ("Invalid LmdbStorageOptions: …", naming the option) when it is opened with a value of `MaxReadTransactions` or `MaxConcurrentQueries` outside these limits.

```json
{
  "PhoenixmlDb": {
    "Storage": { "DataPath": "/var/lib/phoenixml", "MapSizeMb": 102400 }
  }
}
```

## Full-text indexing

`PhoenixmlDb:Indexing:FullText` applies to the **gRPC server** only. It tunes the background worker
that applies queued full-text entries (see [Full-Text Search](../full-text-search.md)). The REST
server runs no background full-text worker, so it ignores this section with a warning.

| Setting | Default | Rule |
|---|---|---|
| `BatchSize` | `500` | at least 1 |
| `BudgetMs` | `2000` | at least 1 |
| `IdleDelayMs` | `500` | at least 0 |

## Schema validation

`PhoenixmlDb:Validation` applies to the **REST server**.

| Setting | Default | Notes |
|---|---|---|
| `BasePath` | `./schemas` | A blank value fails startup. |
| `BundlePath` | `./bundles` | A blank value fails startup. A folder of bundle archives (`{bundleId}.zip`). Schema bundles are kept in the database (container `_eps_schema_bundles`). At startup the server imports each archive in this folder that the database does not have, once; on a cluster, the leader imports its own folder each time it becomes leader. The files are not deleted. Bundles are not read from the folder after the import. |
| `AllowHttpResolution` | `false` | Whether http(s) schema locations are fetched. An http(s) location also needs its origin in `PhoenixmlDb:ResourceAccess:AllowedHttpOrigins`. |
| `CacheExpirationMinutes` | `60` | How long compiled schemas stay cached. At least 1. |
| `MaxErrorsCeiling` | `1000` | The most findings one Schematron validation reports. A request's `MaxErrors` above it counts as this value. |
| `MaxCacheSize` | | Has no effect; a startup warning says so. |

`BasePath` is relative to the server's working directory. Which schema locations the validators
serve (registered schemas, files in `BasePath`, and locations allowed by
`PhoenixmlDb:ResourceAccess`) is described in
[Resource Access: Schema locations in the REST server validators](../resource-access.md#schema-locations-in-the-rest-server-validators).

## REST server resource limits

These sections apply to the **REST server**, except `RegexMatchTimeoutMs`, `MaxTimeoutSeconds`,
`MaxConcurrentQueriesPerApiKey` and the query compilation bounds (`MaxQueryTextLength`,
`MaxQueryDepth`, `MaxQueryNodes`, `MaxPathSteps`, `MaxArrowCount`, `LargeStackExecution`), which
apply to both.

### Queries: `PhoenixmlDb:Query`

| Setting | Default | Notes |
|---|---|---|
| `DefaultTimeoutSeconds` | `30` | Used when neither the request nor the container sets a timeout. |
| `MaxTimeoutSeconds` | `300` | Upper bound on any query timeout, in both servers. On the gRPC server it is also the limit of a request that names no `timeout_ms`. |
| `MaxConcurrentQueriesPerApiKey` | `16` | Queries one API key has running at one moment, in both servers (all callers together on a server without keys). One more is answered `503` `QUERY_LIMIT_API_KEY` (REST) or `ResourceExhausted` (gRPC) and does not wait. |
| `MaxResults` | `10000` | A request's `MaxResults` is clamped to this. |
| `DefaultPageSize` | `100` | Also used for document listings. |
| `MaxPageSize` | `1000` | |
| `EnableCaching` | `false` | Compiled-plan caching isn't available yet; `true` stops startup. |
| `CacheSize` | `100` | Stored compiled-query handles. An evicted or unknown handle returns `404`. |
| `RegexMatchTimeoutMs` | `2000` | 1 to 60000; a larger value stops startup. Bounds regular-expression evaluation in **both** servers, for every query and transformation: a regex that runs past it returns `504` (REST) or `DeadlineExceeded` (gRPC). A query cancelled during a match keeps running until the match ends or reaches this limit. |
| `MaxQueryTextLength` | `65536` | Both servers. The longest raw query text, in characters: every character, string literals and comments included. A longer query is refused before it is parsed. `0` means no limit. |
| `MaxQueryDepth` | `1000` | Both servers. The deepest query syntax tree, measured from the parsed tree. `0` means no limit. |
| `MaxQueryNodes` | `50000` | Both servers. The most expressions a query syntax tree may hold. `0` means no limit. |
| `MaxPathSteps` | `256` | Both servers. The most steps in one path expression, and predicates on one step. `0` means no limit. |
| `MaxArrowCount` | `20` | Both servers. The most arrow operators (`=>`, `=!>`) a query may use, counted from the parsed tree. `0` means no limit. |
| `LargeStackExecution` | `true` | Both servers. Parse, compile and evaluate each query on a dedicated thread with a large stack. It does not change what a query returns, its errors, cancellation or its time limit. |

**Query timeout.** The limit applied is the first that is set of the request's `TimeoutSeconds`,
the container's `QueryTimeoutSeconds` and `DefaultTimeoutSeconds`, then capped at
`MaxTimeoutSeconds`. It's checked between evaluation steps. When it's reached the server returns
`504 QUERY_TIMEOUT`, and the response's `limitSource` says which limit applied.
The limit covers the whole call: for a streamed answer it includes the time the client takes to
read the results. The gRPC server's limit is the request's `timeout_ms`, at most `MaxTimeoutSeconds`;
see [Reads During Writes: Time limits](../reads-during-writes.md#time-limits).

**Query compilation bounds.** A query over `MaxQueryTextLength`, `MaxQueryDepth`,
`MaxQueryNodes`, `MaxPathSteps` or `MaxArrowCount` is refused before it is compiled, with a message
that names the setting: `400` on the REST server (`POST /api/query/validate` reports it as a
validation error, `POST /api/query/compile` answers `400`), and `InvalidArgument` on the gRPC server.
A negative value stops startup. A query that needs a large inline string literal raises
`MaxQueryTextLength`, or passes the data as an external variable or a document. The request body is
bounded separately by `PhoenixmlDb:Documents:MaxRequestBodySize`. With `LargeStackExecution` off,
`MaxQueryDepth` is what keeps a query from overflowing the request thread's stack. Arrow chains are
bounded by `MaxQueryDepth`, because the parser turns each arrow into a function call.

The same bounds apply to embedded callers by default. Set `DocumentDatabase.QueryGuard` to change
them. They apply to query text; a query built from a `PhoenixmlDb.Linq` expression tree is not
bounded by them.

**Results.** `MaxResults` below 1 or `Skip` below 0 returns `400`. `HasMore` reports whether more
results exist, and `TotalCount` is the number of items returned.

### Documents: `PhoenixmlDb:Documents`

| Setting | Default | Over the limit |
|---|---|---|
| `MaxDocumentSize` | 10 MB | `413`, naming whether the server or the container limit applied |
| `MaxRequestBodySize` | 50 MB | `413` (the HTTP request limit) |
| `MaxMetadataSize` | 64 KB | `400` |
| `MaxTags` | `50` | `400` |
| `MaxTagLength` | `128` | `400` |

A write that doesn't grow a document's metadata is allowed even if the document is already over a
limit that has since been lowered.

### Transformations: `PhoenixmlDb:Transform`

| Setting | Default | Notes |
|---|---|---|
| `MaxExecutionTimeSeconds` | `60` | Over it returns `504`. |
| `MaxConcurrentTransforms` | by processor count | When reached, new transforms get `503`. Unset, it's min(16, max(4, 2 × processor count)): 4 on 1–2 cores, 8 on 4 cores, 16 on 8 or more. A configured value wins, may exceed 16, and must be at least 1. |
| `MaxAbandonedTransforms` | `4` | Transforms still running after their time limit; when reached, new transforms get `503`. |
| `StopGraceMilliseconds` | min(250 ms, time limit / 10) | How long a transformation still running at its time limit gets to end once it is cancelled. One that ends in that time is not abandoned. The answer is `504` either way. When set: at least 1, less than `MaxExecutionTimeSeconds` × 1000, at most 60000. Raise it where a loaded machine logs transformations as abandoned (event 3004) that end shortly after. |
| `MaxSourceNesting` | `2000` | How deep elements may nest in what a transformation reads (the document element is 1): the source, each pipeline step's source, the stylesheet and its modules, and a document the stylesheet loads. Entities count once expanded. 1 to 8192. |
| `MaxStylesheets` | `1000` | Registering beyond it returns `409`. |
| `AllowedOutputMethods` | `xml`, `html`, `xhtml`, `text`, `json` | A stylesheet whose `xsl:output` method isn't listed returns `400`, at registration and when it runs. A configured list replaces the default. |
| `CacheStylesheets` | `true` | |
| `StylesheetCacheSize` | `50` | |

The response content type follows the stylesheet's output method: `method="text"` returns
`text/plain`. Each transformation runs on its own thread, so a long-running or abandoned
transformation doesn't delay other requests.

### New containers: `PhoenixmlDb:Containers:Defaults`

| Setting | Default | Notes |
|---|---|---|
| `VersioningEnabled` | `false` | |
| `MaxVersions` | `20` | At least 1. |
| `ValidateOnWrite` | `false` | |
| `DefaultSchemaId` | | The schema's Id, or its Name when the name is unique. |
| `AllowJson` | `true` | |
| `DefaultNamespaces` | | Applied to new containers only. A prefix the XQuery compiler refuses, such as `fn`, stops startup. |

A container's own settings override these. In the API, the container fields `VersioningEnabled`,
`ValidateOnWrite`, `AllowJson`, `MaxDocumentSize`, `QueryTimeoutSeconds` and `MaxVersions` are
nullable: `null` means "use the server default". A `PUT` merges settings, so a field left out keeps
its stored value; a field can't be reset to the server default through `PUT`. `DefaultNamespaces`
are fixed when the container is created, and changing them on a `PUT` returns `400`.

## gRPC server transactions: `PhoenixmlDb:Transactions`

These settings apply to the transactions of `TransactionService.BeginTransaction` on the **gRPC
server**, read-only and read-write. The rules are in
[Reads During Writes: gRPC server: transactions](../reads-during-writes.md#grpc-server-transactions).

| Setting | Default | Rule |
|---|---|---|
| `LeaseSeconds` | `30` | A read-only transaction that no call has used for this long is ended. A use is a call that names the transaction: a read, a commit, a rollback. `GetTransactionStatus` is not a use. |
| `MaxLifetimeSeconds` | `300` | A read-only transaction that has been open this long is ended, used or not. |
| `WriteLeaseSeconds` | `5` | A read-write transaction that no call has used for this long is rolled back. A write is a use. |
| `WriteMaxLifetimeSeconds` | `30` | A read-write transaction that has been open this long is rolled back, used or not. |
| `CommitWaitSeconds` | `5` | How long a commit waits for the other calls on its transaction that are still running. |
| `MaxOpen` | `64` | Transactions open at one moment on the server. |
| `MaxOpenPerApiKey` | `16` | Transactions open at one moment for one API key (for all callers together on a server without keys). At most `MaxOpen`. |

Each is 1 to 86400; another value stops startup. One more `BeginTransaction` at `MaxOpen` or
`MaxOpenPerApiKey` is answered `ResourceExhausted`.

## gRPC server dump and load

The settings under `PhoenixmlDb:Dump` apply to `AdminService.Dump` and `AdminService.LoadDump` on the **gRPC server**
([Server Mode: Dump and load over gRPC](server-mode.md#dump-and-load-over-grpc)). They are checked at
startup, and a refusal names the key.

| Setting | Default | Notes |
|---|---|---|
| `MaxTotalBytes` | 16 GiB | The most a dump that a client sends may decompress to. |
| `MaxEntryBytes` | 32 MiB | The most one entry of a dump that a client sends may declare. |
| `WriteStallTimeout` | 2 minutes | A dump message that the client does not take within this time ends the call. |
| `MaxSnapshotLifetime` | 1 hour | The longest a dump's read transaction lasts. The call then fails `Aborted`. |
| `MaxConcurrentDumps` | `1` | Dumps running at one moment. One more is refused `ResourceExhausted`. |
| `MaxConcurrentLoads` | `1` | Loads running at one moment. One more is refused `ResourceExhausted`. |

## Telemetry export

`PhoenixmlDb:Telemetry` applies to **both** servers. With no `OtlpEndpoint`, nothing is exported and
no telemetry providers are created.

| Setting | Default | Notes |
|---|---|---|
| `OtlpEndpoint` | (none) | An absolute `http` or `https` URI. An invalid value stops startup (the error doesn't repeat the value); it's masked in the startup summary. |
| `RecordQueryText` | `false` | See [query text](../logging.md#query-text) before turning it on. |
| `ServiceName` | `phoenixmldb-server` (gRPC) or `phoenixmldb-eps` (REST) | |

The protocol is OTLP over gRPC (port 4317) by default. For HTTP, set the **environment variable**
`OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf`; traces then go to `<endpoint>/v1/traces` and metrics to
`<endpoint>/v1/metrics`. The protocol is read from environment variables only, not from
`appsettings.json` or the command line, and the per-signal `OTEL_EXPORTER_OTLP_TRACES_PROTOCOL` /
`_METRICS_PROTOCOL` variables take precedence. Headers, such as authentication, come from
`OTEL_EXPORTER_OTLP_HEADERS`.

Each HTTP and gRPC request gets a server span, with the database spans as its children. An incoming
`traceparent` marked not sampled is honoured. Health endpoints (`/health*`, `/healthz`,
`grpc.health.v1`) and the Raft port are never traced.

## Legacy keys

Settings that moved are still accepted for **one release**. Each old key used logs a startup warning
(event id 3002) naming the old key and its replacement; values are never logged. If both the old and
the new key are set, the new key wins.

| Old key | Server | New key |
|---|---|---|
| `PhoenixmlDb:DataPath` | gRPC | `PhoenixmlDb:Storage:DataPath` |
| `Phoenixml:DataPath` | REST | `PhoenixmlDb:Storage:DataPath` |
| `Phoenixml:MaxVersionsPerDocument` | REST | `PhoenixmlDb:Containers:Defaults:MaxVersions` (the per-document version cap, default 20) |
| `Validation:*` | REST | `PhoenixmlDb:Validation:*` |

An old relative data path still resolves against the working directory, as it always did.

**Ignored keys.** `XrxServer:*` keys were never read by any release. They are now ignored with a
warning naming the replacement, so upgrading changes nothing for them:

| Ignored | Replacement |
|---|---|
| `XrxServer:Database:Path`, `MaxSizeMb`, `MaxReaders`, `CreateIfMissing` | `PhoenixmlDb:Storage:DataPath`, `MapSizeMb`, `MaxReaders`, `CreateIfMissing` |
| `XrxServer:Query:*` | `PhoenixmlDb:Query:*` |
| `XrxServer:DocumentLimits:*` | `PhoenixmlDb:Documents:*` |
| `XrxServer:Transform:*` | `PhoenixmlDb:Transform:*` |
| `XrxServer:DefaultContainer:*` | `PhoenixmlDb:Containers:Defaults:*` |
`Validation:EnableXsd11` and `Validation:DefaultSchematronBinding` were never implemented and are
ignored with a warning.

## Startup summary

Each server logs one Information event at startup (event id 3001, `EffectiveConfiguration`) listing
every key that is **set**, one per line, as `key = value (source)`. Defaults aren't listed. The
source is `file:<name>`, `environment`, `command line`, `in-memory` or `legacy:<old key>`.

Secrets are shown as `***`: API keys and their hashes, the JWT secret, the cluster secret and
certificate passwords. The deprecated `Auth:ApiKey:Keys` dictionary is shown only as a count. The
summary is logged even when startup then fails validation, so it's the first place to look when a
server won't start.

## Startup events

| Event id | Meaning |
|---|---|
| 3001 | `EffectiveConfiguration`: the settings in use (see above) |
| 3002 | a legacy key was used, or an ignored key was set |
| 3003 | the regular-expression time bound couldn't be applied |
| 3004 | a transformation was abandoned at its time limit |
| 3005 | versioning is off but a version limit is configured |
| 3006 | `RegexMatchTimeoutMs` is higher than a time limit it should fit inside |
| 3007 | `TransformConcurrencyLimit`: the transform concurrency limit in force, and whether it was configured or derived from the processor count |
| 3008 | `HealthCheckFailed` (Error): a health check failed; the details are logged, not returned to the probe |
| 3009 | `TelemetryExportEnabled`: OTLP export is on; logs the endpoint's scheme, host and port only |
| 3010 | `ImplicitTimezone` (Information): queries and stylesheets use UTC |
| 3011 | `ImplicitTimezoneNotUtc` (Warning): Windows only, the machine's time zone is not UTC; see [Dates and Times](../dates-and-times.md#windows) |

Client errors (`4xx`) are logged at Information. Deliberate refusals, such as a schema type that
isn't supported for validation, return `501`.

## Embedded applications

An embedded application configures storage in code, with `LmdbStorageOptions` (for example
`MapSize`, `MaxReaders`, `MaxDatabases` and `CreateIfMissing`). `DocumentDatabase` validates them,
and an invalid value throws `ArgumentException`.
