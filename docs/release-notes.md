---
title: Release Notes
description: PhoenixmlDb version history and changelog
sort: 5
---

## Unreleased: database server

### 1.0.0-preview.2 (unreleased)

The database packages are not yet published on NuGet.

This version contains:

- **XQuery library modules.** A query can `import module … at` a file or an http(s) URL, and call
  `fn:load-xquery-module`, in the embedded engine, the gRPC server and the REST server. See
  [XQuery Library Modules](phoenixmldb/xquery-modules.md).
- **One resource access allowlist**, `PhoenixmlDb:ResourceAccess`, for queries and stylesheets:
  allowed directories, allowed http(s) origins, and six size and count limits. See
  [Resource Access](phoenixmldb/resource-access.md).
- **Stylesheets read inside the allowlist** on the REST server: `xsl:import`, `xsl:include`, `doc`,
  `document`, the `unparsed-text` functions, `json-doc`, `xsl:source-document` and `xsl:merge`
  sources, from files and from http(s).
- **Schema imports in queries** (`import schema … at`), and `validate` returning typed nodes.
- **A document name rule**: a document name is a relative name inside its container, at most
  507 bytes in UTF-8. See [Documents & Storage: The name rule](phoenixmldb/documents-and-storage.md#the-name-rule).
- **LMDB 1.0.1 storage** (LightningDB 0.24.0), with detection of databases in the LMDB 0.9 format
  and the `PhoenixmlDb.Migrate` tool. See [Upgrading to LMDB 1.0](phoenixmldb/deployment/lmdb-upgrade.md).
- **Libraries**: PhoenixmlDb.Core 2.7.0, PhoenixmlDb.XQuery 3.2.0, PhoenixmlDb.Xslt 3.2.0. See
  [Installation](getting-started/installation.md). Full text follows XQuery and XPath Full Text 3.0,
  and existing full-text indexes are rebuilt once. See
  [Full-Text Search: How the index analyses text](phoenixmldb/full-text-search.md#how-the-index-analyses-text).
- **Server configuration** under one root, `PhoenixmlDb:*`, validated at startup, with a startup
  summary of the effective configuration. See
  [Server Configuration](phoenixmldb/deployment/server-configuration.md).
- **REST server**: error answers that lead with the XQuery/XSLT error code, schema locations for the
  validators, a transformation concurrency limit, and request variables for queries. See
  [Server Mode: Requests and errors](phoenixmldb/deployment/server-mode.md#requests-and-errors).
- **gRPC server**: error text that leads with the error code.

- **UTC everywhere.** A date-time without a timezone is UTC wherever the database stores, indexes or
  compares it; both servers and the embedded engine run queries and stylesheets in UTC. Typed dateTime metadata, dateTime
  index keys and API key `Expires` accept a fixed set of forms. See [Dates and Times](phoenixmldb/dates-and-times.md).
- **Value indexes** change how fast a query answers, never the answer, and are used only by the
  query shapes listed in [Indexing](phoenixmldb/indexing.md#value-index). A value index created by an
  earlier build is not used until it is rebuilt (warning 1025).
- **The result of a write on a cluster** is one of applied, not applied, or result not known, with
  `Raft:ProposalTimeoutMs` (default 5000). See [Cluster Mode](phoenixmldb/deployment/cluster-mode.md#the-result-of-a-write).
  A node stores its term and its vote in its Raft log first, and then acts on them (event 2025 when
  it cannot); a new leader starts its term with an empty entry (event 2024 when it cannot).
  The default heartbeat is 100 ms and the default election timeout is 1000–2000 ms, so a leader
  that fails is replaced in about 1–2 s. See [Cluster Mode: Timing](phoenixmldb/deployment/cluster-mode.md#timing).
- **Reads during writes.** Every read of a document returns one committed version, whole. A read
  transaction from `BeginRead` and a query each read one committed state. Read transactions,
  running queries and reader slots have limits (`ReaderLimitException`), and both servers limit the
  queries per API key. See [Reads During Writes](phoenixmldb/reads-during-writes.md).
- **The full-text index after a crash** opens and searches without a rebuild. An index that cannot
  be read marks its container stale (event 1103) until it is rebuilt. See
  [Full-Text Search: After a crash](phoenixmldb/full-text-search.md#after-a-crash).
- **Online index lifecycle.** `AddIndexAsync` and `DropIndexAsync` add and drop indexes on a live
  container, and gRPC and the XRX web API do the same, replicated on a cluster. Adding an index builds
  only that index; the others stay in use. `ListIndexes` reports each index's state, and
  `WaitForIndexBuildsAsync` waits for builds. See
  [Indexing: Adding and dropping indexes](phoenixmldb/indexing.md#adding-and-dropping-indexes).
- **Index path patterns** are names, `*` and `@name` steps, and each `//` means any depth. Any other
  pattern is refused with `PathPatternException`. See [Indexing: Path patterns](phoenixmldb/indexing.md#path-patterns).
- **Path index lookups** (`IndexManager.TryQueryByPath`, `QueryByPath`) answer only what evaluating the
  path would select. See [Indexing: Path Index](phoenixmldb/indexing.md#path-index).
- **Metadata indexes** are named by namespace and local name, as `Q{uri}local`. See
  [Metadata: Metadata Indexing](phoenixmldb/metadata.md#metadata-indexing).
- **Typed metadata reads back as written**: an `xs:dateTime` keeps its offset, an `xs:time` its
  fraction of a second, and an `xs:float` is reported as the `xs:double` it is. See
  [Metadata](phoenixmldb/metadata.md#typed-values-read-back-as-written).
- **JSON documents** keep every character of their strings. The XRX web API and the gRPC server answer
  with JSON text by default, and the caller can ask for the XML form (`Accept` on `…/content`, the
  `X-Json-Content-Form` header, the gRPC `json_form` field, `JsonReadForm` in the embedded API).
  Restoring a version of a JSON document stores JSON. See
  [JSON Storage](phoenixmldb/json-support/json-storage.md#reading-json-back).
- **New containers keep whitespace** (`PreserveWhitespace` is `true`). See
  [Documents & Storage: Container Options](phoenixmldb/documents-and-storage.md#container-options).
- **Container names** follow a rule, and names beginning with `_eps_` are reserved for the servers.
  See [Documents & Storage: Container names](phoenixmldb/documents-and-storage.md#container-names).
- **Document content rules**: a document nested more than 2,000 levels deep, or one that refers to an
  external entity, is refused. See [Documents & Storage: Storing Documents](phoenixmldb/documents-and-storage.md#storing-documents).
- **Deleting a container** removes its data: a purge removes the rows of a deleted container in
  batches. See [Documents & Storage: Container Operations](phoenixmldb/documents-and-storage.md#container-operations).
- **Portable dump and load**: `DumpAsync`, `LoadDumpAsync`, and over gRPC for admin keys. See
  [Documents & Storage: Portable dump and load](phoenixmldb/documents-and-storage.md#portable-dump-and-load).
- **Container queries** are evaluated once per document, once over the container, or once with no
  context item, by what the query reads. A query over `collection()` on an empty container answers as
  over an empty collection. See
  [Documents & Storage](phoenixmldb/documents-and-storage.md#once-per-document-or-once-over-the-container).
- **A query cannot change a stored document** (`XUST0002`), and a node passed in as an external
  variable is refused (`phx:XPDY9002`). See [Queries API: XQuery Update](phoenixmldb/api-reference/queries.md#xquery-update).
- **The untyped LINQ queryable** `container.AsQueryable()` returns `XmlElement` rows. See
  [LINQ Provider](phoenixmldb/linq-provider.md).
- **Query compilation bounds** on both servers and for embedded callers (`MaxQueryTextLength`,
  `MaxQueryDepth`, `MaxQueryNodes`, `MaxPathSteps`, `MaxArrowCount`, `LargeStackExecution`). See
  [Server Configuration](phoenixmldb/deployment/server-configuration.md#rest-server-resource-limits).
- **REST server**: DTD, RELAX NG and Schematron validation; schemas and bundles kept in the database;
  conditional writes with `If-Match` in one transaction. See
  [Server Mode](phoenixmldb/deployment/server-mode.md#rest-server-validation).
- **EPS Server (the gRPC server) also hosts the XRX web API**, on its TLS listener, with every write
  replicated under Raft. See [Server Mode](phoenixmldb/deployment/server-mode.md#the-xrx-web-api-on-eps-server).
- **Settings the engine does not apply are refused**: `ValidationMode.Schema`, gRPC
  `validate_on_insert`, `default_namespace` and `compression`, and XRX web API indexes with `Unique` or
  `Enabled = false`. gRPC `DeleteContainer` honours `force`, and deleting a container needs the admin
  scope. See [Server Mode](phoenixmldb/deployment/server-mode.md#requests-and-errors).
- **Cluster**: a write can also be refused by every node; a node whose apply fails stops and reports
  Unhealthy; a restarted node applies only the entries after its store's applied position. See
  [Cluster Mode](phoenixmldb/deployment/cluster-mode.md#an-apply-that-fails).

#### Behaviour you can see

With the libraries of this version:

| Area | Behaviour |
|---|---|
| Implicit timezone of a query or stylesheet | UTC on every path, embedded included. See [Dates and Times](phoenixmldb/dates-and-times.md). |
| `fn:transform` in a stylesheet run with the database's stylesheet policy | `FOXT0001: fn:transform is not available: the host's resource policy does not allow it`; `function-available('transform')` is `false`. See [Resource Access: fn:transform](phoenixmldb/resource-access.md#fn-transform). |
| The XSLT processor | Schema-aware: `system-property('xsl:is-schema-aware')` is `yes`; `xsl:import-schema` with an inline schema compiles it, and `validation=` / `type=` validate against the schemas imported. `validation=` and `type=` are not `XTSE1660`. |
| `xsl:import-schema` with a `schema-location` (embedded use of the database's stylesheet policy; the REST server refuses it) | The schema document, and each document it includes or imports, is read once, inside `AllowedFileRoots` / `AllowedHttpOrigins`. Schema documents count, with the stylesheet modules, against `MaxModules`, `MaxModuleBytes` and `MaxTotalModuleBytes`; `MaxModuleDepth` does not apply to them or to stylesheet modules. See [Resource Access: Stylesheets in embedded applications](phoenixmldb/resource-access.md#stylesheets-in-embedded-applications). |
| `xsi:schemaLocation` / `xsi:noNamespaceSchemaLocation` in a document a stylesheet validates | Not read |
| An `xsl:import` / `xsl:include` that a `use-when` excludes, and the modules named by a module whose root `use-when` excludes it | Not read, not checked, not counted against the module limits |
| A relative `href` under an `xml:base` in an imported module | Only the module under that base is read |
| `doc('file:/abs/x.xml')`, `unparsed-text('file:/abs/x.txt')` inside a stylesheet module | Answered like any location that is not available: HTTP `400` with `FODC0002` / `FOUT1170` |
| `doc('file:/x')` in a query | Asks for the document `file:///x`; a document stored under the name `file:/x` is found by its document URI |
| `validate type T { e }` with a simple type `T` and content valid against it | The element is valid; its typed value is an instance of `T` |
| `validate` in a query | Returns typed nodes: atomization, comparisons, arithmetic, `instance of element(*, T)`, `schema-element()` and `attribute(*, T)` follow the schema type. Stored documents stay untyped; validate in the query to get typed values. |
| Atomizing a validated element with element-only content | `FOTY0012` (`string()` works) |
| `validate strict` of an element with no declaration, including with no schema import | `XQDY0084` |
| `validate` of invalid content | `XQDY0027` |
| `. instance of schema-element(E)` on an unvalidated node | `false` |
| A value cast to, or atomized from, a schema-defined type | Is an instance of that type: `(t:qty cast as t:Qty) instance of t:Qty` is `true` |
| A date or dateTime outside the supported range | `FODT0001` |
| A reserved name in a named function reference (`attribute#0`, `element#1`, `if#1`) | `XPST0003` |
| `fn:unparsed-text`, `fn:unparsed-text-lines` with a requested encoding, characters XML does not allow | `FOUT1190` |
| `fn:unparsed-text-available(f, 'utf-7')` | `false` |
| `fn:load-xquery-module` of a module that needs a context item, none supplied | `XPDY0002` |
| An import chain longer than 64 modules | `XQST0059` at any `MaxModuleDepth` |
| `$err:code` and other qualified local variables inside a library module | Work |
| A map constructor entry whose value begins with a prefixed name (`map { 1: fn:true#0 }`) | Keeps its value |
| Schema import: binding `xml`/`xmlns`, a prefix with an empty target namespace, two imports of one namespace | Refused: `XPST0003`, with a message leading with `XQST0070` / `XQST0057` / `XQST0058` |
| `import schema` inside a library module | `XQST0009` |
| An unavailable stylesheet module | `XTSE0165: Cannot find stylesheet module '<href>'` |
| `fn:serialize` with no parameters, or with a map that names no method | The `xml` method: `serialize((true(), 'a'))` is `true a`; `serialize(map{'k':1})` is `SENR0001` |
| A stylesheet that is not guaranteed streamable, on the REST server | `XTSE3430` at compile time. The library's `StreamingFallback` is not a server setting |
| `json-doc('data.json')` (a relative URI with no base) | `FOUT1170`. Give an absolute path or URI inside `AllowedFileRoots` |
| `collection('/etc?select=*')` and other directory collections in a query | `FODC0002`: a query's `collection()` reads stored documents only |
| Cancelling a query | Also stops its compilation |

For code that calls the engine's stylesheet resolver directly (the `ResourceResolver` of
`ResourceAccessPolicy.ToStylesheetResourcePolicy`): a stylesheet module that is not supplied (not
allowed, not there, not readable, past a module limit, or a relative reference with no base) is
answered with `PhoenixmlDb.XQuery.Functions.XQueryException` (`XTSE0165`), as a document
(`FODC0002`) or text (`FOUT1170`) that is not supplied is. A module past a module limit is refused
each time it is asked for.

#### Known limits

- **Modules:** no modules stored in the database; no compiled-module cache; a predicate inside a
  module function is not answered from a value index; a module loaded only at run time does not
  change how the query is run; `fn:unparsed-text` and `fn:json-doc` in queries read files only;
  XSLT cannot import XQuery modules. See
  [XQuery Library Modules: Known limits](phoenixmldb/xquery-modules.md#known-limits).
- **Stylesheets on the REST server:** the constructs listed in
  [Not available in stylesheets](phoenixmldb/resource-access.md#not-available-in-stylesheets) are
  refused, and the limits in [Resource Access: Known limits](phoenixmldb/resource-access.md#known-limits)
  apply. A `match` pattern with a syntax error inside a predicate (`a[`, `a[1 +]`) is accepted by
  the library.
- **Validators:** `sch:extends href` and RELAX NG `externalRef` / `include` are not implemented.
- **A cluster write answered "result not known" may still be applied.** The three results of a
  write and what a caller does after each are in
  [Cluster Mode: the result of a write](phoenixmldb/deployment/cluster-mode.md#the-result-of-a-write).
- Reads in a cluster are node-local and not linearizable.
- The Raft log format has no version number.
- `PhoenixmlDb:Query:EnableCaching` cannot be turned on.
- Writes are serialized: one write commits at a time, and other writes wait.
- Migration tool: only linux-x64 is run; there is no disk-space check up front; a single value of
  about 2 GiB or more is untested.

#### Compatibility checklist for operators

Storage and platform:

- If your Linux host has glibc older than 2.38, the storage library does not load. Use a host with
  glibc 2.38 or newer, or the `aspnet:10.0` image.
- If you have a database, Raft log or backup written with LMDB 0.9, opening it throws
  `LmdbMigrationRequiredException`. Run `PhoenixmlDb.Migrate`; see
  [Upgrading to LMDB 1.0](phoenixmldb/deployment/lmdb-upgrade.md).
- An over-long or otherwise refused document name throws `InvalidDocumentNameException` (an
  `ArgumentException`) before anything is written.
- A new container keeps whitespace. Create it with `PreserveWhitespace = false` to strip indentation.
- A document nested more than 2,000 levels deep, or one that refers to an external entity, is refused
  with `DocumentContentRefusedException`.
- A container name with a control or invisible character, `/` or `\`, or more than 511 bytes is
  refused. Names beginning with `_eps_` are reserved on the servers.
- A full-text index is rebuilt once on upgrade. Until then full-text search on its container is
  refused.

Indexes:

- An index pattern that is not a path pattern is refused with `PathPatternException`. A stored one is
  reported `Failed` (event 1104): drop it and add it again with a pattern.
- A container logged with event 1030 or 1031 needs `RebuildIndexesAsync` (or the servers' rebuild)
  before its path lookups, value lookups through a `//` pattern and full-text searches answer.
- `IndexManager.QueryByPath` throws `InvalidOperationException` for a path it cannot answer exactly;
  use `TryQueryByPath`.
- `ContainerOptions.ValidationMode = Schema` is refused with `ArgumentException`.
- Metadata indexes are listed and dropped by their EQName (`metadata:Q{}tags` for the REST server's
  tags index).

Configuration:

- `Phoenixml:DataPath`, `PhoenixmlDb:DataPath`, `Phoenixml:MaxVersionsPerDocument` and
  `Validation:*` apply for this release, with warning 3002. Rename them; see
  [Legacy keys](phoenixmldb/deployment/server-configuration.md#legacy-keys).
- `XrxServer:*` keys are ignored, with a warning. Set the `PhoenixmlDb:*` key the warning names.
- `PhoenixmlDb:Query:EnableCaching: true` stops startup. Remove it.
- `PhoenixmlDb:ResourceAccess:AllowStylesheetFileAccess` in the configuration stops startup.
  Remove it.
- Any `PhoenixmlDb:*` value out of range stops startup with a message that names the key.
- Container versioning on the REST server is off by default. Set
  `PhoenixmlDb:Containers:Defaults:VersioningEnabled: true` or enable it per container.
- On the gRPC server, `/healthz` is a deprecated alias of `/health` for one release. Use `/health`.

Queries:

- `fn:doc`, `fn:doc-available`, `fn:collection` and `fn:uri-collection` resolve stored documents
  only. A file path or URL that names no stored document is `FODC0002` / `false`.
- A relative location with no base in a query or module is `XQST0059` / `FOQM0002` / `FOUT1170`.
  Use an absolute location or `declare base-uri`.
- A query that reads files or imports modules needs the directories in
  `PhoenixmlDb:ResourceAccess:AllowedFileRoots` and the origins in `AllowedHttpOrigins`.
- Every `at` location of an `import module` must exist and hold the module.
- `import schema` in a library module is `XQST0009`. Move the import to the query.
- A missing context item for `fn:load-xquery-module` is `XPDY0002`.
- A requested encoding that cannot decode a file is `FOUT1190`.
- An out-of-range date is `FODT0001`.
- `attribute#0` and similar named function references are `XPST0003`.
- The result of `validate` is typed: comparing it as untyped (`qty = '012'`) is `XPTY0004`.
  `validate strict` of an undeclared element is `XQDY0084`.
- A module graph that chains more than 64 modules is `XQST0059`.
- A query that inserts, deletes, replaces or renames a stored node is `XUST0002`. Use the write API,
  or copy-modify on a copy.
- A node bound as an external variable is `phx:XPDY9002`. Pass its serialized text.
- `PhoenixmlDb:Query:RegexMatchTimeoutMs` above 60000 stops startup.
- A query or transformation that imports a module over http(s) reads no files. Fetch the files over
  http(s) too, or keep the module as a file; see
  [Modules read over HTTP](phoenixmldb/resource-access.md#modules-read-over-http).

Stylesheets (REST server):

- A stylesheet that reads files or URLs needs them listed in `AllowedFileRoots` /
  `AllowedHttpOrigins`.
- A stylesheet that uses `fn:collection`, `fn:uri-collection`, `fn:load-xquery-module`,
  `fn:stream-available`, `fn:transform`, `fn:function-lookup`, `xsl:import-schema` with a location,
  `xsl:use-package`, `xsl:result-document href`, `parameter-document`, `xsl:merge-source streamable`,
  a computed shadow attribute, or the environment functions in a static expression is answered
  HTTP `400` before it runs.
- A relative `xsl:import` / `xsl:include` in a stylesheet with no `xml:base` is `XTSE0165`. Add
  `xml:base` or use an absolute href.
- Inside a file module, `static-base-uri()` and `base-uri()` are `phoenixmldb-file:///root-N/…`; see
  [How stylesheet modules read from files are named](phoenixmldb/resource-access.md#how-stylesheet-modules-read-from-files-are-named).
- An XPath syntax error in a stylesheet is HTTP `400` with `XPST0003` (`XTSE0340` for a pattern).
- A stylesheet that is not guaranteed streamable is `XTSE3430`.
- Transform error details begin with the error code.
- Requests past `PhoenixmlDb:Transform:MaxConcurrentTransforms` (default two per processor, 4 to
  16) are answered `503`.

Validation (REST server):

- A schema location (`Schemas[].Uri`, `xs:include`, `xs:import`, `xs:redefine`, `sch:include`) that
  is not registered, not in `PhoenixmlDb:Validation:BasePath` and not allowed by
  `PhoenixmlDb:ResourceAccess` is HTTP `400` `SCHEMA_LOCATION_NOT_AVAILABLE`.
- Schemas kept outside the schema directory and named by absolute path need that directory in
  `PhoenixmlDb:ResourceAccess:AllowedFileRoots`.
- `PhoenixmlDb:Validation:AllowHttpResolution: true` also needs the origin in
  `PhoenixmlDb:ResourceAccess:AllowedHttpOrigins`.
- An unknown schema type is HTTP `400`.
- A batch that names a schema that is not registered fails every document with `SCHEMA_NOT_FOUND`.
- `POST /api/v1/schemas` answers `201`.
- Updating, deleting or activating schemas on `/api/schemas` needs an admin key; a write key gets
  `403`.
- A document nested more than 1024 elements deep is a validation error; a schema nested more than
  512 deep is refused.

Documents:

- Document names with a leading `/`, a drive, a URI scheme followed by `/`, `file:`, `phoenixml:`,
  `phx-schema:`, a `.` or `..` segment, a control character, or more than 507 bytes are refused on
  write. One-letter prefixes such as `a:b` are the drive form and are refused.
- Documents already stored under such names stay readable and deletable; put them under an accepted
  name to update them.
- Tools that derive names from file paths must pass relative names without `.` or `..`.

gRPC clients:

- The `error` text of a failed query with an error code begins with the code.
- After "result not known" (`WRITE_OUTCOME_UNKNOWN:`), read first; send a write again only after "not applied".

Cluster:

- Migrate each node's database directory and Raft log directory. A node on the new build refuses a
  Raft snapshot sent by a node still on LMDB 0.9.
- A Raft-enabled server needs API keys and a Raft port different from both client ports.
- On a Raft node, `CreateContainer` with indexes or `preserve_whitespace = false`, and a read-write
  `BeginTransaction`, are refused. Create containers by name only and add indexes afterwards.
- Writes through the XRX web API on EPS Server need every member of the cluster on this version; until then they are
  answered `503` `cluster-upgrading`.
- gRPC `CreateContainer` with `validate_on_insert = true`, a `default_namespace` or a `compression` is
  refused. gRPC `DeleteContainer` without `force` refuses a container that holds documents.
- Deleting a container needs an `admin` key, on gRPC and on the XRX web API.
- A delete without force is a version-4 log command: upgrade every node before you use it.
- A node whose store records no applied position, with containers in it and entries in its Raft log,
  refuses to start. Rebuild it from its peers.

## Engines: PhoenixmlDb.Xslt and PhoenixmlDb.XQuery

Since 2.0.0 the two engines release together as one **train**: the Xslt and XQuery versions
match, and each release pins the other at the same version. The full per-version notes live in
each repo: [Xslt](https://github.com/phoenixmldb/phoenixmldb-xslt/blob/main/RELEASES.md) · [XQuery](https://github.com/phoenixmldb/phoenixmldb-xquery/blob/main/RELEASES.md). The summaries below lead with each release's
**measured** W3C figures, as recorded when it shipped.

> **On comparing figures across releases.** The test harness was corrected more than once. On
> 2026-09-04, expected-error tests had been scored as passes on *any* error, so earlier XSLT
> figures are overstated. Later corrections changed the case count (denominator). A figure is
> exact for its own release; subtracting across a harness change compares different
> measurements.

### 3.2.0 (2026-11-18): XQuery and Xslt 3.2.0, Core 2.6.1

**W3C QT3: 31 failing of 31,325** · **W3C XSLT 3.0: 57 failing of 11,518 applicable** (131 of
11,539 at 3.1.0; the applicable count leaves out the XSLT 1.0 and 2.0 cases and the cases ruled not
applicable) · **W3C Full Text (XQFTTS 1.0.4): 672 of the 672 applicable cases** (271 of 685 at
3.1.0).

XQuery 3.2.0 requires Core 2.6.1; Xslt 3.2.0 requires XQuery 3.2.0 and Core 2.6.1. The `xquery4`
and `xslt` tools, `phxspec` and the two MCP servers ship at 3.2.0.

**Security.** Hosts that use a `ResourcePolicy` whose allowed roots untrusted parties can write to,
and hosts that run queries on a thread with a large stack and no step or depth limit, must upgrade.
See the release notes of
[PhoenixmlDb.XQuery 3.2.0](https://github.com/phoenixmldb/phoenixmldb-xquery/releases/tag/v3.2.0)
and [PhoenixmlDb.Xslt 3.2.0](https://github.com/phoenixmldb/phoenixmldb-xslt/releases/tag/v3.2.0).

**Breaking changes** — read the release notes when you upgrade:

- `contains text` uses the defaults of Full Text 3.0: no stemming, no stop words, diacritics
  insensitive. `"running" contains text "run"` is false; write `using stemming`. The public
  full-text syntax tree types change shape.
- A stylesheet that is not guaranteed streamable gives `XTSE3430` by default. To run it on a buffer,
  set `StreamingFallback` (`xslt --streaming-fallback`). See [xslt CLI: Streaming](tools/xslt-cli.md#streaming).
- A component of a used package is visible only as `xsl:use-package` and `xsl:accept` give it
  (XSLT 3.0 §3.5.3.2), and `xsl:accept` names a function with its arity.
- An `as=` type name that no schema in scope defines gives `XPST0051`.
- A relative URI with no base URI gives an error and does not read from the working directory.
- `fn:serialize` with no method uses the xml method. Indented XML output has the layout of Saxon:
  an empty element is `<e/>`.
- The `xquery4` tool gives exit code 1 for a source that cannot be loaded; the `xslt` tool refuses
  an unknown option.
- `QueryEngine.Compile` has overloads that take a `CancellationToken` (analyzer warning CA2016 for
  a caller that does not pass one).

**New:**

- **All of XQuery and XPath Full Text 3.0**, with no Lucene dependency: match options on each
  primary, `weight`, `occurs … times`, every positional filter, `without content`, `score`
  variables, stop word lists and thesauri by URI from the host. See
  [Full-Text Search](language-reference/xquery/full-text.md).
- **Directory collections:** `collection("file:///data/?select=*.json;recurse=yes")`, with the
  parameters of Saxon.
- **JSON sources in the `xquery4` tool:** a `.json` file is its map or array.
- **Streaming holds memory flat in more stylesheets:** streamed `copy-of()` in a variable,
  `count(copy-of(…))` and nested `xsl:apply-templates` stay near 100 MiB over 1,000,000 items.

The complete lists are in the release notes of
[PhoenixmlDb.XQuery 3.2.0](https://github.com/phoenixmldb/phoenixmldb-xquery/releases/tag/v3.2.0)
and [PhoenixmlDb.Xslt 3.2.0](https://github.com/phoenixmldb/phoenixmldb-xslt/releases/tag/v3.2.0).

### 3.1.0 (2026-11-12): XQuery and Xslt 3.1.0, Core 2.6.0

**W3C QT3: 31 failing of 31,325** · **W3C XSLT 3.0: 131 failing of 11,539** (132 at 3.0.0,
measured on a host in UTC).

XQuery 3.1.0 requires Core 2.6.0; Xslt 3.1.0 requires XQuery 3.1.0 and Core 2.6.0. No breaking
changes.

**Security.** Hosts that compile or run untrusted queries or stylesheets must upgrade. See
[GHSA-52r3-6pq9-42m5](https://github.com/phoenixmldb/phoenixmldb-xquery/security/advisories/GHSA-52r3-6pq9-42m5)
(XQuery) and
[GHSA-55vh-9gg8-hqc4](https://github.com/phoenixmldb/phoenixmldb-xslt/security/advisories/GHSA-55vh-9gg8-hqc4)
(Xslt) for the details and workarounds.

- **A limit on the length of a built string:** `QueryExecutionLimits.MaxStringLength` (XQuery),
  `XsltTransformOptions.MaxStringLength` and `XsltTransformer.MaxStringLength` (Xslt). Over the
  limit is `FOER0000`. See [Resource Policy: String Length](phoenixmldb/api-reference/resource-policy.md#string-length).
- **`XsltTransformer.LastTransformStreamed`** tells whether the last transformation streamed. The
  `--timing` label of the CLI comes from it.
- **Streaming holds memory flat in more stylesheets:** the `TextReader` overloads and the CLI's
  standard output stream; `accumulator-after()` of the document node, an absolute path in a
  `match="/"` rule, and an aggregate over a value computed from each element stream. A streamed
  `xsl:source-document` with `use-accumulators="#all"` runs the accumulators.
- **A prefixed name parses in linear time:** 10,000 calls such as `fn:abs(1)` compile in 0.19 s.
- **`fn:function-lookup` inside `xsl:evaluate` raises XTDE3160** for the XSLT-defined functions,
  as a direct call does.

The complete lists are in the release notes of
[PhoenixmlDb.XQuery 3.1.0](https://github.com/phoenixmldb/phoenixmldb-xquery/releases/tag/v3.1.0)
and [PhoenixmlDb.Xslt 3.1.0](https://github.com/phoenixmldb/phoenixmldb-xslt/releases/tag/v3.1.0).

### 3.0.0 (2026-11-04): XQuery and Xslt 3.0.0, Core 2.6.0

**W3C QT3: 31 failing of 31,325** (207 at 2.9.0) · **W3C XSLT 3.0: 132 failing of 11,539** (216 at
2.9.0, measured on a host in UTC). Both figures include corrections to the test harness as well as
engine changes.

XQuery 3.0.0 requires Core 2.6.0; Xslt 3.0.0 requires XQuery 3.0.0 and Core 2.6.0. The packages
share one version: the release train moves to 3.0.0 because Xslt 3.0.0 has a breaking API change.

**Security.** Hosts that compile queries, stylesheets or `xsl:evaluate` expressions from untrusted
parties must upgrade. See
[GHSA-9qvr-vjmg-m3pf](https://github.com/phoenixmldb/phoenixmldb-xquery/security/advisories/GHSA-9qvr-vjmg-m3pf)
(XQuery) and
[GHSA-6342-6rv2-xj9j](https://github.com/phoenixmldb/phoenixmldb-xslt/security/advisories/GHSA-6342-6rv2-xj9j)
(Xslt) for the details and workarounds.

**Breaking changes, check them when you upgrade:**

- **Xslt: the namespace sets of three AST types are read-only.** `XsltElement.InScopeNamespaces`,
  `XsltAttribute.InScopeNamespaces` and `XsltLiteralResultElement.NamespaceDeclarations` are
  `IReadOnlyDictionary<string, string>`. Code that changes them, or takes them as a `Dictionary`,
  does not compile, and the change is binary-breaking.
- **XPDY0130 for an expression nested too deeply for the thread's stack.** A caller can catch it.
  A long chain of arithmetic, comparison, `and`, `or` or `||` operators evaluates on a new stack and
  does not raise it. In browser WebAssembly and WASI, which cannot start a thread, evaluation stays on
  the current stack.
- **`E => f(A)` parses to the function call `f(E, A)`.** Code that walks the AST and looks for
  `ArrowExpression` to find `=>` must look for the call; `ArrowExpression` is the thin arrow `->`.
- **FODC0005 for a colon in the first segment of a relative `fn:doc` reference**, for example
  `doc('2026-01-02T10:30.xml')`. Start the reference with `./` to read such a name:
  `doc('./2026-01-02T10:30.xml')`.
- **`as="element(N, T)"` checks the type annotation** in XSLT: a stylesheet that declares a wrong
  type in this form can fail.
- **A `document-node(element(N, T))` pattern tests the type of the document element**: a rule for a
  schema type does not match a source that is not validated. Validate the source
  (`XsltTransformer.SourceValidation`, or `--validation strict`) to get the typed match.
- **`CostModel.EstimateCardinality` keeps its results per `CostModel` instance**; do not share one
  instance between threads. `XQueryExpressionRewriter.Rewrite` and `XQueryExpressionWalker.Walk` can
  continue on another thread when the stack is low, which matters to a subclass with `[ThreadStatic]`
  state.

The complete lists are in the release notes of
[PhoenixmlDb.XQuery 3.0.0](https://github.com/phoenixmldb/phoenixmldb-xquery/releases/tag/v3.0.0)
and [PhoenixmlDb.Xslt 3.0.0](https://github.com/phoenixmldb/phoenixmldb-xslt/releases/tag/v3.0.0).
The `xquery4` tool 3.0.0 runs on Xslt 3.0.0, and the `xquery-mcp` and `xslt-mcp` servers follow the
3.0.0 engines.

### 2.9.0 (2026-10-15): XQuery and Xslt 2.9.0, Core 2.5.0

**W3C QT3: 207 failing of 31,331** (251 at 2.8.0) · **W3C XSLT 3.0: 216 failing of 11,539**.

> **The XSLT figure is not comparable with 2.8.0's.** From this release the conformance runner
> measures a schema-aware processor, so the suite includes about 700 schema-aware cases that the run
> for 2.8.0 (131 failing of 10,839, as a basic processor) skipped. When the runner first measured the
> schema-aware suite it was 437 failing; the schema work in this release brought it to 216.

XQuery 2.9.0 requires Core 2.5.0; Xslt 2.9.0 requires XQuery 2.9.0 and Core 2.5.0.

**Behaviour changes, check before upgrading:**

- **The XSLT processor is schema-aware by default.** A `type` attribute and `validation="strict"`
  are accepted in a stylesheet with no `xsl:import-schema`, and `system-property('xsl:is-schema-aware')`
  is `yes`. A stylesheet that relied on `XTSE1660` now compiles. `XsltTransformer.SchemaAware = false`
  gives the basic processor again.
- **`xsl:value-of` of a validated node gives its typed value**: an element of type `xs:decimal`
  with the text `  1.10  ` gives `1.1`.
- **`order by` compares dates, times and durations by value.** They were ordered as text: `P10D`
  before `P9D`. `eq` on `xs:gYear`, `xs:gYearMonth`, `xs:gMonth`, `xs:gMonthDay` and `xs:gDay` uses
  the implicit timezone for a value with none (it took UTC), and XSLT `key()` finds dates and times
  as `eq` compares them.
- **XSLT validates where the node is built, with XSLT error codes** (#353, #354). An element with
  `[xsl:]validation` in a variable, a parameter or a function is validated there and keeps its type
  annotations. A failure is `XTTE1510`, `XTTE1512` or `XTTE1515`, not `XQDY0027`: **a stylesheet or
  host that tests for `XQDY0027` must test for the new codes.** `default-validation="strict"` is
  `XTSE0020` (was `XTSE1660`), a malformed `type` is `XTSE1520` (was `XTSE0280`), and an invalid
  `xsi:type` under lax validation is `XTTE1510` (was `XTTE1515`). See
  [Validation error codes in XSLT](phoenixmldb/api-reference/schemas.md#validation-error-codes-in-xslt).
- **`validate type T { … }` and the XSLT `type` attribute validate against the type**, whatever is
  declared for the element's name. The type was not used, and an element with no declaration passed
  with any content. In XSLT a node that is not valid is `XTTE1540`, and a type no imported schema
  declares is `XTSE1520`.
- **A match pattern that names a type matches by the type** (`element(*, T)`, `schema-element(N)`
  and the like). The rule matched every node of the name.
- **A validated element is not held to the ID constraints of a document** (XQuery `validate`,
  XSLT `[xsl:]validation`), and a validated element of a type with element-only content has no
  whitespace text children.
- **`attribute(name)` with an unprefixed name matches only an attribute in no namespace.**
- **`StrictStreamability` / `--strict-streaming` is now the complete analysis of XSLT 3.0 §19.8.** A
  stylesheet that passed the 2.8.0 check can fail it. Off by default as before. See
  [XSLT API](phoenixmldb/api-reference/xslt-api.md#new-in-2-9-0) for what it accepts beyond the
  specification and what it does not check.
- **Streamed bodies of a shape not known to stream correctly are buffered.** Of about 600 distinct
  streamed bodies in the W3C streaming sets, 28 now buffer the whole input. A source validated with
  `SourceValidation` or by `xsl:source-document validation=` is not streamed.
- **The timezone settings default to the machine.** `QueryEngine.ImplicitTimezone` and the XSLT
  settings are `null` unless a host sets them, which is the machine's timezone as before.
- **Imports and module base URIs.** `xsl:import` and `xsl:include` are resolved against the base URI
  in effect at the element (`xml:base`), and the resolver is asked once (2.8.0 asked twice, the first
  time for a location the stylesheet does not name). A module that `use-when` excludes is not read. A
  relative schema location in a stylesheet with no base URI is an error. An XQuery library module has
  its own static base URI (#223); it used the main module's.
- **Error codes where a .NET exception came out** (#241): a function of the wrong arity given to
  `for-each`, `filter`, `array:for-each`, `array:filter`, `fold-left` or `fold-right` is `XPTY0004`;
  `array:head` or `array:tail` of an empty array, and an array index too large for an integer, are
  `FOAY0001`; too large an arity in a named function reference is `FOAR0002`; a function item given
  to `concat` is `FOTY0013`.
- **Core 2.5.0: pattern and length facets count characters by code point**, so a validation result
  can change for a value with a character outside the Basic Multilingual Plane.

**Changes to serialized output:**

- `xsl:value-of` of a validated node writes its typed value (`  1.10  ` as `xs:decimal` writes `1.1`).
- `order by` on dates, times and durations can put results in a different order.
- A validated element whose type has element-only content has no whitespace text children, so the
  whitespace between its children is not in the output.
- XSLT streamed output that was wrong with no error is right: template rules of a streamable mode
  that lost end tags or values (#340), and three more shapes (#343), among them a streamed
  `xsl:for-each select="foo"` that ran for every child element.
- `TransformAsync(Stream, TextWriter)` holds the output of the rule for the document node until the
  rule ends: `<out>1;2;</out>` came out as `1;2;<out/>`.
- What a failing global variable that nothing used wrote is no longer ahead of the result.
- Core 2.5.0 does not change serialized output.

**Fixed** (selected; the [Xslt](https://github.com/phoenixmldb/phoenixmldb-xslt/blob/main/RELEASES.md)
and [XQuery](https://github.com/phoenixmldb/phoenixmldb-xquery/blob/main/RELEASES.md) notes list all):

- **XSLT schema-aware processing.** `as=` checks derived built-in types (`xs:int`) and schema-defined
  atomic types; `fn:copy-of`, `fn:snapshot` and `xsl:copy-of validation="preserve"` keep annotations;
  `xsl:source-document validation=`, `input-type-annotations="strip"`, typed modes and `type` on
  `xsl:attribute`, `xsl:copy` and `xsl:copy-of` (#364) are applied; `json-to-xml` with
  `validate: true()` gives a typed tree; an inline schema with no target namespace is loaded; a type
  of a schema with no target namespace can be named (#359).
- **An imported schema is compiled once for all transformers** (#355); each `XsltTransformer`
  compiled every `xsl:import-schema` again.
- **XQuery schema-aware typing:** `fn:distinct-values`, `fn:data`, `sum`, `avg`, `min` and `max` of
  validated and list-typed nodes; `xs:unsignedLong` above `long`; `xs:NOTATION` typed values; union
  types in `element(*, U)`; negative and five-digit years in dates; a nilled element atomizes to the
  empty sequence (#236); kind tests in host-language expressions take the host's prefixes and default
  namespace.
- **XSLT streaming:** `xsl:iterate` and `xsl:for-each-group` under the document node read the input
  record by record, and `xsl:break` stops the reading; `xsl:on-completion` is not run after
  `xsl:break`; `count(//item)` in a variable is no longer `XTSE3430`; `lang()` and
  `xsl:for-each select="head(//x)"` are streamable.
- `xsl:with-param` with a body and a one-node `as` type passes that node (#358).
- `file:/abs/path` works in `doc`, `doc-available` and `json-doc` (#229).
- `group by` finds a tuple's group by hash, not by comparing with every group (#232).

**New API** (see [Schemas and Validation](phoenixmldb/api-reference/schemas.md),
[XSLT API](phoenixmldb/api-reference/xslt-api.md#new-in-2-9-0),
[Hosting the Engines](phoenixmldb/api-reference/hosting.md#the-implicit-timezone-2-9-0) and
[Resource Policy](phoenixmldb/api-reference/resource-policy.md#builder-api)):

- Implicit timezone: `QueryEngine.ImplicitTimezone`, `QueryExecutionContext.ImplicitTimezone`,
  `XsltTransformer.ImplicitTimezone`, `XsltTransformOptions.ImplicitTimezone`.
- XSLT: `XsltTransformer.SchemaAware`, `SourceValidation` (also on `XsltTransformOptions`),
  `PrincipalResultTree` (`XsltResultTree`), and `XsltStylesheetSchema`, an XSD 1.0 schema for XSLT
  3.0 stylesheets.
- `ResourcePolicyBuilder.AllowTransformFunction(false)` / `ResourcePolicy.AllowTransformFunction`
  turn `fn:transform` off (`FOXT0001`); on by default. `IHostGatedFunction`.
- Schemas: `XsdSchemaProvider.KnowsXmlNamespace`, `XsdSchemaProvider.DeclaringEntities`,
  `ISchemaProvider.ValidateElementAndAnnotate`, and `ImportSchema` / `AddSchemaText` overloads that
  take the importing module's URI.
- `ResourceRequest.ModuleUri` is set for the requests a query or the XSLT compiler makes (#227,
  #335), and `XQueryExpression.EmbeddedInModule` (#230).

**Core 2.5.0** adds `PhoenixmlDb.Xdm.ImplicitTimezone` (`Current`, `Use(offset)`), which the date
and time types read where they read the machine's offset; nothing changes for a host that does not
set it. Pattern facets and the `length`, `minLength` and `maxLength` facets of string types count
characters by code point (see
[Schemas and Validation](phoenixmldb/api-reference/schemas.md#characters-outside-the-basic-multilingual-plane)).

### 2.8.0 (2026-10-09): XQuery and Xslt 2.8.0, Core 2.4.0

**W3C QT3: 251 failing of 31,331** (257 at 2.7.0) · **W3C XSLT 3.0: 131 failing**.

> **Security fixes in 2.8.0.** Only hosts that run queries or stylesheets from untrusted parties
> are affected. XQuery: [GHSA-g2xr-r7jg-2v33](https://github.com/phoenixmldb/phoenixmldb-xquery/security/advisories/GHSA-g2xr-r7jg-2v33):
> every HTTP redirect is authorized against the resource policy, XInclude reads under the policy,
> and refusals no longer disclose host paths. The XSLT advisory will be linked here when it is
> published. Upgrade to 2.8.0.

**Core 2.4.0 is a breaking release** for code that builds `NodeReader` or reads stored nodes
directly: `new NodeReader(buffer)` is removed, and reading the string value of a node with
children but no resolver now throws instead of returning `""` (switch
`PhoenixmlDb.Xdm.StrictStringValue` to `false` for the old behaviour). The XQuery and XSLT engines
are unaffected.

**The shared schema layer.** Core 2.3.0 added `PhoenixmlDb.Core.Schema` (sources, an access gate,
a compiler, a cache, a validator, XML Catalogs), and in 2.8.0 the engines read every schema
through it (see [Schemas and Validation](phoenixmldb/api-reference/schemas.md)):

- Schemas imported with `import schema` are **compiled once and shared** across queries; a changed
  schema file or included file is picked up on the next use. Importing a 705 KB schema: 39.7 ms per
  query before, 1.6 ms now. In 2.8.0 `xsl:import-schema` with `XsltTransformer`'s default schema
  provider compiles its schemas per transformer; to share one compiled schema, give the transformer
  an `XsdSchemaProvider` made from a `CompiledSchema` (see [Schemas and Validation](phoenixmldb/api-reference/schemas.md)).
- **Stricter loading, check on upgrade:** a schema include or import that cannot be read fails the
  load (`XQST0059`) instead of being skipped; a schema document with a DOCTYPE is refused; schema
  text without a base URI no longer resolves relative locations against the current directory.
- A schema that requires XSD 1.1 now says so, naming the document and the constructs. The
  processor implements XSD 1.0.
- An atomic value keeps its schema type (`t:size('8') instance of t:size` is true), and in XSLT
  the constructor functions of imported schema types can be called.

Other changes:

- XSLT: an inline `xs:schema` in `xsl:import-schema` and `xsl:validation` on literal result
  elements are applied; `StrictStreamability` (opt-in, `--strict-streaming`) reports `XTSE3430`, and
  two wrong results in streamed rules are fixed.
- A cancelled query no longer starts a regex or pattern match.
- The `xquery4` CLI writes `xmlns=""` correctly (#105).
- New API: `JsonXmlConverter`, `XsdSchemaProvider(CompiledSchema)`, `XsdSchemaProvider.Catalog`,
  `ISchemaProvider.AddSchemaText`.

### 2.7.0 (2026-10-07): XQuery and Xslt 2.7.0, Core 2.2.0

**W3C QT3: 257 failing of 31,331** (427 at 2.6.0) · **W3C XSLT 3.0: 131 failing** (unchanged).

> **Security fixes in 2.7.0**
> ([GHSA-6whf-hvfp-757r](https://github.com/phoenixmldb/phoenixmldb-xquery/security/advisories/GHSA-6whf-hvfp-757r),
> [GHSA-xxjq-rwpx-m5ww](https://github.com/phoenixmldb/phoenixmldb-xslt/security/advisories/GHSA-xxjq-rwpx-m5ww)).
> Only hosts that run queries or stylesheets from untrusted parties are affected.
>
> - A module loaded with `fn:load-xquery-module` now runs inside the caller's limits,
>   cancellation token and host function replacements. Module import chains and nested
>   `load-xquery-module` calls are capped at 64 (`XQST0059`, `FOQM0003`); schema nesting at 512.
> - `RegexMatchTimeout` and cancellation now reach XSLT static expressions, nested `fn:transform`
>   and `fn:transform` from a query, and bound XSD `pattern` facets in casts, validation and schema
>   loading. New `CompilationOptions.RegexMatchTimeout` and `XsdSchemaProvider.PatternMatchTimeout`
>   for schemas imported at compile time.
> - `fn:parse-xml` is linear in nesting depth, can be cancelled, and no longer overflows the stack
>   on deeply nested input, including on Windows.
> - A schema's own includes and imports can be checked against a resource policy
>   (`XsdSchemaProvider.Add` / `AddFromString` overloads), and a text load the policy refuses ends
>   with `FOUT1170` instead of being read anyway.
> - New `IResourceResolver.ResolveContent` and `SuppliesAllContent`: a host can supply the content
>   of everything the engines load, which removes the gap between checking a location and opening
>   it. See [Resource Policy](phoenixmldb/api-reference/resource-policy.md).
>
> Not fixed: when the host neither refuses a location nor supplies its content, a file can still be
> replaced between the check and the open.

**Schema-aware typing.** A validated node now carries its schema type through atomization, type
tests, casts and `fn:idref`:

- `data()` of a validated node gives values of its schema type (including restrictions, lists and
  unions); a node with element-only content has no typed value (`FOTY0012`).
- Validated nodes match `element(*, p:T)`, `schema-element(p:e)` and `schema-attribute(p:a)`,
  substitution groups included.
- Casts to schema-defined list and union types work; `fn:idref` finds schema-typed `IDREF` nodes.
- Nodes that were not validated are unaffected.

Behaviour changes, read before upgrading:

- `validate strict` of an element with no declaration is `XQDY0084`.
- A date or dateTime out of range is `FODT0001` (was `FORG0001`); a reserved name in a named
  function reference such as `attribute#0` is `XPST0003` (was `XPST0017`).
- `fn:unparsed-text` with a named encoding reports `FOUT1190` for content that is not valid in it,
  and `fn:unparsed-text-available` answers false for an encoding the runtime refuses.
- A schema import's static rules are checked first: `XQST0070`, `XQST0057` and `XQST0058` where
  each used to be `XQST0059`.
- An imported module file must declare the namespace it was imported for (`XQST0059`), and an
  external variable with no value is `XPDY0002`.

Fixed:

- **An element parsed with `xmlns=""` keeps its undeclared default namespace** in `fn:serialize`
  output and in `in-scope-prefixes()` (#105). Known issue: the `xquery4` CLI's own output still
  drops `xmlns=""` in that case; use `fn:serialize` until it is fixed.
- **A string returned through `fn:transform` is no longer parsed as XML** with raw delivery, a
  regression since 2.4.0 that XSpec suites run with `run-as="external"` hit (#314).
- `$err:code` and other qualified local variables work in library modules; a map constructor entry
  whose key begins with a prefixed name keeps its whole value.

New API: synchronous `XsltTransformer.LoadStylesheet` / `Transform` for desktop and plugin hosts
(see [Hosting the Engines](phoenixmldb/api-reference/hosting.md)), `IResourceResolver.ResolveContent`
/ `SuppliesAllContent`, and `ISchemaProvider.HasIdrefTypedValue` (default `false`; custom providers
compile unchanged).

### 2.6.0 (2026-10-05): XQuery and Xslt 2.6.0, Core 2.1.0

**W3C XSLT 3.0: 131 failing** (216 at 2.5.1) · **W3C QT3: 427 failing** (708 at 2.5.1).

> **Security fixes in 2.6.0.** A cancelled query or transformation now stops inside regex matching,
> sorting and XPath evaluation
> ([GHSA-2wrh-863w-x2m9](https://github.com/phoenixmldb/phoenixmldb-xquery/security/advisories/GHSA-2wrh-863w-x2m9),
> [GHSA-h2xc-4m53-6j8r](https://github.com/phoenixmldb/phoenixmldb-xslt/security/advisories/GHSA-h2xc-4m53-6j8r)).
> A .NET regex match can't observe a `CancellationToken`, and the engines built every regex with no
> match timeout, so a pattern with catastrophic backtracking kept running after cancellation, for a
> time exponential in the input; sorts ran to completion first; and `XsltTransformer` didn't pass
> its token into XPath evaluation at all. A host enforcing a time limit by cancelling was not
> protected.
>
> - New: `QueryExecutionLimits.RegexMatchTimeout` (XQuery), and `XsltTransformer.RegexMatchTimeout`
>   / `XsltTransformOptions.RegexMatchTimeout` (XSLT). **They are opt-in**: the default is `null`, so
>   behaviour is unchanged until a host sets one. A match that runs past the timeout fails with
>   `FOER0000`, or with `OperationCanceledException` when the query was cancelled meanwhile.
> - Sorts (`fn:sort`, `order by`, `array:sort`, `xsl:sort`) check the token as they run, and the
>   token and query limits reach every XPath evaluation in a transformation.
> - A match already running still can't be interrupted before its timeout; choose a timeout no
>   longer than the latency you can accept after a cancel.
>
> **Hosts that run untrusted queries or stylesheets under a time limit should set
> `RegexMatchTimeout`.**

Behaviour changes, read before upgrading:

- **`fn:format-number` rounds half to even**, as the specification requires: `format-number(2.5, '0')`
  is now `2`.
- Errors that previously surfaced with the wrong code now use the specified ones, for example
  `XPTY0019` for a path step whose left operand isn't a node, and the specified cast error codes.
- **Indented output is LF on every OS** (engines and Core); it was CRLF on Windows.
- Opt-in **static typing** (`StrictTypeChecking`) is now implemented.

Fixed:

- **Streaming:** a streamed template that read its children as a value (`{foo}`) lost them, and
  `xsl:copy` with such content produced malformed output; a buffered streamed subtree dropped
  whitespace-only text; a template that reads outside the matched element was streamed with wrong
  results instead of being evaluated on a tree (Martin Honnen's #295 and #301; #298).
- **`--no-stream`** really evaluates against a tree, via the new `XsltTransformer.DisableStreaming`.

Also changed: **`LoadStylesheetAsync` now completes on a thread-pool thread**, as `TransformAsync`
already did, because compilation moved onto the engine's large-stack thread. Hosts with a UI
context are unaffected. A host with no `SynchronizationContext`, such as an editor plugin, now
continues off its UI thread after that `await`. See
[Hosting the Engines](phoenixmldb/api-reference/hosting.md).
- **Browser WebAssembly:** XSLT runs again in Blazor WebAssembly (#237, a 2.5.1 regression), and deep
  recursion there no longer exhausts the stack.
- **Schematron performance:** applying compiled ISO Schematron validators allocates about 8× less
  and runs 2–3× faster than 2.5.1, measured on the published 2.6.0 packages against real EMS
  validators and payloads, with output identical to Saxon's.
- DocBook xslTNG: cross-references, annotations and tables of contents that 2.5.1 rendered
  incompletely.

New API: `XsltTransformer.DisableStreaming`, `AllowedOutputMethods`, `OutputDeclarations` and
`XQueryModules`; Core `XdmValue.From(DateTime)`. See the
[XSLT API](phoenixmldb/api-reference/xslt-api.md#new-in-2-6-0).

### 2.5.1 (2026-10-01): XQuery 2.5.0 and 2.5.1, Xslt 2.5.1

**W3C XSLT 3.0: 216 failing** (442 at 2.4.0) · **W3C QT3: 708 failing** (1484 at 2.4.0). Much of
the QT3 drop comes from correcting the test harness, which had scored some correct results as
failures, so the 2.4.0 figures were measured before those corrections (see the note on comparing
figures above).

> **Security fixes in 2.5.** PhoenixmlDb.XQuery 2.5.0 and PhoenixmlDb.Xslt 2.5.1 fix advisories
> [GHSA-wjxc-7p24-xf7w](https://github.com/phoenixmldb/phoenixmldb-xquery/security/advisories/GHSA-wjxc-7p24-xf7w)
> (XQuery) and [GHSA-86rg-wxgp-9p5j](https://github.com/phoenixmldb/phoenixmldb-xslt/security/advisories/GHSA-86rg-wxgp-9p5j)
> (XSLT). In earlier versions, a configured `ResourcePolicy`, `ServerDefault` included, was
> enforced only when loading documents, so queries and stylesheets could read files or fetch URLs
> the policy forbade, through functions like `unparsed-text`, `json-doc`, module and schema
> imports, `xsl:source-document`, `fn:transform` and HTTP redirects. In 2.5.x every read, fetch
> and dynamic evaluation is checked against the policy, at load time as well as at run time. With
> no policy configured, nothing changes. Hosts that run untrusted queries or stylesheets should
> upgrade XQuery and Xslt together to 2.5.1.

There is no Xslt 2.5.0. Xslt's version follows the XQuery it's built on, and XQuery needed a 2.5.1
patch, found by this release's own testing, before Xslt could ship. The `xquery` CLI ships as
`cli-v2.5.1`.

Behaviour changes, read before upgrading:

- **Resource policy rules are stricter** when a policy is set: read access no longer implies
  import access, an empty rule list denies, a host rule admits only the default port unless one
  is given, and path prefixes match whole segments. See
  [Resource Policy](phoenixmldb/api-reference/resource-policy.md).
- An accumulator that isn't applicable to the principal source document raises `XTDE3362`, as in
  Saxon (#213). Add it to the initial mode's `use-accumulators`.
- The `unparsed-text` family resolves relative URIs against the calling module and raises
  `FOUT1170` (#195).

Fixed and added:

- **Streaming:** grouping over attributes and text, streamable functions, attribute-only
  `current-group()`, and accumulator rules.
- **Grouping focus** inside `apply-templates` follows XSLT 3.0 §14.2: kept, except within a
  declared-streamable construct.
- **`system-property()` and `element-available()`** resolve prefixes where the function item was
  created (+22 W3C cases).
- **Schemas:** schema-defined simple types as item types and constructors, `json-to-xml`
  validation, XSD 1.1 conditional inclusion, and reliable `xml:id` on every runtime.
- **Deep documents** no longer crash the process.
- Many errors that surfaced as raw .NET exceptions now raise the codes the specifications assign.

### 2.4.1 (2026-09-28): patch

- **Fixed a 2.4.0 regression that broke XSpec compilation.** A string subtype such as `xs:NCName`
  had no effective boolean value, and 2.4.0 had made `prefix-from-QName` return one. Fixed in
  both engines, along with string-subtype map keys, `fn:translate` and `fn:collation-key`.
- **New release gate:** every release is now checked against real-world stylesheets (the XSpec
  compiler, DocBook xslTNG, reported repros) on the previous version and the candidate before it
  ships.

### 2.4.0 (2026-09-28)

**W3C XSLT 3.0: 10,397 / 10,839 (95.92%)** · **W3C QT3: 29,895 / 31,379 (95.27%)**

Behaviour changes, read before upgrading:

- `fn:namespace-uri` returns `xs:anyURI`, `fn:prefix-from-QName` returns `xs:NCName`, and
  `fn:default-language` returns `xs:language`, as the spec requires. They previously returned
  plain strings.
- `fn:distinct-values` treats an `xs:anyURI` and an equal `xs:string` as one value.
- The `xquery` CLI rejects an unknown output method (exit code 1, or `SEPM0016` in the prolog)
  instead of silently producing adaptive output. It gains `html` and `xhtml`.

Fixed:

- **Streaming**: `xsl:message` content, templates below unmatched elements, subtree ancestors,
  `has-children()`, `xsl:strip-space` / `xml:space`, early-closing parent tags, and unrequested
  child processing. Closes the three streaming sets that had fallen below their 1.6.10 scores.
- **`fn:transform`** honours `source-location`, and raw delivery from XQuery returns the nodes a
  template constructs instead of nothing.
- **CLI output is UTF-8 on every platform.** On Windows it followed the console code page, which
  corrupted non-ASCII characters in redirected output.

There is no Xslt 2.3.0. XQuery 2.3.0 (below) was published and then superseded, and both
engines moved to 2.4.0 together.

### 2.3.0 (2026-09-28): XQuery only, superseded

A lockstep version bump; the library is byte-identical to 2.2.0. Moving from 2.2.0 straight to
2.4.0 is the intended upgrade path.

### 2.2.0 (2026-09-24/25)

**W3C XSLT 3.0: 10,384 / 10,839 (95.80%)** · **W3C QT3: 29,803 / 31,379 (94.98%)**

- **`xs:IDREFS`, `xs:NMTOKENS` and `xs:ENTITIES`** are valid cast and castable targets (+63 QT3).
- **`xsl:expose`** selects components correctly.
- **A match pattern with any predicate was O(n²)** in sibling count: 12.6× faster at 4,000
  siblings.
- Streamed `group-adjacent` key checks, `xsl:sort`/`xsl:key` temporary output state,
  `regex-group()` in patterns, text nodes returned by `xsl:function`, and static declarations
  coming into scope in declaration order.

### 2.1.0 (2026-09-17)

**W3C XSLT 3.0: 10,347 / 10,839 (95.46%)** · **W3C QT3: 29,822 / 31,379 (95.0%)**, as recorded in
the XQuery 2.1.0 notes.

Breaking: a typed variable whose body produces the wrong number of items raises `XTTE0570`.
`xsl:strip-space` / `xsl:preserve-space` in imported modules are applied, with conflicts resolved
by import precedence. `xsl:map-entry` keys are atomized.

### 2.0.0 (2026-09-15)

**W3C QT3: 29,813**

Major because the train is: `PhoenixmlDb.Core`, `PhoenixmlDb.XQuery` and `PhoenixmlDb.Xslt`
moved to 2.0.0 together.

- **Breaking:** built-in functions apply argument cardinality, and their signatures match F&O 3.1,
  so some existing queries stop compiling. The extension functions moved.
- In-scope namespaces survive copies and serialization. Serialization parameters are read
  properly. The XSLT-side `fn:serialize` override is retired.

### 1.8.0 (2026-09-13)

**W3C XSLT 3.0: 10,292 / 10,630 (96.82%)** · **W3C QT3: 29,534 / 31,414 (94.02%)**. This is a
different denominator from 2.x.

Silent wrong answers fixed: `xsl:function cache="yes"` returning other calls' results;
accumulators reading a later-declared accumulator one node late; `as="item()*"` functions losing
element nodes; `xsl:merge` merging only one of two sources; and `xsl:try` running its body in the
caller's scope.

### 1.7.0 (2026-09-10)

**W3C XSLT 3.0: 10,082 / 10,630 (94.8%)**

- `fn:sum` returned 0 for `xs:integer` values cast from text.
- Aggregates over storage-backed elements atomized to `""`.
- `map:put` / `map:remove` / `map:replace` copied the whole map on every update (O(n²)).
- A caller's timeout could not stop recursion, callbacks or a slow `every`.
- Several `contains text` defects.

### 1.2 – 1.6 (April – September 2026)

A long run of frequent, often daily, releases: over a hundred versions across both engines. That
cadence has since been replaced by releases that each carry a complete batch. Highlights:
serialization conformance (character maps, HTML/XHTML output methods), streaming, QT3 production
sweeps, and input hardening (parser recursion bounds, `XQST0090` on invalid character references,
concurrent namespace interning).
Figures in this period predate the 2026-09-04 harness correction. Each version's notes are in
the [Xslt](https://github.com/phoenixmldb/phoenixmldb-xslt/blob/main/RELEASES.md) and [XQuery](https://github.com/phoenixmldb/phoenixmldb-xquery/blob/main/RELEASES.md) repos.

## Contributing

Contributions to the open-source XQuery and XSLT engines are welcome. See the
[contributing guide](https://github.com/phoenixmldb/.github/blob/main/CONTRIBUTING.md).

## License

PhoenixmlDb.Core, PhoenixmlDb.XQuery and PhoenixmlDb.Xslt, with their command-line tools and MCP
servers, are licensed under the Apache License 2.0. The PhoenixmlDb database engine is licensed under
the PhoenixmlDb Developer License Agreement from Endpoint Systems.

## Acknowledgments

PhoenixmlDb builds on these excellent projects:
- [LMDB](http://www.lmdb.tech/doc/) - Lightning Memory-Mapped Database
- [LightningDB](https://github.com/CoreyKaylor/Lightning.NET) - .NET bindings for LMDB
- [ANTLR4](https://www.antlr.org/) - Parser generator

Special thanks to the W3C for the XQuery, XPath, XSLT, and XDM specifications.
