---
title: Server Mode
description: The gRPC and REST servers — starting them, connecting, authentication, TLS and health
sort: 2
---

# Server Mode

PhoenixmlDb has two servers built on ASP.NET Core:

- **EPS Server**, the gRPC server (`PhoenixmlDb.Server`), with Raft replication and a .NET client
  library (`PhoenixmlDb.Client`). It also serves the XRX web API
  ([below](#the-xrx-web-api-on-eps-server));
- **XRX Server**, the standalone REST server (`EPS.Phoenixml.Server.*`).

The **XRX web API** is the set of REST routes (`/api/...`). Both servers host it, and a rule stated
for it holds on both. On this site "the REST server" means XRX Server, and "the gRPC server" means
EPS Server's gRPC services.

Both store data with the same engine, read the same `PhoenixmlDb:*` settings, and are configured
through standard ASP.NET Core configuration.

> **Availability.** The servers and the client library are not yet published as NuGet packages,
> .NET tools or container images.

## Starting the server

Each server is an ASP.NET Core application. Settings come from `appsettings.json`, environment
variables (`__` between levels) and the command line, for example:

```bash
dotnet PhoenixmlDb.Server.dll --PhoenixmlDb:Storage:DataPath=/var/lib/phoenixml
```

The gRPC server listens on `127.0.0.1` by default: a plaintext HTTP/2 port (`5000`) on loopback
only, and a TLS port (`5001`). See [gRPC server](#grpc-server) for the endpoint settings and the
rules for listening on a network address.

## Server Configuration

Settings come from `appsettings.json`, environment variables (`__` between levels) and the command
line, and are validated at startup. For example:

```json
{
  "PhoenixmlDb": {
    "Storage": { "DataPath": "/var/lib/phoenixml", "MapSizeMb": 102400 }
  }
}
```

```bash
export PhoenixmlDb__Storage__DataPath=/var/lib/phoenixml
```

Every setting, its default and its startup check is in the
[Server Configuration reference](server-configuration.md).

## Client connection

The .NET client connects to the gRPC server by address, including the scheme:

```csharp
using PhoenixmlDb.Client;

await using var client = new PhoenixmlClient("http://localhost:5000");

var products = await client.CreateContainerAsync("products");
await products.PutDocumentAsync("p1.xml", "<product/>");

var result = await products.QueryAsync("collection()//product");
```

`PhoenixmlClientOptions` sets `MaxMessageSize`, `TimeoutMs`, retries (`EnableRetry`,
`MaxRetries`) and the gRPC `Credentials`.

### With an API key

The gRPC server expects `authorization: Bearer <key>` metadata (see [gRPC server](#grpc-server)).
Supply it as call credentials over TLS:

```csharp
using Grpc.Core;
using PhoenixmlDb.Client;

var apiKey = Environment.GetEnvironmentVariable("PHOENIXML_API_KEY");
var callCredentials = CallCredentials.FromInterceptor((context, metadata) =>
{
    metadata.Add("authorization", $"Bearer {apiKey}");
    return Task.CompletedTask;
});

await using var client = new PhoenixmlClient("https://db.example.com:5001", new PhoenixmlClientOptions
{
    Credentials = ChannelCredentials.Create(new SslCredentials(), callCredentials),
});
```

The REST server takes the key in the `X-Api-Key` header (see [Authentication](#authentication)):

```csharp
using var http = new HttpClient { BaseAddress = new Uri("https://localhost:5001") };
http.DefaultRequestHeaders.Add("X-Api-Key", Environment.GetEnvironmentVariable("PHOENIXML_API_KEY"));
```

## Authentication

The REST server is **secure by default**: every endpoint requires credentials, and a production
host refuses to start until an operator configures a key. The settings section is **`Auth`**; a
section named `Authentication` makes the server refuse to start.

Both servers authenticate with **API keys that you issue and store as hashes** (issue #50). The
REST server also accepts JWTs. The gRPC server is covered in [gRPC server](#grpc-server) below.

Every REST endpoint requires either an **API key** in the `X-Api-Key` header or a **JWT** in
`Authorization: Bearer <token>`. Anonymous requests get `401`. Only these are open:

- `/health`, `/health/live`, `/health/ready`: status only; the detailed `/health/details` needs an admin credential (see [Health Endpoints](#health-endpoints))
- the Swagger UI, and only in the Development environment

```bash
curl -H "X-Api-Key: $PHOENIXML_API_KEY" https://localhost:5001/api/containers
curl -H "Authorization: Bearer $TOKEN"  https://localhost:5001/api/containers
```

### Settings

Settings live in the `Auth` section. As environment variables, use `__` between levels, for
example `Auth__Jwt__SecretKey`. Supply secrets through `dotnet user-secrets` or the environment,
never in a committed `appsettings.json`.

| Setting | Default | Notes |
|---|---|---|
| `Auth:RequireAuthentication` | `true` | Set `false` only to run an open server on purpose, and leave `Auth:ApiKey:Enabled` true. Startup logs a warning. Anonymous callers then get **read** routes only; write and admin routes still need a credential. |
| `Auth:ApiKey:Enabled` | `true` | |
| `Auth:ApiKey:HeaderName` | `X-Api-Key` | Case-insensitive. Must not be `Authorization`. |
| `Auth:ApiKey:QueryParameterName` | *(empty)* | Empty disables query-string keys, which leak into request logs. |
| `Auth:ApiKey:Clients` | *(empty)* | The accepted keys, one list entry per key. See [API keys](#api-keys). |
| `Auth:Jwt:Enabled` | `false` | |
| `Auth:Jwt:SecretKey` | | Secret. At least 32 bytes UTF-8, and not a placeholder value. |
| `Auth:Jwt:Issuer` | | Required when JWT is enabled. |
| `Auth:Jwt:Audience` | | Required when JWT is enabled. |
| `Auth:Jwt:Authority` | | Not supported yet (no OpenID Connect): setting it fails startup. |

### API keys

Each entry in `Auth:ApiKey:Clients` describes one key:

| Field | Notes |
|---|---|
| `Id` | Required and unique. Logs and revocation refer to the entry by its `Id`, never by the key. |
| `Name` | Who holds the key. Several entries may share a `Name`; that is how you rotate. |
| `Sha256` | The hex SHA-256 of the key, in either letter case. Set exactly one of `Sha256` and `Key`. |
| `Key` | The key itself, supplied as a configuration **value** (a Kubernetes `secretKeyRef`, a Docker secret). Hashed once at startup. |
| `Permission` | `read`, `write`, `admin` or `full` |
| `Enabled` | Default `true`. |
| `Expires` | Optional. A date-time in one of the [accepted forms](../dates-and-times.md#api-key-expiry); without a timezone it is UTC. Absent: never expires. Empty or not in an accepted form: startup stops. |
| `ContainerPermissions` | Must be empty: per-container permissions aren't implemented yet, and startup fails if it's set. |

Store the hash, not the key, wherever configuration gets committed or backed up:

```bash
# Linux
KEY="phx_$(openssl rand -hex 24)"; printf '%s' "$KEY" | sha256sum | cut -d' ' -f1
# macOS
KEY="phx_$(openssl rand -hex 24)"; printf '%s' "$KEY" | shasum -a 256 | cut -d' ' -f1
```

```powershell
$k = "phx_" + [Convert]::ToHexString([Security.Cryptography.RandomNumberGenerator]::GetBytes(24)).ToLower()
[Convert]::ToHexString([Security.Cryptography.SHA256]::HashData([Text.Encoding]::UTF8.GetBytes($k)))
```

Use `printf '%s'`, not `echo`: a trailing newline changes the hash. Give `$KEY` to the caller and
put the hash in configuration:

```json
{
  "Auth": {
    "ApiKey": {
      "Clients": [
        { "Id": "reporting-2026-10", "Name": "reporting", "Sha256": "<hex sha-256>", "Permission": "read" }
      ]
    }
  }
}
```

As environment variables, index the list: `Auth__ApiKey__Clients__0__Id`,
`Auth__ApiKey__Clients__0__Sha256` (or `__Key`), `Auth__ApiKey__Clients__0__Permission`. Entries
from different configuration sources merge **by list index**, so give each source its own indexes.

Send the key in the `X-Api-Key` header (`Auth:ApiKey:HeaderName`). An unknown, disabled or
expired key gets `401` with the same message; the server logs the real reason against the entry's
`Id`.

**Rotating a key:** add an entry with the same `Name` and a new `Id` and key, move callers over,
then disable or remove the old entry. Setting `Expires` on the old entry retires it on schedule.

> **Deprecated:** the older `Auth:ApiKey:Keys:<key>` shape, where the key itself was the setting
> name, is still accepted for one release, with a startup warning naming the entries. It put the
> key in configuration paths and environment-variable names, which tooling prints. Move each entry
> to `Clients`.

### Startup checks

The server validates its configuration at startup and refuses to start, with a message naming
the setting, when:

- `Auth:RequireAuthentication` is true and nothing could authenticate: no enabled API key and no JWT;
- outside Development, an API key is shorter than **32 characters**, or is a development key;
- a key has no `Permission`, or has `ContainerPermissions`;
- two entries share an `Id`, or two entries hold the same key (compared by hash, so a `Key` entry and a `Sha256` entry can collide);
- a `Key` is empty or whitespace, or a `Sha256` is the hash of the empty string. **`"Key": ""` fails startup**;
- an entry sets both or neither of `Sha256` and `Key`;
- JWT is enabled with a missing, placeholder or too-short `SecretKey`, or without `Issuer`/`Audience`;
- `Auth:Jwt:Authority` is set;
- an `Authentication` section exists. The section is `Auth`.

An entry that has already expired at startup only logs a warning. Startup errors never contain a
key or a hash.

### JWTs

Tokens must be **HS256**-signed with `Auth:Jwt:SecretKey`, carry `exp`, and match the configured
issuer and audience. They're validated with a 30-second clock skew. The caller's permission comes
from the token's `permission` claim.

### Permissions

Every REST route requires a permission level. A key's `Permission`, or a JWT's `permission`
claim, is `read`, `write`, `admin` or `full`; `full` is the same as `admin`, and each level
includes the ones below it.

| Level | Routes |
|---|---|
| none | `/health`, `/health/live`, `/health/ready` |
| `read` | Containers: list, get, statistics. Documents: list, get, content, metadata, versions. Every `/api/query` call (execute, explain, validate, compile, compiled execute, stream). `/api/transform` and stylesheet list, get, content and validate. Schema list, get, content, versions and the three validate endpoints, every `/api/v1/validate` call, and `/api/v1/schemas` list, get and bundles. |
| `write` | Containers: create, update. Indexes: add, remove, rebuild. Documents: create, update, content, delete, metadata update, version restore. Stylesheets: register, update, delete, and clearing the transform cache. Schema registration: `POST /api/schemas` and `POST /api/v1/schemas`. |
| `admin` | Containers: delete (`DELETE /api/containers/{containerId}`, see [Deleting a container](#rest-server-deleting-a-container)). `/health/details`. On `/api/schemas`: update (`PUT /api/schemas/{id}`), delete (`DELETE /api/schemas/{id}`) and activate (`POST /api/schemas/{id}/versions/{v}/activate`). `DELETE /api/v1/schemas/{name}`, and loading or unloading schema bundles. |

A credential without the level a route needs gets `403`. When `Auth:RequireAuthentication` is
`false`, an anonymous caller gets `401` on any write or admin route.

Queries and transformations are `read` routes: a query that updates a stored document is refused
with `XUST0002`, and XSLT has no path that writes to the database.

## Resource Access

Queries and stylesheets sent to either server can read only the stored documents, unless you list
directories in `PhoenixmlDb:ResourceAccess:AllowedFileRoots` or origins in
`PhoenixmlDb:ResourceAccess:AllowedHttpOrigins`. Both are empty by default and validated at
startup. See [Resource Access](../resource-access.md) and, for `import module` and
`fn:load-xquery-module`, [XQuery Library Modules](../xquery-modules.md). The gRPC server has no
transform service, so the stylesheet rules apply to the REST server only.

### gRPC server

The gRPC server reads its keys from **`PhoenixmlDb:Auth:ApiKeys`**, a list with the same fields
and rules as above: `Id`, `Name`, `Sha256` or `Key`, `Enabled`, `Expires`, plus `Scopes` in place
of `Permission`:

| Scope | Allows |
|---|---|
| `read` | reading documents, containers, indexes and server status |
| `write` | everything in `read`, plus changing data and indexes |
| `admin` | everything in `write`, plus deleting a container (`DeleteContainer`), backup, restore and shutdown |

An entry with no `Scopes` gets `read` and `write`. Queries run with the `read` scope.
A query that updates a stored document is refused with `XUST0002`; use the document APIs to
write. Clients send the key as gRPC metadata,
`authorization: Bearer <key>`. A wrong key gets `Unauthenticated`. A valid key without the scope a
call needs gets `PermissionDenied`.

An entry without an `Id` still works for one release: it uses its `Name` as its `Id`, with a
startup warning. A `Key` must be at least 32 characters.

**Where it listens:** `PhoenixmlDb:Endpoints:ListenAddress` (default `127.0.0.1`), `Port` (default
`5000`) and `HttpsPort` (default `5001`). With no keys configured, the server accepts every call,
and so it **refuses to start on a non-loopback address unless at least one key is configured**.
A hostname counts as non-loopback.

The cluster's Raft traffic is authenticated separately, by the cluster secret and a TLS
certificate, and needs no API key.

## Requests and errors

### REST server: queries

- **Query variables.** `"variables": { … }` in `POST /api/query` binds external variables. A JSON
  string binds as `xs:string`, a whole number as `xs:integer`, another number as `xs:decimal`,
  `true`/`false` as `xs:boolean`, an array as a sequence, and `null` as no binding. A JSON object
  is a `400` that names the variable.
- **Query errors** are HTTP `400` with a problem body that carries `xqueryErrorCode` and `detail`.
  `POST /api/query/validate` reports each static error with its own code, including errors in
  imported modules; `POST /api/query/compile` answers `400` with `xqueryErrorCode`.
- **Query limits.** A query past its time limit is `504` with `errorCode` `QUERY_TIMEOUT`. A query
  over `PhoenixmlDb:Query:MaxConcurrentQueriesPerApiKey` is `503` with `errorCode`
  `QUERY_LIMIT_API_KEY`. A read refused at a reader limit is `503` with `errorCode` `READER_LIMIT`
  and `setting` with the key of the limit. See
  [Reads During Writes](../reads-during-writes.md#queries).
- **Query compilation bounds.** A query over `MaxQueryTextLength`, `MaxQueryDepth`,
  `MaxQueryNodes`, `MaxPathSteps` or `MaxArrowCount` is `400`, with a message that names the setting.
  See [Server Configuration: Queries](server-configuration.md#rest-server-resource-limits).
- **A document deleted during a request** that reads it again is `404` with `errorCode` `NOT_FOUND`
  and `resourceType` `Document`.
- **A request its caller cancelled** is answered `499` and logged in one line at Information; the
  stack trace is logged at Debug only. A cancellation that is not the caller's (the client is still
  waiting) is answered `500` and logged at Error.

### REST server: transformations

This applies to `/api/transform`, `/api/transform/raw`, `/api/transform/pipeline`, and stylesheet
registration, update and validation.

| Situation | Answer |
|---|---|
| Error in the stylesheet or in its run | HTTP `400`, `title: "Transformation Error"`, `errorCode: "TRANSFORM_ERROR"`, `detail` beginning with the XSLT/XPath error code |
| XPath syntax error (`select`, `test`, value templates, variables, functions), in the stylesheet sent, in a file module or in an http(s) module | HTTP `400`, `detail` beginning `XPST0003: ` |
| Invalid `match` pattern | HTTP `400`, `detail` beginning `XTSE0340: ` |
| Registration or update of such a stylesheet | HTTP `400`, `detail` beginning `Invalid stylesheet: XPST0003: ` |
| `POST /api/transform/stylesheets/validate` | HTTP `200`, the error listed in `errors` |
| Pipeline with `ContinueOnError` | HTTP `200`, the step's `error` begins with the code |
| Nested past `PhoenixmlDb:Transform:MaxSourceNesting` | HTTP `400`, `errorCode: "TRANSFORM_ERROR"`, `detail` beginning `The source document nests elements more than 2000 deep; `, or `The stylesheet`, `A stylesheet module`, or `FODC0002: Cannot read '…': It nests` for a document the stylesheet loads (for which `doc-available` answers `false`) |
| Past `PhoenixmlDb:Transform:MaxExecutionTimeSeconds` | HTTP `504`, `errorCode: "TRANSFORM_TIMEOUT"` |
| Past the concurrency limits (`MaxConcurrentTransforms`, `MaxAbandonedTransforms`) | HTTP `503`, `errorCode: "TRANSFORMS_UNAVAILABLE"` |

The detail leads with the error code:

- Standard codes: `FORG0001: [line 1, col 132] Cannot cast …`, `FOER0000: Error raised by fn:error`.
- A code in no namespace: `MYCODE: …`.
- A code given with `fn:error(QName(ns, 'p:local'), …)`: `p:local: …`; with no prefix, `Q{ns}local: …`.
- The XPath parser's list of expected tokens is left out of its message. Text a stylesheet writes
  in `fn:error` or `xsl:message terminate="yes"` arrives unchanged.

A `match` pattern with a syntax error inside a predicate (`a[`, `a[1 +]`) is accepted by the
library.

### REST server: validation

- An unknown schema `type` on `/api/v1/validate`, `/upload`, `/xml` (`X-Schema-Type`) and `/batch`
  is HTTP `400`: `Unknown schema type '<value>'. Accepted: xsd, schematron, relaxng, dtd.`
- `/api/v1/validate/batch`: a schema reference that is not registered fails every document with
  `SCHEMA_NOT_FOUND`. A schema that does not compile fails every document with `VALIDATION_ERROR`.
  A schema `Uri` that is not served is a `400` for the whole request.
- `xs:include`, `xs:import` and `xs:redefine` of a registered schema name or a schema-directory
  file resolve; see
  [Schema locations in the REST server validators](../resource-access.md#schema-locations-in-the-rest-server-validators).
- `POST /api/v1/schemas` answers `201` with the schema info.
- A document nested more than 1024 elements deep is a validation error.

**Schemas and bundles are kept in the database.** A schema registered through `/api/v1/schemas`
survives a restart, and on a cluster every node has it. A document can be validated against it by
name (`registeredName`, `X-Schema-Name`, or an `xs:import` / `xs:include` location) on any node. The
same holds for which schema bundles are loaded (`/api/v1/schemas/bundles/{id}/load`, `/unload`): a
loaded bundle's schemas (`{bundleId}:{name}`) are read from its stored archive on every node.

- Registering or deleting a schema and loading or unloading a bundle are writes. On a cluster only
  the leader accepts them; a follower answers `503` with the `PhoenixmlDb-Leader` header.
- A schema whose stored form would be over 32 MiB is refused with `413`: a little under 24 MiB of
  schema, less with a long name or description. Nothing is written.
- A name that begins with a bundle's id and a colon (`dita-1.3:…`) is refused with `400`. While a
  bundle is loaded, a name under its id is looked up in the bundle only. Other names may hold colons
  (`urn:example:topics`). A name with a character XML cannot hold (a control character other than
  tab and line breaks, a lone surrogate) is refused with `400`.
- `GET /api/v1/schemas` lists the registered schemas, then the loaded bundles' schemas, in no
  particular order within each.
- `DELETE /api/v1/schemas/{bundleId}:{name}` answers `404`. Unload the bundle instead.
- A bundle archive is stored as chunk documents and a manifest that names them. Chunks that an
  interrupted upload left, and that no manifest names, are removed once they are an hour old: after
  the startup bundle import, and on a cluster on the leader each time it becomes leader and every 30
  minutes while it leads.
- A loaded bundle is served only from the archive it was loaded from. If the archive is replaced,
  the bundle is unloaded; load it again to use the new archive. A load record that does not match the
  stored archive, or cannot be read, is listed as not loaded (`isLoaded: false`).
- A load or unload that other writers changed three times while it ran answers `409`, and changes
  nothing; send it again. Two uploads of one archive at once can make each other write their chunks
  again; an upload that loses five times in a row answers `409`.
- Loading a bundle whose archive is in neither the database nor the bundle folder answers `500`,
  with a message that names the bundle id.

**DTD.** A document is validated against the DTD of the request. Its DOCTYPE's system or public
identifier is served that DTD. A document without a DOCTYPE, or with one that names no DTD, is
validated as if it declared its root element with that DTD.

- A document with an internal subset (`<!DOCTYPE r [ … ]>`) is invalid, `DTD_ERROR`.
- The DTD's own external entities are schema locations.
- Entities expand to at most 1,000,000 characters; past it the document is invalid.
- A DTD is read whole when it is registered or checked (`/api/schemas/validate-schema`). One that does
  not parse is refused with `The DTD does not parse: …`.
- An error text does not name where a file the DTD refers to is: a `file:` URI in the message is
  replaced by `(a file the DTD refers to)`.

**RELAX NG** (XML syntax). A document is valid only when the schema matches it whole.

- Implemented: `grammar`, `start`, `define` (with `combine`), `div`, `ref`, `element`, `attribute`,
  `group`, `interleave`, `choice`, `optional`, `zeroOrMore`, `oneOrMore`, `mixed`, `list`, `text`,
  `empty`, `notAllowed`, `value`, `data` (with `except`) with the built-in `string` and `token` and
  the XML Schema datatypes, and the name classes `name`, `anyName`, `nsName`, `choice` and `except`.
  Elements of other namespaces in a schema are annotations and are ignored.
- Refused when the schema is compiled (`400` at `POST /api/schemas`; every validation with it is
  invalid, `RNG_ERROR`): `include`, `externalRef`, `parentRef`, a nested `grammar`, `param`, another
  `datatypeLibrary`, an unknown datatype, a `ref` that no `define` names, a grammar without `start`, a
  reference that recurses outside an element, patterns nested more than 1,000 deep counting through
  references, and content RELAX NG does not allow.
- A document with an internal subset is invalid, `RNG_INTERNAL_SUBSET`. An external DOCTYPE that
  names no subset is read but resolves nothing.
- An invalid document has one error, `RNG_INVALID`, with the path and line of the element where the
  schema stops matching, and the element names expected there: at most 20, then `and N more`.
- One validation checks at most 200,000 patterns, 2,000,000 steps and 1,000,000 remembered
  derivatives; past any of them the document is invalid (`RNG_ERROR`). A recursion too deep for the
  thread's stack is `RNG_ERROR`. A cancelled request stops the validation.

**Schematron.** The validator reads ISO Schematron (`http://purl.oclc.org/dsdl/schematron`) with the
`xslt` query binding (XPath 1.0), and writes SVRL in `http://purl.oclc.org/dsdl/svrl`.

- Implemented: `sch:ns`; `sch:let` with `@value` in the schema, a pattern or a rule; `sch:pattern`;
  `sch:rule`; `sch:assert` and `sch:report`, whose text can hold `sch:name`, `sch:value-of`,
  `sch:emph`, `sch:dir` and `sch:span`. Every pattern checks every node; within a pattern a node is
  checked by the first rule whose context it matches. `sch:title`, `sch:p` and `sch:diagnostics` are
  read and ignored. `sch:include` is replaced by the referenced document's top-level element.
- Refused when the schema is compiled (`POST /api/schemas` answers `400`; `POST /api/v1/schemas`
  stores the schema, and every validation with it is invalid with that text): a root that is not
  `sch:schema` in the ISO namespace (`dml` and `ascc` schemas included); a `queryBinding` other than
  `xslt`; `sch:extends`, `sch:phase`, `sch:param` and any other Schematron element; an abstract
  pattern or rule; `is-a`; a pattern's `documents`; `defaultPhase`; a schema with no `sch:rule`; a
  rule with no `sch:assert` or `sch:report`; an element of another namespace inside a pattern or a
  rule; an expression that is not an XPath 1.0 expression by itself; a `let` whose value refers to a
  variable.
- A schema without `queryBinding` uses the `QueryBinding` validation option, default `Xslt1`.
  `Xslt2` and `Xslt3` are refused.
- The `phase` option: empty, `#ALL` or `#DEFAULT` checks every pattern; another phase is a validation
  error.
- A failed assert, and a report that fires, is an error unless its role is `warning` or `info` (a
  report without a role is `info`). A `warning` or `info` finding is reported and does not make the
  document invalid. Each finding names its pattern id (`pattern`), rule context (`ruleContext`), id,
  test and location (`/notes[1]/note[2]`, `/@code` for an attribute, `/text()[2]` for a text node,
  `/` for the document node).
- Limits of one validation: at most `MaxErrors` findings (default 100, 1 with `StopOnFirstError`, at
  most `PhoenixmlDb:Validation:MaxErrorsCeiling`), then the warning `SCHEMATRON_LIMIT`; at most
  `Timeout` (default 1 minute), also in the middle of one expression; SVRL of at most 10,000,000
  characters (past it: invalid, fatal `SCHEMATRON_OUTPUT_LIMIT`, no SVRL); node string values read
  of at most 100,000,000 characters in total (past it: invalid, fatal `SCHEMATRON_VALUE_LIMIT`, no
  SVRL). A text of the SVRL longer than 4096 characters is cut and ends with `… [truncated]`. A
  cancelled request stops the validation.
- A compiled schema is cached with its includes, so a changed include is compiled again.

### REST server: deleting a container

`DELETE /api/containers/{containerId}` needs the `admin` scope (a `write` key gets `403`) and takes
`?force=`:

- `force=true` deletes the container and its documents: `204`.
- `force=false` (the default) on a container that holds a document: `409`, `Container '<name>' is not
  empty. Pass force=true to delete with documents.` Nothing is deleted. The container's own settings
  document does not count as a document.
- `force=false` on an empty container deletes it: `204`.
- A missing container, or a reserved `_eps_` name: `404`.

### REST server: indexes

- `POST /api/containers/{containerId}/indexes/rebuild` rebuilds the container's indexes from this
  server's own documents, and is not sent to the other servers of a cluster. It answers `202` with
  `{ "containerId": "…", "message": "The indexes of container '…' were rebuilt on this server." }`.
- `POST /api/containers/{containerId}/indexes` answers `409` when the container, as the server reads
  it, already has a different index on the same target. If another add on that target lands between
  that read and the write, this add is skipped, and the answer is `200` with the container as it is,
  showing the other definition.
- `DELETE /api/containers/{containerId}/indexes/{indexName}` takes the name as `GET …/indexes` lists
  it. A metadata index is named by its EQName: the built-in tags index is `metadata:Q{}tags`. Dropping
  a full-text index removes the definition at once and answers `200`; the Lucene index is removed in
  the background. An index that was dropped meanwhile answers `200` (no change). An index that the
  container does not have when the request is read answers `404`.
- An index pattern that is not a [path pattern](../indexing.md#path-patterns) is `400`, on container
  create and on index add.
- An index with `IndexConfiguration.Unique = true` or `Enabled = false`, on container create (initial
  indexes) or index add, is `501`: `Index '<name>': IndexConfiguration … is refused: the server does
  not apply it …`.

### REST server: documents

- **Conditional writes.** `PUT /documents/{id}`, `PUT /documents/{id}/content`,
  `DELETE /documents/{id}` and `POST /documents/{id}/versions/{version}/restore` take an optional
  `If-Match` header with the document's ETag. The comparison and the write are one write
  transaction: the write is made only if the document is, at its commit, the version whose ETag was
  compared. Otherwise the answer is `412`. Of two conditional writes with the same ETag sent at the
  same time, at most one succeeds.
- **One transaction per request.** Everything a request writes is in one transaction: for an update,
  the version kept of the prior content (when the container keeps versions), the content, the
  properties and the tags; for a delete, the delete and the removal of the version history; for a
  restore, the version kept and the content. A reader sees all of it or none of it. The checks made
  before the write (tag conflict, metadata limits, size and schema checks) read the document and the
  container as they were before the transaction.
- **The ETag is computed from the content only.** `If-Match` does not protect a document's properties
  or tags.
- A request that finds the document changed 5 times in a row answers `409` with `errorCode`
  `CONFLICT`. One that waits 30 s for the database's write lock answers `503` with `errorCode`
  `WRITE_LOCK_BUSY`. Nothing is changed in either case. A restore's answer carries the `ETag` header.
- **JSON documents** are answered as JSON text, and restoring a JSON version stores JSON. See
  [JSON Storage: Reading JSON back](../json-support/json-storage.md#reading-json-back).
- A document nested more than 2,000 levels deep, or one that refers to an external entity, is `400`
  `VALIDATION_ERROR`; see [Documents & Storage](../documents-and-storage.md#storing-documents).
- Container names that begin with `_eps_` are reserved; see
  [Container names](../documents-and-storage.md#container-names).

### The XRX web API on EPS Server

The REST routes above are the XRX web API. Two hosts serve it: **XRX Server**, the standalone REST
server, and **EPS Server**, the gRPC server (`PhoenixmlDb.Server`). When EPS Server hosts the XRX web
API:

- It serves it on its TLS listener (`PhoenixmlDb:Endpoints:HttpsPort`) only.
- It uses its own database and its own API keys, `PhoenixmlDb:Auth:ApiKeys`, sent as a Bearer token
  (scopes `read`, `write` and `admin`). XRX Server's `Auth` section is not read, and per-container
  permissions are not available.
- It uses its own health endpoints, storage settings and telemetry. It reads `PhoenixmlDb:Query`,
  `PhoenixmlDb:Documents`, `PhoenixmlDb:Transform`, `PhoenixmlDb:Containers:Defaults` and
  `PhoenixmlDb:Validation`. `XrxServer:*` keys have no effect.
- `PhoenixmlDb.Server`'s own REST controllers are not served.
- One API key's concurrent-query limit is counted separately for gRPC and for the XRX web API.

**Under Raft**, every write is replicated: one request is one `WriteBatch` command in the Raft log.
Storing a schema bundle is the exception: one command per chunk, then one for the manifest.

- **Only the leader accepts writes.** A follower answers `503` with the leader in the
  `PhoenixmlDb-Leader` header, before it reads anything. Nothing was written; send the request to that
  node.
- **Other `503` answers**, by `errorCode`: `outcome-unknown` (the write may still apply; check before
  you send it again); `cluster-upgrading` (a member of the cluster runs a version that cannot apply
  `WriteBatch`; nothing was written; upgrade every node before you write through the XRX web API);
  `raft_needs_upgrade`, `raft_apply_failed`, `raft_committed_entry_missing` (this node has halted and
  refuses reads, queries and writes until it is repaired or rebuilt).
- **`413`** for a document over 32 MB or a command over 40 MB.
- **Reads are node-local** and not linearizable.

**Without Raft**, creating a container or changing its metadata waits at most 30 s for the write
lock, then answers `503` `WRITE_LOCK_BUSY`. Nothing was changed; try again.

### gRPC server

- For a coded query error, `error` begins with the code (`XQST0059: …`). Unary calls answer
  `success = false`. The streaming query answers status `InvalidArgument` with the same text.
- A regular-expression match that runs past `PhoenixmlDb:Query:RegexMatchTimeoutMs` is answered
  `DeadlineExceeded`.
- A query that runs past its limit (`timeout_ms`, at most `PhoenixmlDb:Query:MaxTimeoutSeconds`) is
  answered `DeadlineExceeded`. A query over `PhoenixmlDb:Query:MaxConcurrentQueriesPerApiKey`, a read
  refused at a reader limit, and a `BeginTransaction` over the transaction limits are answered
  `ResourceExhausted`. See [Reads During Writes](../reads-during-writes.md#queries).
- `PutDocument` and `UpdateDocument` answer a refused document name with `success = false` and
  `error` beginning `INVALID_DOCUMENT_NAME: `. `BulkPutDocuments` lists it in the per-document
  `errors`. See [the name rule](../documents-and-storage.md#the-name-rule).
- A query over a [query compilation bound](server-configuration.md#rest-server-resource-limits) is
  answered `InvalidArgument` with a message that names the setting.
- A query its caller cancelled (`ExecuteQuery`, `ExecuteQueryStream`, `ExecutePrepared`) is answered
  `Cancelled` and logged at Information. The query time limit is `DeadlineExceeded`.
- `CreateContainer` refuses settings the server does not apply: `validate_on_insert = true`, a
  non-empty `default_namespace`, and `compression` other than `COMPRESSION_NONE`. The answer is
  `success = false` with `error` `Container settings the server does not apply were refused: <each
  one>. …`. Nothing is created, and a Raft node proposes nothing. The client library's
  `ContainerOptions` sends neither setting unless the caller sets it.
- `DeleteContainer` needs the `admin` scope; a `write` key is answered `PermissionDenied`. With
  `force = true` it deletes the container and everything in it. With `force = false` (the default,
  also of the client library's `DeleteAsync`) it deletes an empty container, and refuses a container
  that holds a document: `success = false`, `The container '<name>' is not empty: it holds documents,
  so it is not deleted without force. …`. Nothing is deleted. On a Raft node the check runs when each
  node applies the delete, so every node refuses it alike.
- `CreateContainer`, `DeleteContainer` and `RebuildIndex` wait at most 30 s for the write lock, then
  answer `error` beginning `WRITE_LOCK_BUSY: `. Nothing is changed; the call can be made again.
- `RebuildIndex` acts on the node that receives the call.
- `GetDocument` and `BulkGetDocuments` answer a JSON document with JSON text; see
  [JSON Storage](../json-support/json-storage.md#reading-json-back).
- `MaxReceiveMessageSize` is enforced on the decompressed size of a compressed message, while it is
  decompressed. A request over it is refused with `RESOURCE_EXHAUSTED`. The gRPC default is 4 MB.

### Dump and load over gRPC

`AdminService.Dump` and `AdminService.LoadDump`; in the client library,
`client.Admin.DumpAsync(Stream, DumpRequestOptions?)` and
`client.Admin.LoadDumpAsync(Stream, LoadDumpRequestOptions?)`. The dump format and the load options
are described in [Documents & Storage: Portable dump and load](../documents-and-storage.md#portable-dump-and-load).

- Both need an admin-scoped key.
- A dump is sent as the engine writes it, 64 KiB a message. The last message carries the summary
  (`DumpSummary`: containers, documents, entries, snapshot, applied Raft index, missing containers,
  bytes, time). A load is read as it arrives: the first message carries the options, and every
  message carries data.
- A load over gRPC is checked as it is read: a dump refused part-way keeps the batches it committed.
  The error is `FailedPrecondition` (in the client, `PhoenixmlDumpLoadException`), and says how many
  documents were kept (`Loaded`, from the `phoenixml-dump-loaded` trailer). Loading the dump again
  with `Merge` and `DumpExistingDocuments.Skip` finishes it.
- A client that goes away cancels the call. A dump stops at its next entry. A load stops between
  documents, keeps its committed batches, and is answered `Cancelled`.
- The limits are in [Server Configuration: dump and load](server-configuration.md#grpc-server-dump-and-load).
  A dump with no read slot left is refused `ResourceExhausted`.
- On a Raft node a load is refused (`FailedPrecondition`). A dump is allowed and names the Raft index
  it read at.

## TLS

The gRPC server's TLS port uses Kestrel's standard certificate configuration, for example
`Kestrel:Certificates:Default:Path` and `Kestrel:Certificates:Default:Password`. The TLS port accepts
HTTP/1.1 as well as HTTP/2, so HTTPS health probes work against it. The plaintext port is HTTP/2
only and is bound on loopback. The cluster's Raft port has its own certificate settings; see
[Cluster Mode](cluster-mode.md#securing-the-raft-port).

## Load balancing

A single server needs no special handling behind a TCP or HTTP/2 load balancer. In a cluster, only
the leader accepts writes: a write sent to a follower is refused with the leader's id, and reads are
served from the node that receives them. See [Cluster Mode](cluster-mode.md#what-this-does-not-do-yet).

## Monitoring

### Health endpoints

Both servers expose the same endpoints. The public ones return **status only**: a plain-text body
of `Healthy`, `Degraded` or `Unhealthy`, with `200` for Healthy or Degraded and `503` for
Unhealthy.

| Endpoint | Auth | Checks |
|---|---|---|
| `/health/live` | anonymous | none: liveness only |
| `/health/ready` | anonymous | REST server: database, query engine, transform engine. gRPC server: storage, plus Raft when enabled. |
| `/health` | anonymous | the same as `/health/ready` |
| `/health/details` | **admin** | a JSON report with a fixed code and data per check, never exception text |

```bash
curl -i https://localhost:5001/health/ready
# HTTP/1.1 200 OK
# Healthy

curl -H "X-Api-Key: $ADMIN_KEY" https://localhost:5001/health/details
```

`/health/details` returns `401` without a credential and `403` for a key without admin permission.
Point a liveness probe at `/health/live`, and a readiness probe or load balancer at
`/health/ready`. On the gRPC server, `/healthz` is a deprecated alias of `/health` for one release,
and the standard `grpc.health.v1` service is available anonymously (overall service `""`; Degraded
maps to `SERVING`, Unhealthy to `NOT_SERVING`). The Raft port refuses health requests.

**Health codes** in the detailed report:

| Code | Status |
|---|---|
| `database_unavailable` | Unhealthy |
| `storage_map_nearly_full` | Degraded, when storage map usage reaches `PhoenixmlDb:Health:MapUsageDegradedPercent` (default 90, 1–100) |
| `raft_no_leader` | Degraded: a candidate, or a follower with no known leader |
| `raft_unavailable` | |
| `query_engine_unavailable`, `transform_engine_unavailable` | Unhealthy (REST server) |

A failed health check also logs event 3008 `HealthCheckFailed` (Error).

### Metrics and traces

The engine publishes metrics and traces through `System.Diagnostics`, under the names
`PhoenixmlDb.Storage`, `PhoenixmlDb.Indexing` and `PhoenixmlDb.Cluster`. See
[Logging: metrics and traces](../logging.md#metrics-and-traces).

## Containers

No container image is published. When you build one, configure the server through environment
variables:

```yaml
    environment:
      - PhoenixmlDb__Storage__DataPath=/data
      - PhoenixmlDb__Endpoints__ListenAddress=0.0.0.0
      # A non-loopback address needs at least one API key (PhoenixmlDb__Auth__ApiKeys__0__…).
```

## Best practices

1. **Use TLS** for anything that leaves the machine.
2. **Configure API keys** with the narrowest permission or scope each caller needs.
3. **Probe `/health/ready`** and alert on `Degraded` as well as `Unhealthy`.
4. **Back up** the data directory; replication is not a backup.

## Next Steps

| High Availability | Configuration | Support |
|-------------------|---------------|---------|
| **[Cluster Mode](cluster-mode.md)**<br>High availability | **[Configuration](../configuration.md)**<br>All settings | **[Troubleshooting](../troubleshooting.md)**<br>Problem solving |
