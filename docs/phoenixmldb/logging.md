---
title: Logging and Telemetry
description: Supplying a logger, the log categories and stable event ids, and the metrics, traces and health the engine publishes
sort: 12
---

# Logging and Telemetry

The database logs through `Microsoft.Extensions.Logging`. Both servers route these events into
the host's logging, so they reach the console, structured logs and any other configured provider.
An embedded application supplies its own logger factory.

## Supplying a logger (embedded)

Set `LmdbStorageOptions.LoggerFactory` when you open the database:

```csharp
using Microsoft.Extensions.Logging;

using var loggerFactory = LoggerFactory.Create(b => b.AddConsole().SetMinimumLevel(LogLevel.Information));

var options = LmdbStorageOptions.Default with { LoggerFactory = loggerFactory };
using var db = new DocumentDatabase("./data", options);
```

- The database never disposes the factory; it stays yours.
- `DocumentDatabase.LoggerFactory` is never null.
- Logging can't throw into the database: a provider that throws doesn't affect it.
- Calling `AddProvider` on the database's factory does nothing, and never changes your own factory.
- The factory isn't part of the options' equality or `ToString`.

## Without a logger

When no factory is supplied, Information events are dropped, and Warning and above are written to
`System.Diagnostics.Trace`. That includes `BackupFailed` (1008), which is logged whether or not an
`OnBackupFailed` callback is set, and the cluster warnings 2012 and 2015–2017.

The process-exit errors (1002–1006) are always written to `Trace`, even when a factory is supplied,
because the host's logging may already be shut down when the process exits.

## Categories

| Category | Covers |
|---|---|
| `PhoenixmlDb.Storage` | opening and closing the database, process-exit disposal, backups |
| `PhoenixmlDb.Indexing` | the full-text indexing worker |
| `PhoenixmlDb.Cluster.Raft` | cluster replication (previously `PhoenixmlDb.Cluster.Raft.RaftNode`) |

## Event ids

Event ids, names and levels are **stable once released**; message text may change. Filter and
alert on the id or name, not the message.

### Storage (1000–1099)

| Id | Name | Level |
|---|---|---|
| 1000 | DatabaseOpened | Information |
| 1001 | DatabaseClosed | Information |
| 1002 | ProcessExitDisposalWaitAbandoned | Error |
| 1003 | ProcessExitDisposalThreadNotStarted | Error |
| 1004 | ProcessExitIndexShutdownFailed | Error |
| 1005 | ProcessExitIndexShutdownTimedOut | Error |
| 1006 | ProcessExitDisposalFailed | Error |
| 1007 | IndexConfigurationUnreadable | Warning |
| 1008 | BackupFailed | Error |
| 1009 | BackupCompleted | Information |
| 1010 | BackupCompactFallback | Warning |
| 1011 | BackupStagingCleanupFailed | Warning |
| 1012 | BackupDirectorySyncFailed | Warning |
| 1013 | BackupStaleStagingRemoved | Information |
| 1014 | BackupStagingSweepFailed | Warning |
| 1015 | RestoreDirectorySyncFailed | Warning |
| 1016 | MigrationStarted | Information |
| 1017 | MigrationCompleted | Information |
| 1018 | MigrationFailed | Error |
| 1019 | MigrationInterruptedRunRecovered | Warning |
| 1020 | MigrationCleanupFailed | Warning |
| 1021 | MigrationDirectorySyncFailed | Warning |
| 1025 | ValueIndexesOutdated | Warning |
| 1026 | UnknownQueryAstNodeType | Warning |
| 1027 | UnknownPlanOperatorType | Warning |
| 1030 | PathIndexesOutdated | Warning |
| 1031 | IndexPatternsOutdated | Warning |

Events 1026 and 1027 occur with a `PhoenixmlDb.XQuery` library of another version than the one the
database is pinned to, when a type in a query or a query plan is unknown to the database. Each event
is logged one time for each type in a process. Neither event occurs with the pinned version
([Installation](../getting-started/installation.md)).

| Event | When | Effect |
|---|---|---|
| 1026 | A query holds a node of a type that this build does not know | The query is evaluated once over the whole container; a query that reads the context item fails |
| 1027 | A query plan holds an operator of a type that this build does not know | An index lookup beneath that operator is not found; the query scans every document and gives the same answer |

