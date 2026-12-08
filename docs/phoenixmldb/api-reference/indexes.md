---
title: Indexes API
description: Index configuration, enabling indexing, rebuilding, and the full-text search surface
sort: 3
---

# Index API

Indexes are configured on `ContainerOptions.Indexes` — a fluent `IndexConfiguration` builder (`PhoenixmlDb.Core`) — when a container is created. `DocumentDatabase.AddIndexAsync`, `DropIndexAsync` and `ListIndexes` add, drop and list the indexes of an existing container ([below](#adding-dropping-and-listing-indexes)). See [Indexing](../indexing.md) for a conceptual walkthrough and [Full-Text Search](../full-text-search.md) for the full-text index in depth.

## `IndexConfiguration`

Reached via `ContainerOptions.Indexes` inside the `configure` delegate passed to `CreateContainerAsync` / `OpenOrCreateContainerAsync`. Every `Add*Index` method returns `this`, so calls chain.

### AddNameIndex

```csharp
IndexConfiguration AddNameIndex(string? namespaceUri = null)
IndexConfiguration AddNameIndex(Uri? namespaceUri = null)
```

Speeds up element/attribute name lookups. Pass a namespace URI to restrict the index to that namespace, or `null` to index names in every namespace. Because both overloads default to `null`, calling `AddNameIndex()` with no argument is ambiguous (`CS0121`) — pass an explicit `(string?)null` / `(Uri?)null`, or a real URI.

```csharp
opts.Indexes.AddNameIndex((string?)null);
```

### AddPathIndex

```csharp
IndexConfiguration AddPathIndex(string pathPattern)
```

Records the nodes a path pattern matches. `pathPattern` is an optional `/` or `//`, then name or `*` steps separated by `/` or `//`, with an optional `@name` or `@*` last step — e.g. `"/product/name"`, `"//customer/address"`. Each `//` matches at any depth. This Core builder accepts any text; the engine refuses any other pattern with `PathPatternException` (a `PhoenixmlDb.Storage` type) when the definition enters it (`CreateContainerAsync`, `AddIndexAsync`); see [Indexing: Path patterns](../indexing.md#path-patterns). Call it once per path; there is no multi-path overload, so index several paths with successive chained calls:

```csharp
opts.Indexes
    .AddPathIndex("/product/name")
    .AddPathIndex("/product/category");
```

### AddValueIndex

```csharp
IndexConfiguration AddValueIndex(string pathPattern, XdmValueType valueType, string? collation = null)
```

Enables typed range queries and sorting. `valueType` is `PhoenixmlDb.Core.XdmValueType`:

```
XdmString, XdmInteger, XdmLong, XdmDecimal, XdmDouble, XdmFloat,
Boolean, DateTime, Date, Time, Duration, AnyUri, QName,
Base64Binary, HexBinary
```

```csharp
opts.Indexes.AddValueIndex("/product/price", XdmValueType.XdmDecimal);
```

`collation` is `null` (binary/codepoint comparison) unless you need locale-aware string ordering.

### AddFullTextIndex

```csharp
IndexConfiguration AddFullTextIndex(string? pathPattern = null, FullTextIndexOptions? options = null)
```

Declares a Lucene-backed full-text index — see [Full-Text Search](../full-text-search.md) for the write path, staleness guarantee, and operational detail this page doesn't repeat. `pathPattern` of `null` indexes **every element**, not the document as a whole.

```csharp
opts.Indexes.AddFullTextIndex("/product/description", new FullTextIndexOptions
{
    Language = "en",
    Stemming = true,
    CaseSensitive = false,
});
```

`FullTextIndexOptions` (`PhoenixmlDb.Core`):

| Property | Type | Default | Notes |
|----------|------|---------|-------|
| `Language` | `string` | `"en"` | |
| `CaseSensitive` | `bool` | `false` | |
| `Stemming` | `bool` | `true` | |
| `StopWords` | `IReadOnlySet<string>?` | `null` | **Accepted but has no effect** — nothing reads it yet. |

### AddMetadataIndex

```csharp
IndexConfiguration AddMetadataIndex(XdmQName metadataName, XdmValueType valueType = XdmValueType.XdmString)
IndexConfiguration AddMetadataIndex<T>(MetadataProperty<T> descriptor, XdmValueType valueType = XdmValueType.XdmString)
```

Enables efficient queries by document metadata key/value. The name is a qualified `XdmQName` (`PhoenixmlDb.Xdm`), not a bare string — metadata itself is namespaced (see [Metadata](../metadata.md)), and an index declared for one namespace's key does not answer for another's.

The string-name metadata methods (`SetMetadataAsync(documentName, "status", ...)`) place the name in the container's default metadata namespace, so index that qualified name. Setting `DefaultMetadataNamespace` explicitly makes the name easy to build before the container exists:

```csharp
using PhoenixmlDb.Xdm;

const string meta = "https://example.com/meta";
var status = new XdmQName(db.GetOrCreateNamespaceId(meta), "status");

var docs = await db.CreateContainerAsync("docs", opts =>
{
    opts.DefaultMetadataNamespace = meta;
    opts.Indexes.AddMetadataIndex(status, XdmValueType.XdmString);
});

await docs.SetMetadataAsync("d1.xml", "status", "draft");   // indexed under {meta}status
```

### EnableStructuralIndex

```csharp
IndexConfiguration EnableStructuralIndex(bool enabled = true)
```

Controls the parent-child/sibling index that accelerates axis navigation (`parent::`, `ancestor::`, `following-sibling::`, ...). Enabled by default; disable only for containers that are never navigated with XQuery axis steps.

## Enabling and running indexing

### `DocumentDatabase.EnableIndexing()`

```csharp
// PhoenixmlDb.Indexing
public static IndexManager EnableIndexing(this DocumentDatabase db)
```

Declaring indexes in `ContainerOptions.Indexes` only records configuration; nothing is maintained until the owning process calls this once per `DocumentDatabase`. Returns the `IndexManager` used for every full-text operation below. Calling it again returns the manager already attached. The database owns the manager and disposes it when the database is disposed. Do not call it while holding a transaction from `BeginWriteAsync`: it may need the database write lock, which is not reentrant.

```csharp
using var db = DocumentDatabase.Open(dbPath);
var manager = db.EnableIndexing();
```

### `DocumentDatabase.RebuildIndexesAsync`

```csharp
ValueTask<IndexRebuildResult> RebuildIndexesAsync(string containerName, CancellationToken cancellationToken = default)
```

Requires `EnableIndexing()` to have been called first. Clears the container's previous index entries, walks every stored document, and re-indexes each one — clearing the container's stale flag as part of the same commit. It runs as one write transaction under the database write lock, so writes to every container wait for it; do not call it while holding a transaction from `BeginWriteAsync`. Throws `ContainerNotFoundException` for an unknown container name.

```csharp
var result = await db.RebuildIndexesAsync("products");
// result.DocumentsIndexed, result.EntriesRemoved, result.EntriesWritten
```

`IndexRebuildResult` is `sealed record IndexRebuildResult(long DocumentsIndexed, long EntriesRemoved, long EntriesWritten)`.

### `DocumentDatabase.ContainersWithStaleIndexes()`

```csharp
IReadOnlyList<string> ContainersWithStaleIndexes()
```

Names every container whose indexes may be missing entries, so queries against it scan instead of using the indexes until it is rebuilt: a container written to while indexing was not enabled, a container last written by an engine that predates stale-tracking, or one whose persisted full-text index was analyzed differently from how the current process analyzes (`EnableIndexing()` marks those).

It also names a container whose full-text index cannot be read; the full-text indexer marks those. See [Full-Text Search: An index that cannot be read](../full-text-search.md#an-index-that-cannot-be-read).

### `DocumentDatabase.RebuildStaleIndexesAsync`

```csharp
ValueTask<IReadOnlyDictionary<string, IndexRebuildResult>> RebuildStaleIndexesAsync(CancellationToken cancellationToken = default)
```

Rebuilds every container listed by `ContainersWithStaleIndexes()`, one at a time, and returns each result by container name. Meant for startup, after `EnableIndexing()`.

## Adding, dropping and listing indexes

### `DocumentDatabase.AddIndexAsync`

```csharp
ValueTask<IndexBuildHandle> AddIndexAsync(string containerName, IndexDefinition definition,
    AddIndexOptions? options = null, CancellationToken cancellationToken = default)
```

Stores the definition and starts an online build over the stored documents. Returns an
`IndexBuildHandle`; its `Completion` task finishes when the build is done. Only the added index is
pending: the container's other indexes stay `Complete` and in use. `AddIndexOptions.BatchSize`
(default 256, at least 1) sets the documents per build batch. Build an `IndexDefinition` with
`IndexConfiguration`:

```csharp
var definition = new IndexConfiguration()
    .AddValueIndex("/product/@price", XdmValueType.XdmDecimal)
    .Indexes.Single();
await (await db.AddIndexAsync("products", definition)).Completion;
```

Throws `ContainerNotFoundException` (no such container), `IndexAlreadyExistsException` (a different
index on the same target), `InvalidOperationException` (indexing not enabled) and
`PathPatternException` (the pattern is not a path pattern). An identical definition is a success that
changes nothing.

### `DocumentDatabase.DropIndexAsync`

```csharp
ValueTask DropIndexAsync(string containerName, IndexDropTarget which, CancellationToken cancellationToken = default)
```

`IndexDropTarget` names the index by kind and target: `ValueIndex(string pathPattern)`,
`PathIndex(string pathPattern)`, `NameIndex(string? namespaceName = null)`,
`FullTextIndex(string? pathPattern = null)`, `MetadataIndex(XdmQName metadataName)`. A metadata
target matches the namespace and the local name. Throws `ContainerNotFoundException`,
`IndexNotFoundException` (no index matches the target), `IndexDropBusyException` (a full-text drop while another holder has the full-text indexer lease; nothing is changed; try again) and `InvalidOperationException` (indexing not
enabled).

### `DocumentDatabase.ListIndexes`

```csharp
IReadOnlyList<IndexInfo> ListIndexes(string containerName)
```

`IndexInfo(string Kind, string Target, IndexState State, string? BuildWatermark, string? FailureReason = null)`.
`IndexState` is `Complete`, `Building`, `Stale` or `Failed`. A metadata index's `Target` is its
EQName (`Q{}tag`, `Q{urn:x}tag`). See [Indexing: Index states](../indexing.md#index-states).

### `DocumentDatabase.WaitForIndexBuildsAsync`

```csharp
ValueTask WaitForIndexBuildsAsync(string? containerName = null, CancellationToken cancellationToken = default)
```

Runs every pending index build, or the named container's, to completion and returns. Continues a build
an earlier process left unfinished. A build that fails throws here, and a second call continues it.
Cancelling stops the wait, not the builds. Throws `InvalidOperationException` when indexing is not
enabled and `ContainerNotFoundException` for an unknown container.

## Full-text search (`IndexManager`)

These members live on the `IndexManager` returned by `EnableIndexing()`. Full detail, including the exactness guarantee while the background worker lags, is on the [Full-Text Search](../full-text-search.md) page — this is the member-by-member reference.

| Member | Signature | Purpose |
|--------|-----------|---------|
| `SearchFullText` | `IReadOnlyList<FullTextSearchHit> SearchFullText(ContainerId container, string text, int limit = 100)` | Search; throws `InvalidOperationException` if the container's indexes are stale or its full-text index cannot be read. |
| `PendingFullTextDocuments` | `IReadOnlyCollection<DocumentId> PendingFullTextDocuments(ContainerId container)` | Documents the Lucene index does not yet (or no longer) correctly reflect. |
| `CountFullTextIndexEntries` | `long CountFullTextIndexEntries(ContainerId container)` | Diagnostic: entries currently held in the Lucene index. |
| `DrainFullTextQueueAsync` | `Task<int> DrainFullTextQueueAsync(DocumentDatabase db, int batchSize = 500, CancellationToken ct = default)` | Applies up to `batchSize` queued documents in one LMDB write transaction; returns the count indexed. |
| `StartFullTextIndexing` | `IAsyncDisposable StartFullTextIndexing(DocumentDatabase db, FullTextIndexingOptions? options = null)` | Starts a background drain loop; disposing stops it and awaits completion. |

`FullTextSearchHit` is `readonly record struct FullTextSearchHit(DocumentId Document, NodeId Node, double Score)`.

`FullTextIndexingOptions` (`PhoenixmlDb.Indexing`) controls the background loop:

| Property | Type | Default | Notes |
|----------|------|---------|-------|
| `BatchSize` | `int` | `500` | Maximum queued documents applied per drain. |
| `Budget` | `TimeSpan` | `2s` | Per-batch time budget; bounds worst-case shutdown latency. |
| `IdleDelay` | `TimeSpan` | `500ms` | How long the loop waits after a batch drains nothing. |

## Error Handling

`SearchFullText` throws `InvalidOperationException` when the container's indexes are stale — call `RebuildIndexesAsync` first (see [Rebuilding](../full-text-search.md#rebuilding)) — or while its full-text index is being built. `RebuildIndexesAsync`, `AddIndexAsync`, `DropIndexAsync` and `WaitForIndexBuildsAsync` throw `InvalidOperationException` if `EnableIndexing()` was never called. A path pattern that is not a path pattern throws `PathPatternException` (an `ArgumentException`) whose message names the position. `AddIndexAsync` throws `IndexAlreadyExistsException` when a different index already covers the same target.

## Next Steps

| Concepts | Execution | Optimization |
|----------|-----------|--------------|
| **[Indexing](../indexing.md)**<br>Indexing concepts | **[Queries API](queries.md)**<br>Query execution | **[Full-Text Search](../full-text-search.md)**<br>The full-text index in depth |