### Indexing (1100–1199)

| Id | Name | Level |
|---|---|---|
| 1100 | FullTextBatchFailed | Error |
| 1101 | FullTextDocumentDropped | Error |
| 1102 | CallerCallbackThrew | Error |
| 1103 | FullTextIndexUnusable | Error |
| 1104 | IndexPatternUnusable | Warning |

Event 1103 is logged once for a container, by the full-text indexer, after the pass that marks the
container stale has committed: `PhoenixmlDb: the full-text index of container '<name>' cannot be
opened or updated; the container is marked stale. Full-text search refuses it and its other indexes
are not used until DocumentDatabase.RebuildIndexesAsync rebuilds them.` Who rebuilds it, and when,
is in [Full-Text Search: An index that cannot be read](full-text-search.md#an-index-that-cannot-be-read).

Events 1030, 1031 and 1104 are logged when a database opens, once per container (1104: per container
and index). They are described in
[Indexing: Indexes written in an earlier format](indexing.md#indexes-written-in-an-earlier-format).

### Cluster (2000–2099)

| Id | Name | Level |
|---|---|---|
| 2000 | NodeStarting | Information |
| 2001 | NodeStarted | Information |
| 2002 | NodeStopped | Information |
| 2003 | BecameFollower | Information |
| 2004 | BecameCandidate | Information |
| 2005 | BecameLeader | Information |
| 2006 | LeadershipTransferStarted | Information |
| 2007 | TimeoutNowReceived | Information |
| 2008 | TimeoutNowElection | Information |
| 2009 | SteppedDown | Information |
| 2010 | PeerRequestFailed | Warning |
| 2011 | ReplicationFanOutFaulted | Warning |
| 2012 | ApplyMetadataNameSkipped | Warning |
| 2013 | SnapshotCreated | Information |
| 2014 | SnapshotRestored | Information |
| 2015 | DeleteMetadataMalformedEntrySkipped | Warning |
| 2016 | DeleteMetadataNamesEmpty | Warning |
| 2017 | DeleteMetadataDocumentNotFound | Warning |
| 2018 | ProposalOutcomeUnknown | Warning |
| 2019 | ProposalNotApplied | Warning |
| 2022 | AppendFromOwnTermRefused | Warning |
| 2023 | CommitAdvanceFailed | Error |
| 2024 | TermStartEntryFailed | Error |
| 2025 | TermNotStored | Error |
| 2026 | ShutdownWorkNotEnded | Error |
| 2027 | CommittedEntryMissing | Error |
| 2028 | SlowAppendEntriesHandled | Warning |
| 2029 | LeaderSilentToPeer | Warning |
| 2030 | ApplyLagging | Warning |
| 2031 | CommittedEntryConflict | Critical |
| 2032 | StartingFromAppliedPosition | Information |
| 2033 | StartingWithNoAppliedPosition | Information |
| 2034 | WorkFaulted | Error |
| 2035 | CaughtUpAfterLag | Information |
| 2036 | CaughtUpAfterStart | Information |
| 2037 | PeerAnswersAgain | Information |
| 2038 | PeerAnswerLate | Warning |
| 2090 | StaleTimeoutNowIgnored | Debug |
| 2091 | RequestVoteReceived | Debug |
| 2092 | VoteGranted | Debug |
| 2093 | AppendEntriesReceived | Debug |
| 2094 | ElectionStarted | Debug |
| 2095 | ApplyCommandRejected | Warning |
| 2096 | ApplyFailed | Error |

`PeerRequestFailed` (2010) names the request (`RequestVote`, `AppendEntries` or `TimeoutNow`) and
the peer. For a `RequestVote` or `AppendEntries` it is written at most once a second for a peer, and
names the failures not logged. A node that is shutting down doesn't report its own shutdown as a peer
failure. `BecameCandidate` (2004) names the last `AppendEntries` the node accepted and the last to
arrive, how long ago and from whom, or that none came since the node started.

| Event | When |
|---|---|
| 2022 | A leader refused a replication request that claims its own term |
| 2023 | An error while the node advanced its commit index after a peer answered. An error of an apply is 2095 or 2096 |
| 2024 | A new leader could not append the entry that starts its term; the next write appends it |
| 2025 | The node could not store a new term or a vote in its Raft log; it stays in the term it stored |
| 2026 | At shutdown, work the node started itself (an election, the start of a term, replication) had not ended within 10 s; the node stopped without it. The message names the work |
| 2027 | A committed index has no entry in the node's Raft log. The node stopped applying at that index and its health is Unhealthy. Its Raft log must be rebuilt |
| 2028 | A follower took longer than the heartbeat interval to handle one AppendEntries request. Names the time waiting for its lock and storing, the entry count and the GC pause time. At most one a second |
| 2029 | A leader sent nothing to a peer for longer than twice the heartbeat interval. Names the gap and the GC pause time. At most one a second for each peer |
| 2030 | The commit index is more than 1,000 entries ahead of what the node has applied. Names both indexes. At most one a second |
| 2031 | A replication request would have replaced an entry at or below the node's commit index. The node refused it and kept its log. At most one a second |
| 2032 | The node starts after the entry its store applied last. Names that index and term and the last index of its Raft log |
| 2033 | The node's store records no applied position; the node applies its Raft log from index 1. Names the last index of the log |
| 2034 | Background work of the node (an election, a replication, the start of a term, the apply loop) ended with an error that no code of its own handled. Names the work and the error's type and stack |
| 2035 | The node has applied up to the commit index again after lagging it by more than 1,000 entries. Names the largest lag and how long since the lag first passed the bound |
| 2036 | Once after each start: the node has applied up to a commit index it was given. Names the entries applied since the start and the time since it |
| 2037 | A peer answered after requests to it failed. Names the number of failed requests and the time since the first |
| 2038 | A leader that sends to a peer has had no answer from it for longer than twice the heartbeat interval, and no request to it failed meanwhile. Names the time since the answer and since the last send. At most one a second for each peer |
| 2095 | Every node refuses the command of a committed entry. The entry counts as applied and nothing of it is written. Names the index and the command type |
| 2096 | Applying a committed entry failed with an error of the node. The node stopped applying at that index and its health is Unhealthy. Names the index and the error type |

See [Cluster Mode: The result of a write](deployment/cluster-mode.md#the-result-of-a-write).

### Server (3000–3099)

The server startup events are listed in the
[Server Configuration reference](deployment/server-configuration.md#startup-events). Events 3010 and
3011 report the implicit timezone; see [Dates and Times](dates-and-times.md#startup-log).

## Metrics and traces

The engine publishes metrics (`System.Diagnostics.Metrics`) and traces (`ActivitySource`) with no
OpenTelemetry dependency. Each area has one meter and one activity source:

| Name | Constant |
|---|---|
| `PhoenixmlDb.Storage` | `TelemetryNames.Storage` |
| `PhoenixmlDb.Indexing` | `TelemetryNames.Indexing` |
| `PhoenixmlDb.Cluster` | `TelemetryNames.Cluster` |

(`PhoenixmlDb.Storage.Diagnostics.TelemetryNames`.) Nothing is recorded when nothing is listening,
and a failing listener can't affect the database. Any `MeterListener`/`ActivityListener`,
`dotnet-counters` or `dotnet-trace` can read them, for example
`dotnet-counters monitor --counters PhoenixmlDb.Storage -p <pid>`.

### Storage metrics

| Metric | Type | Notes |
|---|---|---|
| `db.client.operation.duration` | histogram, seconds | Buckets 0.001–10 s. Tags: `db.system.name` = `phoenixmldb`, `db.operation.name` (`query`, `put`, `get`, `delete`), `db.collection.name` (the container), and `error.type` on failure. One series per container. |
| `phoenixmldb.storage.transactions` | counter | Tag `phoenixmldb.transaction.mode` (`read` or `write`); includes the engine's own transactions. On the gRPC server, the full-text worker's idle check adds about two read transactions a second (at the default 500 ms idle delay); they produce no spans. |
| `phoenixmldb.storage.map.usage` | bytes | Tag `db.namespace` (the data directory's last path segment). A high-water mark: it doesn't shrink after deletes. |
| `phoenixmldb.storage.map.limit` | bytes | Tag `db.namespace`. |

### Indexing metrics

| Metric | Notes |
|---|---|
| `phoenixmldb.indexing.fulltext.documents` | Tag `phoenixmldb.outcome` (`indexed` or `dropped`; dropped includes a container whose full-text index was removed). Counted after the batch commits. |
| `phoenixmldb.indexing.fulltext.batch.failures` | |

### Cluster metrics

All tagged `phoenixmldb.raft.node.id`; a node that has shut down drops out of the gauges.

| Metric | Notes |
|---|---|
| `phoenixmldb.raft.state` | 0 follower, 1 candidate, 2 leader (3 is reserved for a faulted node) |
| `phoenixmldb.raft.term`, `.commit_index`, `.applied_index` | |
| `phoenixmldb.raft.apply_lag` | never negative |
| `phoenixmldb.raft.elections` | |
| `phoenixmldb.raft.peer.request.failures` | Tag `rpc.method` (`RequestVote`, `AppendEntries`, `TimeoutNow`). A node's own shutdown isn't counted. |
| `phoenixmldb.raft.apply.metadata_skipped` | |
| `phoenixmldb.raft.snapshots` | Tag `phoenixmldb.snapshot.operation` (`create` or `restore`) |

### Traces

| Span | Notes |
|---|---|
| `{operation} {container}`, e.g. `query orders` | Kind Client, with the `db.*` tags above. The query text is never a tag. A query span doesn't include the query's internal work. |
| `phoenixmldb.transaction` | Write transactions only, tagged `phoenixmldb.transaction.outcome` (`commit` or `abort`). |
| `raft propose`, `raft snapshot create`, `raft snapshot restore`, `fulltext drain` | |

## OpenTelemetry (embedded)

The optional `PhoenixmlDb.OpenTelemetry` package (1.0.0-preview.1, not yet published on NuGet)
registers the engine's sources and meters with OpenTelemetry, and adds a storage health check:

```csharp
using OpenTelemetry.Metrics;
using OpenTelemetry.Trace;

services.AddOpenTelemetry()
    .WithTracing(tracing => tracing
        .AddPhoenixmlDbInstrumentation(o => o.RecordQueryText = false)   // first
        .AddOtlpExporter())                                             // then exporters
    .WithMetrics(metrics => metrics
        .AddPhoenixmlDbInstrumentation()
        .AddOtlpExporter());

services.AddHealthChecks().AddPhoenixmlDbStorage(sp => db, mapUsageDegradedPercent: 90);
```

- **Call `AddPhoenixmlDbInstrumentation` before adding any exporter.** With a simple exporter added
  first, the query text is lost; with a batching exporter it's a race.
- OTLP export needs the separate `OpenTelemetry.Exporter.OpenTelemetryProtocol` package.
- `AddPhoenixmlDbStorage` reports `database_unavailable` and `storage_map_nearly_full`; the threshold
  must be 1–100, and an overload resolves it from the service provider.

### Query text

Query text is recorded as `db.query.text` **only if you opt in** with `RecordQueryText = true`. It's
off by default.

**It is exported only when every tracer provider in the process that called
`AddPhoenixmlDbInstrumentation` has opted in.** While any provider that didn't opt in is alive, no
provider gets the query text; once that provider is disposed, the opted-in ones get it again.

**A listener that subscribes to the PhoenixmlDb sources without `AddPhoenixmlDbInstrumentation`**
(a raw `AddSource`, a wildcard source, or a bare `ActivityListener`) **is not counted, and it
receives the query text whenever another provider has opted in.** If query text must not reach a
listener, don't opt in anywhere in that process.

## Health (embedded)

`DocumentDatabase.GetHealth()` returns a `StorageHealth` (`IsOpen`, `ReadOnly`, `MapUsedBytes`,
`MapSizeBytes`, `MapUsedFraction`), and `RaftNode.GetHealth()` returns a `RaftHealth` (`State`,
`NodeId`, `LeaderId`, `Term`, `CommitIndex`, `AppliedIndex`, `ApplyLag`). Neither throws; a node that
has shut down reports Follower with no leader. The servers' health endpoints are described in
[Server Mode](deployment/server-mode.md#health-endpoints).
