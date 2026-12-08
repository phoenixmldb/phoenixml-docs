---
title: Documents & Storage
description: Storing and retrieving XML and JSON documents in containers
sort: 2
---

# Documents & Storage

Documents and containers are the fundamental organizational units in PhoenixmlDb. This page covers container and document operations as well as the LMDB storage layer options that control durability, performance, and disk usage.

## Containers

A container is a logical grouping of related documents, similar to a table in a relational database or a collection in MongoDB.

### Creating Containers

```csharp
using PhoenixmlDb.Core;
using PhoenixmlDb.Storage;

await using var db = new DocumentDatabase("./data");

// Simple creation
var products = await db.CreateContainerAsync("products");

// With options
var orders = await db.CreateContainerAsync("orders", opts =>
{
    opts.PreserveWhitespace = false;
    opts.DefaultNamespaces.Add("o", "http://example.com/orders");
});

// Open existing or create new
var customers = await db.OpenOrCreateContainerAsync("customers");

// Open existing only (null if it does not exist)
IContainer? archive = await db.OpenContainerAsync("archive");
```

#### Container names

A new container's name is refused when it

- is empty or only white space, or begins or ends with white space;
- holds a control character (U+0000 to U+001F, U+007F to U+009F), a line or paragraph separator
  (U+2028, U+2029), an invisible character, or an unpaired surrogate. An invisible character is a
  format character of Unicode category Cf (such as U+200B, U+202E, U+FEFF, U+00AD, or the tag
  characters U+E0000 to U+E007F) or a Hangul filler (U+115F, U+1160, U+3164, U+FFA0);
- holds `/` or `\`, or is `.` or `..`;
- is longer than 511 bytes in UTF-8;
- begins with `_eps_` (refused by the servers only; the embedded engine does not reserve the
  prefix; see below).

Other names are accepted as written: `urn:example:orders`, `two words`, `ü-straße`. A single emoji is
accepted. A combined emoji, such as a family emoji, is refused, because U+200D joins its parts.

The rule is checked everywhere a container is created: `DocumentDatabase.CreateContainerAsync`, a
write batch, REST `POST /api/containers` (`400`), gRPC `CreateContainer` (`success = false`), and a
dump load, where a dumped name or a rename to such a name is refused before anything is loaded. A
replicated server checks the rule before the write enters the replicated log, not when it applies
an entry. The message shows the name with its control characters escaped (`\u001B`). A container
that already has such a name is still opened, listed and deleted by its exact name.

**Names beginning with `_eps_`** are reserved for the servers' own data: the XRX web API keeps its
schemas, stylesheets, document versions and schema bundles in such containers.

- They are not listed by REST `GET /api/containers` or gRPC `ListContainers`.
- A request that names one is answered as if the container did not exist: `404` from every REST
  route that takes a container, and "not found" from every gRPC call that takes a container name or
  id. Nothing in it is read or changed.
- A client cannot create one: REST `POST /api/containers` answers `400`, and gRPC
  `CreateContainer` answers `success = false`.
- The servers' own work, and an administrator's dump, load, backup and restore, keep these
  containers.

A gRPC call that names a container that does not exist is answered "not found" before anything is
written, on a replicated server as on a single one.

### Container Options

| Option | Description | Default |
|--------|-------------|---------|
| `Indexes` | Index definitions for the container (see [Indexing](indexing.md)) | None |
| `PreserveWhitespace` | Keep every whitespace character of XML documents. When `false`, whitespace-only text in element-only content (indentation) is dropped on store; whitespace in mixed content and under `xml:space="preserve"` is kept. A JSON document keeps all of its text whatever this setting is | `true` |
| `DefaultNamespaces` | Prefix-to-URI bindings available to every query on the container. A query's own `declare namespace` overrides them | Empty |
| `DefaultMetadataNamespace` | Namespace URI that unqualified metadata names resolve to (see [Metadata](metadata.md)) | `null` |
| `ValidationMode` | `None` or `WellFormed`: both store only well-formed documents. `Schema` is refused (`ArgumentException`: `ContainerOptions.ValidationMode = Schema is refused: the engine does not apply it. …`). It is refused by `CreateContainerAsync`, by `OpenOrCreateContainerAsync` when it creates the container, by a write batch's `CreateContainerOp` (`WriteBatchRefusedException` around it) and by a dump load that would create such a container (`DumpLoadException`, before anything is loaded). A container stored with `Schema` in an existing database still opens and takes documents | `None` |

`PreserveWhitespace` is `true` for a container created by the embedded engine
(`CreateContainerAsync`, `OpenOrCreateContainerAsync`), the gRPC server, a Raft cluster and the REST
API. A container keeps the option it was created with. To strip indentation, create the container
with `o => o.PreserveWhitespace = false` (embedded) or `preserve_whitespace = false` (gRPC; refused on
a Raft node, see [Cluster Mode](deployment/cluster-mode.md#container-settings-and-transactions-on-a-raft-node)).
Stripping makes documents smaller.

| `<p>a <b>b</b> <i>c</i></p>` | `PreserveWhitespace = true` |
|---|---|
| `string(doc(…))` | `a b c` |
| `serialize(doc(…))` | as written |
| `<r>` with indented `<e>` children: `string(doc(…))` | `\n  x\n  y\n` |

`DefaultNamespaces` are checked when the container is created: a binding the XQuery compiler would
reject (an empty prefix, a non-NCName prefix, or one that rebinds a predeclared prefix such as `fn`,
`xs` or `phx`) makes `CreateContainerAsync` throw `ArgumentException`.

### Container Operations

```csharp
// List all containers
await foreach (var info in db.ListContainersAsync())
{
    Console.WriteLine($"{info.Name}: {info.DocumentCount} documents (created {info.Created})");
}

// Delete a container
bool deleted = await db.DeleteContainerAsync("temp-data");
```

`DeleteContainerAsync` returns `false` if there was no such container. It has no force flag: it
always deletes the container with everything in it. It removes the container's
record and writes a tombstone for it in one write transaction. From its commit the container is not
found, not listed and not queried, and its name can be created again as a new container that holds
none of the old documents. `DatabaseStatistics.TotalDocumentCount` and `TotalNodeCount` leave the
deleted container out from the delete on.

**Purge.** `DocumentDatabase.PurgeDeletedContainersAsync` removes the deleted container's rows: the
documents with their nodes and metadata, then the index entries of every kind (the full-text
index's files and queue among them), then the tombstone. Each batch is its own write transaction of
at most 1,000 documents, 50,000 nodes and metadata rows, or 50,000 index entries, and about 200 ms.
Another writer gets the write lock between two batches. A purge stopped by a crash or a cancellation
is continued by the next call. `ContainersAwaitingPurge()` names the containers not purged yet.

- Both servers purge: EPS Server (the gRPC server) and XRX Server, at startup and then every 5 s
  while a container awaits purge. An embedded application calls `PurgeDeletedContainersAsync` itself.
- Index entries are removed through the attached index maintenance. A database opened without
  `EnableIndexing` removes the documents and leaves the container awaiting purge until a purge with
  indexing runs.

**A `Container` object held from before the delete** refuses writes and reads with
`ContainerNotFoundException`, also after the name is created again.

**What deletion does to the file.** A delete and a purge make the data unreachable through the
database. They do not erase it from the file: LMDB keeps freed pages, with their old bytes, in
`data.mdb` until it reuses them, and the file does not shrink. A backup with compaction
(`BackupAsync` with `compact: true`, the default) leaves free pages out. The engine does not replace
the live file with a compacted copy.

## Documents

Documents are individual XML or JSON documents stored within containers.

### Document Names

Document names are unique, case-sensitive identifiers within a container:

```csharp
// Simple names
await container.PutDocumentAsync("product.xml", xml);

// Hierarchical names (virtual paths)
await container.PutDocumentAsync("2024/01/order-001.xml", xml);
await container.PutDocumentAsync("2024/01/order-002.xml", xml);
await container.PutDocumentAsync("2024/02/order-003.xml", xml);

// List with prefix
await foreach (var doc in container.ListDocumentsAsync("2024/01/"))
{
    Console.WriteLine($"{doc.Name} ({doc.SizeBytes} bytes, {doc.ContentType})");
}
```

#### The name rule

A document name is a relative name inside its container. It is not a location. When a document is
**written**, the name is refused if it

1. is empty or only white space, or contains a control character U+0000 to U+001F or U+007F to
   U+009F, a line or paragraph separator, an invisible format character or an unpaired surrogate
   (the characters listed in [Container names](#container-names));
2. has a segment that is exactly `.` or `..` when split on `/` and `\`;
3. begins with `/` or `\`;
4. begins with a drive: one letter and a colon, with or without a separator;
5. begins with a URI scheme followed by `/` or `\`;
6. begins with `file:`, `phoenixml:` or `phx-schema:` in any letter case, whatever follows;
7. is longer than **507 bytes in UTF-8**.

Nothing is decoded or normalised. The length is checked first.

| Refused | Accepted |
|---|---|
| `a/../b`, `..`, `./x`, `a/./b`, `a\..\b` | `a/b/c.xml`, `a..b`, `..x`, `x..`, `...`, `a/.../b`, `.hidden` |
| `/x`, `\x`, `//host/x`, `\\server\share\x` | `a\b.xml`, names with spaces, Unicode, `%`, `%2e%2e/x` |
| `C:\x`, `c:/x`, `C:x`, `c:`, `a:b`, `x:doc.xml` | `ab:c`, `ns:doc.xml`, `ns:a/b.xml`, `a/b:c.xml` |
| `http://x`, `https://x`, `custom:/y`, `custom:\y` | `http:x.xml`, `urn:x`, `urn:isbn:0451450523` |
| `file:///x`, `file:x.xml`, `FILE:x.xml`, `phoenixml:container/c/x`, `phx-schema:x` | `log-2026-10-10T10:00:00.xml`, `report:2026.xml`, `2026-01-02T10:30.xml` |

Accepted names are stored and read back exactly as written. For accepted names with a colon,
`doc(name)`, `doc-available(name)`, `collection(name)` and `uri-collection(name)` find the stored
document.

The engine's document URI, `phoenixml:container/<container>/<name>`, is a URI for a document. It is
refused as a name. `doc()` by that URI works.

**Maximum length.** 507 bytes of UTF-8 (`DocumentNameRules.MaxNameBytes`): 507 ASCII characters,
253 two-byte characters, 169 three-byte characters. Container names and metadata names have their
own limits (511 and 499 bytes).

To check a name in advance, call `PhoenixmlDb.Storage.DocumentNameRules.Validate(name)` or
`IsValid(name)`.

**Where the rule is checked:**

| Host | Operations |
|---|---|
| Embedded | `PutDocumentAsync` (string and stream), `PutDocumentsAsync` (each document), `PutDocumentWithMetadataValuesAsync`, the same puts on a write transaction (at the put call), `DocumentDatabase.UpdateDocumentByIdAsync`; XML and JSON |
| gRPC server | `PutDocument` (with and without a transaction), `UpdateDocument` (by name and by id), `BulkPutDocuments`. With Raft, on the node that proposes the write. |
| REST server | `POST api/containers/{id}/documents`, `PUT …/documents/{docId}`, `PUT …/documents/{docId}/content`, `POST …/versions/{v}/restore` |

The rule is not checked by reads, deletes, listings, metadata reads and writes, queries, index
maintenance and rebuild, opening a database, or the apply of a replicated command. The engine has
no rename, move or copy of a document.

**Errors:**

| Host | Answer |
|---|---|
| Embedded | `PhoenixmlDb.Storage.InvalidDocumentNameException` (an `ArgumentException`). A null name is `ArgumentNullException`. `PutDocumentAsync(name, Stream)` checks the name before it reads the stream. |
| gRPC `PutDocument`, `UpdateDocument` | `success = false`, `error` = `INVALID_DOCUMENT_NAME: ` + the message |
| gRPC `BulkPutDocuments` | the document is listed in the per-document `errors` with the same text; the other documents are stored |
| Client SDK (`PhoenixmlDb.Client`) | `PhoenixmlException` with that text |
| REST server | HTTP `400`, `application/problem+json`: `title: "Validation Error"`, `errorCode: "VALIDATION_ERROR"`, `detail` = the message, `errors: [{ field: "name", message, code: "INVALID_DOCUMENT_NAME" }]`. An empty name on create is this `400` too. |

The message has this form:

```
Document name 'a/../b' is refused: a document name is not a location. A name must not have a segment that is '.' or '..'.
```

- The name is shown as written. Control characters are shown escaped. A name over 80 characters is
  cut and its length given. No text is longer than 400 characters.
- Over-long: `A name is at most 507 bytes in UTF-8; this one is 508.`
- In a `PutDocumentsAsync` batch, a refused name fails the call. The current uncommitted batch (up to
  1000 documents) is not stored. Batches committed earlier in the same call stay stored.
- The gRPC server logs a refused name as a warning.

**Documents stored under a name the rule refuses:**

- They stay readable, listable, queryable and deletable by their exact name: get, exists, list, get
  by id, `doc()`, `doc-available()`, `collection()`, metadata set / get / query / delete, delete,
  index rebuild. A database that holds such names opens with no warning.
- They cannot be written again under that name. A put, an update by id, a gRPC `PutDocument` /
  `UpdateDocument`, a REST `PUT` or a version restore is refused with the error above and changes
  nothing.
- A REST `PUT …/documents/{docId}` of such a document is refused even when only its metadata
  differs. `PUT …/documents/{docId}/metadata` has no name check.
- To change such a document: read it, put its content under an accepted name, and delete the old
  one by its exact name. A put does not carry metadata; copy it too if needed.
- Two stored names that `doc(name)` does not find by bare name: a name of the form
  `phoenixml:container/c/x`, and `C:x`. Both are found by their own document URI and by get, list
  and delete.

**Tools and the Mobile store:**

- Tools that derive document names from file paths must pass relative names without `.` or `..`
  segments. An absolute path, a `file:` URI, a drive path or a path with `..` is refused as a
  document name.
- `PhoenixmlDb.Mobile` keeps its own local store. The rule does not apply there.

### Storing Documents

Each put runs in its own write transaction: the document is parsed into nodes, stored and (when
indexing is enabled) indexed atomically.

```csharp
// From string
await container.PutDocumentAsync("doc.xml", """
    <root>
        <item>Content</item>
    </root>
    """);

// From stream (read in full, as UTF-8 unless a byte-order mark says otherwise;
// the stream is not disposed)
await using var stream = File.OpenRead("large-file.xml");
await container.PutDocumentAsync("large.xml", stream);

// From XDocument
var xdoc = new XDocument(
    new XElement("root",
        new XElement("item", "Content")));
await container.PutDocumentAsync("from-xdoc.xml", xdoc.ToString());

// Insert-only: throws DocumentExistsException if the name is taken
await container.PutDocumentAsync("tracked.xml", xml, new DocumentOptions { Overwrite = false });

// Many documents: committed in batches of up to 1,000 per write transaction
int stored = await container.PutDocumentsAsync(
[
    new DocumentInput("a.xml", "<a/>"),
    new DocumentInput("b.xml", "<b/>"),
]);
```

**Content rules.** Two kinds of XML document are refused before anything is written:

- **Elements nested more than 2,000 levels deep.** The document element is level 1, and entities
  count once expanded. The limit is a constant (`DocumentContentRules.MaxElementNesting`); there is no
  setting. Message: `Document 'deep.xml' is not stored: its elements nest 200000 levels deep, and the
  limit is 2000 (the document element is 1).`
- **A reference in the content to an external entity**, which the engine does not read. Message:
  `Document 'book.xml' is not stored: it refers to external entity 'chap1' (SYSTEM "chap1.xml"),
  which the engine does not read; storing it would drop that content.` A reference reached through an
  internal entity is refused too.

A document with an external DTD (`<!DOCTYPE book PUBLIC "-//OASIS//DTD DocBook XML V4.5//EN"
"docbookx.dtd">`, DITA), an external parameter entity, an internal entity, or an external entity
that is declared and not used is stored. Content that the check cannot read as XML (not well-formed,
or past the 1,000,000-character entity limit) is refused with the reader's `XmlException`. JSON is
not checked. Any other content is read as XML.

Both refusals are a `DocumentContentRefusedException` (an `XmlException`). They are checked where the
document name rule is: the puts on a container, the puts of a write transaction (at the put), a write
batch (`WriteBatchRefusedException` with the refusal inside; nothing of the batch is written), a
replicated put or update (before the command enters the log), and each document of a dump load (that
document fails; the load goes on). The gRPC put, update and bulk put answer `success = false` with
the text. The XRX web API answers `400` `VALIDATION_ERROR`.

On a thread with a small stack (1 MB or less), a document within the limit can fail to parse. It is
then that document's failure, with the message `Document 'x.xml' is not stored: it could not be
parsed on this thread's stack; its elements nest 2000 levels deep.` A dump load reports it and goes
on.

`DocumentOptions` has three properties: `ContentType` (`Xml` or `Json`; when `null`, content starting
with `{` or `[` is treated as JSON and everything else as XML), `Overwrite` (default `true`), and
`Metadata`, an initial set of metadata values stored atomically with the document.

### Retrieving Documents

```csharp
// Get the document (null if it does not exist)
IDocument? doc = await container.GetDocumentAsync("product.xml");
if (doc is not null)
{
    string xml = await doc.GetContentAsync();
    Console.WriteLine($"{doc.Name}: {doc.SizeBytes} bytes, modified {doc.Modified}");

    // As XDocument
    XDocument xdoc = XDocument.Parse(xml);

    // As a stream
    await using var content = await doc.GetContentStreamAsync();
}

// Check existence
if (await container.DocumentExistsAsync("product.xml"))
{
    // ...
}
```

`GetContentAsync` reassembles the document from its stored nodes, so the text that comes back is a
fresh serialization, not the original bytes. A carriage return in text is written as `&#xD;`, so an
XML parser reads it back as a carriage return. The same holds for gRPC `GetDocument`, XRX web API
`GET …/content`, copies in a write batch and a dump. In an existing database, stored XML text that
holds a carriage return also reads back with `&#xD;`. `GetContentStreamAsync` serializes the whole document
into memory and returns a read-only stream over it.

Each read returns one committed version of the document, whole, also while the document is
replaced or deleted. `GetDocumentAsync` followed by `GetContentAsync` is two reads: a document
deleted between them is a `DocumentNotFoundException` from the second. `ReadDocumentAsync(name)`
(`ContainerReadExtensions`, namespace `PhoenixmlDb.Storage`) returns the header, the content and the
metadata of one version in one call. See [Reads During Writes](reads-during-writes.md).

### Document Metadata

Metadata provides additional information about documents without modifying the document content:

```csharp
// Set metadata (in the container's default metadata namespace)
await container.SetMetadataAsync("product.xml", "modifiedBy", "admin");
await container.SetMetadataAsync("product.xml", "lastModified", DateTime.UtcNow.ToString("O"));

// Get one value (null if not set)
string? author = await container.GetMetadataAsync("product.xml", "modifiedBy");

// Get everything
var all = await container.GetAllMetadataAsync("product.xml");
```

The metadata calls throw `DocumentNotFoundException` when the document does not exist. Typed values,
qualified names, multi-value metadata and metadata queries are covered in [Metadata](metadata.md).

#### Accessing Metadata from XQuery

You can also read document metadata from XQuery with the `phx:metadata()` extension function. The
`phx` prefix is predeclared, and a `dbxml:` key names a system value from the document header
(`name`, `content-type`, `created`, `modified`, `size`, `node-count`):

```xquery
(: Run with container.QueryAsync, which evaluates it once per document
   with the document as the context item :)
if (phx:metadata(., 'author') = 'admin')
then phx:metadata(., 'dbxml:name')
else ()
```

```xquery
(: All metadata as a map :)
map:keys(phx:metadata(.))

(: System values :)
phx:metadata(., 'dbxml:created')   (: creation timestamp :)
phx:metadata(., 'dbxml:size')      (: document size in bytes, as xs:integer :)
```

See [Database Extensions](database-extensions.md) for the full reference.

### Querying Documents

`QueryAsync` runs an XQuery over the container's documents, once per document or once over the
container ([below](#once-per-document-or-once-over-the-container)).

```csharp
await foreach (var item in container.QueryAsync("//product[price > 20]/name/string()"))
{
    Console.WriteLine(item);
}

// Variables are bound as external variables
var vars = new Dictionary<string, object> { ["min"] = 20 };
await foreach (var item in container.QueryAsync(
    "declare variable $min external; count(collection()//product[price > $min])", vars))
{
    Console.WriteLine(item);
}
```

Inside a container query, `doc('name.xml')` resolves a document of the same container by name.

### Once per document or once over the container

A container query is evaluated in one of three ways:

- **Once per document**, with that document as the context item, the answers concatenated in
  document order:
  - a query that reads the context item and not `fn:collection()` (`/book`, `./title`,
    `sum(//price)`, `position()`);
  - a query that reads `fn:collection()` and not the context item, when its every answer depends on
    one document at a time (`collection()/book[price > 15]/title`). There `fn:collection()` returns
    the current document;
  - a query that reads both the context item and the default collection (`fn:collection()` or
    `fn:uri-collection()` with no argument, or with `()`). There `fn:collection()` returns every
    document of the container (those the server's document-name filter shows), wherever it is
    written in the query.
- **Once over the container**, with `fn:collection()` returning every document and no context item:
  any other query that reads `fn:collection()` and not the context item. That is an aggregate
  (`count`, `sum`, `string-join`, `distinct-values`, …), an `order by` or `group by`, a positional
  filter over the collection (`(collection()/book)[last()]`), or a shape the engine cannot prove to
  depend on one document at a time.
- **Once, with no context item**: a query that reads neither the context item nor `fn:collection()`
  (`1 + 1`, `"hello"`, `current-dateTime()`). It has a single answer.

| Query (three documents `d1.xml` to `d3.xml`, one `book` each, titles `t1` to `t3`, prices 10, 20, 30) | Answer |
|---|---|
| `1 + 1` | `2` |
| `1 instance of xs:integer` | `true` |
| `count(doc('d1.xml')//*)` | one count |
| `doc('d1.xml') ! name(.)` | one name |
| `/book/title/string()` | `t1 t2 t3` |
| `count(collection())` | `3` |
| `collection()/book/price/string()` | `10 20 30` |
| `/book[some $b in collection()/book satisfies $b/price > 25]/title/string()` | `t1 t2 t3` |
| `/book/(title/string(), count(collection()))` | `t1 3 t2 3 t3 3` |
| `count(collection()) + count(/book)` | `4 4 4` |

**What reads the context item.** A query reads the context item when it uses `.`; a path that starts
at the context item, rooted (`/book`, `//title`) or starting with an axis step (`title`, `./price`);
a unary lookup (`?key`); or a context-defaulting function (`position()`, `last()`, `string()`,
`name()`, `fn:id($x)`, …). This counts in the query body, in a prolog variable or `context item`
declaration initializer, and in an imported library module's variable that the query reaches.

- A context read inside a **function body** does not count: a function body has no caller focus.
- Navigation that starts somewhere else does not count: a path, `!` map or filter that starts at
  `doc('…')`, a variable or a function result (`doc('d1.xml')//*`, `$x//text()`,
  `doc('d1.xml')[1]`) takes its focus from those items. It is judged by where it starts:
  `doc(string(.))//a` reads the context item.
- Other expressions are judged by their parts: type expressions (`instance of`, `treat as`,
  `castable as`, `cast as`), `order by`, `group by`, `count` and window clauses, `switch`,
  `typeswitch`, `try`/`catch`, quantified expressions, lookups, constructors and updates.
- The engine is conservative. A query that it cannot prove free of the context item is evaluated
  once per document. A `declare context item`, a reference to a focus function (`name#0`,
  `root#0`), `fn:function-lookup` and an inline function (its body is not examined) keep a query
  per document.

A query that reads the collection and holds an expression the engine cannot look inside, or imports
a module that could not be read, is routed like a query that reads the collection but not the
context item: once per document when every answer provably depends on one document, otherwise once
over the container with no context item.

A call that names a document (`collection('d1.xml')`, or a computed argument) is resolved as
`fn:doc()` resolves it, and does not change how the query is evaluated. In the evaluation once over
the container there is no context item: a query that reads the context item only in a way the
engine cannot prove (an inline function called with it, for example) and needs the whole container
raises `XPDY0002`.

**An empty container.** On a container with no document (or none the server's document-name filter
shows):

- A query that reads the context item answers nothing: it has no document to be its context.
- A query over `fn:collection()` that does not read the context item answers as over an empty
  collection: `count(collection())` is `0`, `empty(collection())` is `true`, `exists(collection())`
  is `false`, and `(count(collection()), "end")` is `0`, `"end"`. Over a container the default
  collection always exists, so `fn:collection()` does not raise `FODC0002`.
- A query that reads neither answers once: `1 + 1` is `2`.

An empty container still compiles and checks the query, so a compile-time error is raised as it
would be on a populated container (`$undeclared` → `XPST0008`, a syntax error → `XPST0003`, a query
over a limit → its `PHXQL` code). A run-time error in a query that is evaluated there is raised too:
`1 div 0` → `FOAR0001`, `fn:error()` → `FOER0000`, `fn:doc('d0.xml')` for a document that is not
there → `FODC0002`.

A query reads the collection wherever `fn:collection()` is written in it, and inside an imported
module function or variable it reaches. That includes `fn:collection()` written only inside:

- a quantified expression's `in` clause (`some $x in collection()/book satisfies …`);
- a `typeswitch` case or default, a `switch` case value or result;
- a `catch` clause;
- a map constructor's key or value, a record constructor's field;
- a string constructor's `` `{…}` `` interpolation;
- a `copy` binding of a transform expression;
- a window clause's `start` or `end` `when` condition;
- an expression embedded in a full-text selection (`contains text { … }`).

The same holds for an aggregate, `position()` or `last()` written there: the query is evaluated as it
would be with that expression written at the top level.

| Query (three documents, one `book` each) | Answer |
|---|---|
| `some $x in collection()/book satisfies $x/price > 25` | `true` |
| `typeswitch (1) case xs:integer return count(collection()/book) default return 0` | `3` |
| `map { 'n': count(collection()/book) }?n` | `3` |
| `switch (1) case 1 return count(collection()/book) default return 0` | `3` |

A query nested deeper than the parser accepts (92 nested parentheses and more) is refused by the
parser with `XPST0003`. A query the parser accepts is evaluated by these rules whatever its depth.

### Updating Documents

There is no partial update: storing a document under an existing name replaces it. The previous
version's nodes, index entries and metadata index rows are reclaimed in the same transaction, and
metadata the new put does not mention is kept.

```csharp
// Full replacement
await container.PutDocumentAsync("product.xml", newXml);
```

### Deleting Documents

```csharp
// Delete single document (false if it did not exist)
bool deleted = await container.DeleteDocumentAsync("old-product.xml");

// Delete multiple documents
var names = new List<string>();
await foreach (var info in container.ListDocumentsAsync("temp/"))
{
    names.Add(info.Name);
}
foreach (var name in names)
{
    await container.DeleteDocumentAsync(name);
}
```

Deleting a document removes its header, metadata, nodes and index entries.

## JSON Documents

PhoenixmlDb stores JSON documents by converting them to the XML representation defined for
`fn:json-to-xml` (elements in the `http://www.w3.org/2005/xpath-functions` namespace):

```csharp
// Store JSON (detected from the leading '{'; or set ContentType = ContentType.Json)
await container.PutDocumentAsync("user.json", """
    {
        "id": 1,
        "name": "Alice",
        "email": "alice@example.com",
        "roles": ["admin", "user"],
        "profile": {
            "age": 30,
            "city": "New York"
        }
    }
    """);

// Query JSON documents with XQuery
await foreach (var name in container.QueryAsync("""
    declare namespace j = "http://www.w3.org/2005/xpath-functions";
    /j:map[j:array[@key = 'roles']/j:string = 'admin']/j:string[@key = 'name']/string()
    """))
{
    Console.WriteLine(name);
}
```

The document keeps `ContentType.Json`, but `GetContentAsync` returns the stored XML representation,
not the original JSON. So do `ContainerReadExtensions.ReadDocumentAsync` and `ReadContentAsync`.
Their overloads that take `JsonReadForm.Json` return JSON text. The XRX web API and the gRPC server
answer with JSON text by default; see
[JSON Storage](json-support/json-storage.md#reading-json-back).

A JSON document's strings and keys keep every character, in every container: a carriage return
(`"a\rb"`, `"a\r\nb"`) is stored and read back, and a whitespace-only string (`" "`, `"\t"`) is
stored whatever the container's `PreserveWhitespace` is. The XML form of a JSON document has no text
but its strings and numbers. For JSON documents in existing databases, see
[JSON Storage: Existing databases](json-support/json-storage.md#existing-databases).

### JSON to XML Mapping

| JSON | XML (prefix `j` = `http://www.w3.org/2005/xpath-functions`) |
|------|-----|
| `{"key": "value"}` | `<j:map><j:string key="key">value</j:string></j:map>` |
| `[1, 2, 3]` | `<j:array><j:number>1</j:number><j:number>2</j:number><j:number>3</j:number></j:array>` |
| `true` / `false` | `<j:boolean>true</j:boolean>` |
| `null` | `<j:null/>` |
| `123` | `<j:number>123</j:number>` |

A member of an object carries its name in the `key` attribute.

## Storage Options

The storage layer is backed by LMDB. `LmdbStorageOptions` (namespace `PhoenixmlDb.Storage.Lmdb`)
controls how PhoenixmlDb uses it; pass it to the `DocumentDatabase` constructor. The full list is in
[Configuration](configuration.md#all-options).

### Map Size

The map size is the virtual address space LMDB reserves for the memory-mapped file, and so the
maximum database size. It reserves address space, not memory or disk: `data.mdb` grows only as data
is written.

```csharp
var options = new LmdbStorageOptions
{
    // 10 GiB maximum
    MapSize = 10L * 1024 * 1024 * 1024
};
```

The default is 50 GiB in a 64-bit process and 1 GiB in a 32-bit process. The engine never grows the
map at runtime; when it is full, writes throw `PhoenixmlDbStorageException`. To change it, dispose
the database and reopen it with a different `MapSize`. Reopening a writable database with a
`MapSize` at or below the space its data already uses throws `LmdbMapSizeTooSmallException`.

### Sync Modes

**Normal (Default)** — committed data is synced to disk on commit.

**NoSync** — fastest writes, but committed data may be lost on a system crash:

```csharp
var options = new LmdbStorageOptions { NoSync = true };
```

> **Warning:** Use `NoSync = true` only for temporary or recoverable data.

### Read-Only Mode

```csharp
var options = new LmdbStorageOptions { ReadOnly = true };
await using var db = new DocumentDatabase("./data", options);
```

Read-only mode opens the database without write capability. The on-disk
environment is still memory-mapped, so reads are fast; only mutations are
disallowed.

**When to use:**

- Analytics or reporting workloads against a production database
- Multi-process scenarios where one writer and many readers share a directory
- Browsing a backup or snapshot without risk of accidental modification
- Embedding a fixed dataset (e.g. shipped reference data) in an application

**What works:**

- Queries
- Reading documents, metadata and container listings
- Multiple concurrent read transactions across threads and processes
- `db.Statistics`, `db.GetStorageUsage()`

**What does not work — and why:**

Read-only mode cannot create new structures on disk. **The environment and
the named databases the engine uses must already exist** — LMDB cannot
allocate them read-only.

This means you cannot open a brand-new empty directory in read-only mode
and then "fill it in" lazily. The directory must have been initialized by
a writer first.

```csharp
// ❌ This fails: the directory has no data yet, so opening throws
Directory.CreateDirectory("./fresh");
await using var db = new DocumentDatabase("./fresh", new LmdbStorageOptions { ReadOnly = true });

// ✅ This works: a writer initializes first, then a reader attaches
await using (var writer = new DocumentDatabase("./fresh"))
{
    await writer.CreateContainerAsync("my_container");
    // (writer disposes, data is on disk)
}

await using var reader = new DocumentDatabase("./fresh", new LmdbStorageOptions { ReadOnly = true });
var container = await reader.OpenContainerAsync("my_container");  // Works — container exists
```

**Multiple readers:**

PhoenixmlDb supports many concurrent readers per process and across
processes. Each reader gets a consistent snapshot at the moment its
transaction begins (see [MVCC](transactions.md#mvcc-multi-version-concurrency-control)).

A reader transaction can be held open while sub-queries open additional
short-lived read transactions on the same thread — the engine does not bind
reader slots to the calling thread, so there is no per-thread reader limit
beyond `MaxReaders` (default 126). Read transactions from `BeginRead` and running queries have
limits of their own; see [Reads During Writes: Limits on readers](reads-during-writes.md#limits-on-readers).

**Multi-process pattern:**

```csharp
// Process A — writer (long-running service)
await using var writer = new DocumentDatabase("./shared");

// Process B, C, D — readers (CLI tools, dashboards, etc.)
await using var reader = new DocumentDatabase("./shared", new LmdbStorageOptions { ReadOnly = true });
```

Within one process, a directory can be open in only one `DocumentDatabase` at a time, read-only or
not; a second open throws `LmdbEnvironmentAlreadyOpenException`.

Readers see a consistent snapshot per transaction; the writer's commits
become visible to readers that begin a transaction after the commit.

### Write Map Mode

```csharp
var options = new LmdbStorageOptions { WriteMap = true };
```

Uses a writable memory map (`MDB_WRITEMAP`) for writes. Can improve write performance but has
different crash characteristics.

### Maximum Readers and Named Databases

```csharp
var options = new LmdbStorageOptions
{
    MaxReaders = 256,    // Default: 126
    MaxDatabases = 64    // Default: 64; must be at least 16
};
```

`MaxDatabases` limits LMDB named databases, not containers: every container lives in the same
named databases, and the engine opens 16 of them (7 for storage, 9 more when indexing is enabled).

## Storage Layout

PhoenixmlDb creates these files in the database directory:

```
./data/
├── data.mdb          # Main data file
└── lock.mdb          # Lock file
```

## Backup and Recovery

Backups are **consistent while the database is being written to**: they use LMDB's native
consistent copy, inside its own read transaction. Measured: 0 of 2,400 copies taken under
concurrent writes were torn (before phoenixml #87 was fixed, 251 of 300 were). This applies to
`BackupAsync`, `BackupToStreamAsync`, `BackupService`, the gRPC admin backup and cluster snapshots.

- **Map size headroom.** A backup holds a read transaction for its whole duration, so under heavy
  writes the data file can grow while it runs. Size `MapSize` with room for write volume × backup
  duration, or a write can fail with a map-full error.
- **Disk space.** The backup is written to a staging directory (`.phoenixml-backup-*.tmp`) beside
  the destination, flushed to disk, then renamed into place, so overwriting an existing backup briefly
  needs room for both. `BackupService` removes staging directories older than an hour when it starts.
- **Write transactions.** A non-compact backup called on a thread that holds an open write
  transaction throws `InvalidOperationException`.

### File Backup (`BackupAsync`)

Writes a copy of the database to a single file. The database stays open while it runs.

```csharp
await db.BackupAsync("./backups/db-2026-01-01.mdb");
```

The destination's directory is created if needed. With `compact: true` (the default), free pages are
left out, so a database that has had many deletes produces a much smaller file (2.1 MB instead of
8.3 MB in one measurement after deleting three quarters of the data). If a compact copy finds a page
leak, it falls back to a plain copy, which is also consistent, and logs event 1010.

`PhoenixmlDb.Storage.Backup.BackupService` (a hosted `BackgroundService` configured with `BackupOptions`) runs
`BackupAsync` on an interval and prunes old backups.

### Stream Backup (`BackupToStreamAsync`)

Writes the same backup to any `Stream` — a local file, a network socket, a cloud upload stream:

```csharp
await using var fs = File.Create("./backup.mdb");
await db.BackupToStreamAsync(fs);
```

It backs up to a temporary file first, then copies that file to the stream.

### Restore

Restore into a directory that no `DocumentDatabase` has open:

```csharp
// From a backup file. Throws if ./restored already holds a database, unless overwrite is true.
await DocumentDatabase.RestoreAsync("./restored", "./backups/db-2026-01-01.mdb", overwrite: false);

// From a stream
await using var snap = File.OpenRead("./backup.mdb");
await DocumentDatabase.RestoreFromStreamAsync("./restored", snap);

// Open the restored database
await using var db = new DocumentDatabase("./restored");
```

Every restore path writes `data.mdb.restore.tmp` in the target directory, flushes it and checks its
format before replacing `data.mdb`, so an interrupted restore can't leave a half-written file. A
restore needs a stopped database: it throws `InvalidOperationException` if the database is open in
this or another process. A backup or stream in the old LMDB 0.9 format is refused with
`LmdbMigrationRequiredException`; see [Upgrading to LMDB 1.0](deployment/lmdb-upgrade.md).

A database can also restore itself when it opens: set `RestoreFromPath`, `RestoreFromDirectory` or
`RestoreFromStream` in `LmdbStorageOptions`, and the backup is restored when `data.mdb` is missing or
empty (or always, with `RestoreOverwrite = true`). `DocumentDatabase.ListBackups(directory)` lists the
`*.mdb` files in a directory, newest first.

### Portable dump and load

A dump is a portable copy of the database's content, independent of the storage format.
`DocumentDatabase.DumpAsync(Stream, DumpOptions?, CancellationToken)` writes one, and
`DocumentDatabase.LoadDumpAsync(Stream, LoadDumpOptions?, CancellationToken)` loads one.

```csharp
await using (var output = File.Create("./db-dump.tar.gz"))
{
    DumpReport dump = await db.DumpAsync(output);
}

await using var input = File.OpenRead("./db-dump.tar.gz");
LoadDumpReport load = await other.LoadDumpAsync(input);
```

**What a dump holds.** A dump is a gzip-compressed tar. It holds each container's options, index
definitions and `created` and `modified` times, each document's content, and a JSON record of each
document's times and metadata.

- Every container, or those named in `DumpOptions.Containers` (each must exist; a missing name is
  refused before anything is written), and their documents, or those whose names begin with
  `DumpOptions.Prefix`.
- XML is written as `GetContentAsync` returns it. A JSON document is written as JSON, with its
  members in stored order and its numbers as stored.
- Metadata is written with its exact XSD type and lexical form, including the offset of an
  `xs:dateTime`, the fraction of a second of an `xs:time`, and the `xs:float` type.
- Not in a dump: ids, index contents, and the metadata names the engine computes (`size`,
  `node-count`, …).
- On a replicated node, the dump names the index of the last applied Raft entry.

**One moment.** By default a dump reads the database in one read transaction: it is the database as
it was when the dump began. It counts as one of the `MaxReadTransactions`, and space written after it
began is not reused while it runs. `DumpOptions.PerContainerSnapshot` reads each container in a
transaction of its own; a container deleted before its turn is listed as `missing` in the trailer
and in `DumpReport.Missing`. `DumpOptions.MaxSnapshotLifetime` limits how long a dump's read
transaction lasts; reaching it fails the dump with `DumpSnapshotEndedException`.

**Integrity.** Each tar entry carries the SHA-256 of its data. The last entry, `phxdump-end.json`,
holds the counts and a hash of the list of entries. The hashes find damage and truncation; they are
not a signature. A dump that fails or is cancelled stops inside the gzip stream, so gzip and tar
report it as incomplete, and the exception that failed the dump is thrown.

**Paths.** Each document is a file under `containers/<container>/documents/<name>`, and the dump
extracts with `tar -xzf` (`--warning=no-unknown-keyword` quietens GNU tar). The real names are in the
entries' PAX attributes. A name that cannot be a path (`..`, a backslash, a control character, a
segment over 255 bytes, or a name under another document's name, such as `a` and `a/b`) gets a
neutral path, numbered by position; compare dumps by the names in the attributes. On file systems
that fold case, extraction can merge names that differ only in case.

**Loading.** `LoadDumpAsync` creates each dumped container with its options and index definitions,
and writes its documents with their content, metadata, and their dumped `created` and `modified`
times. A database loaded from a dump and dumped again gives the same dump, apart from the manifest's
time and engine version and the containers' own times.

| `LoadDumpOptions` | Effect |
|---|---|
| `Merge` | Load into a container that exists. Its options must agree with the dumped ones; otherwise the load is refused, naming the first difference (`options.preserveWhitespace`, …). Without `Merge`, a container that exists is refused. |
| `UseExistingOptions` | With `Merge`, load into the container as it is. |
| `ExistingDocuments` | A document that exists is a failure in the report (`Fail`, the default; the load goes on), kept (`Skip`), or replaced (`Overwrite`). A replacement keeps the dumped `created`; its `modified` is the dumped one or the time of the load, whichever is later. |
| `Containers` | Load only the named dumped containers. The others are still read and checked. A name the dump lacks is refused. |
| `Renames` | Load a dumped container under another name. Two that would load into one container are refused. A rename that matches nothing is named in `LoadDumpReport.Warnings`. |
| `PartialOk` | Load what is intact. A damaged document or container is a failure in the report, and a dump that ends early is loaded up to where it ends. `LoadDumpReport.Complete` says whether the whole dump was read and found intact. |
| `MaxEntryBytes` | The most one entry may declare (default 32 MB). |
| `MaxTotalBytes` | The most the whole dump may decompress to (no limit by default). |

- **Checks.** Every entry's hash, the names against the attributes, the order of the entries, the
  trailer's count and entry-list hash, and the format version (a newer one is refused) are checked.
  The trailer is required. When the stream can seek, the whole dump and the containers are checked
  first, so a damaged dump or a refused container writes nothing. When it cannot (a pipe, a network
  stream), the checks run as the load reads.
- **A dump from anyone.** Every tar header is read before the tar reader sees it: only PAX regular
  files pass, an entry may declare at most `MaxEntryBytes` and a PAX header at most 64 KB. A PAX
  header may not carry a `size` or `GNU.sparse.*` record, and after the first zero block there may
  only be zeros.
- **A document over 32 MB.** `DumpReport.Warnings` names each document over the default load limit,
  with the `MaxEntryBytes` that loads it (`DumpReport.LargestEntryBytes` is the largest entry). A
  load refused for one names the document and the size to give.
- **Times** in a record (`created`, `modified`) and `xs:dateTime` metadata values are read in any
  `xs:dateTime` form: the fraction optional and of any length (cut at 100 nanoseconds), `Z`, an
  offset, or no zone. Record times are kept as UTC; a time with no zone is UTC. An `xs:time` value is
  read with or without its fraction. `24:00:00`, an `xs:time` with a zone, and anything but ASCII
  digits are refused.
- **Batches.** Documents are written in transactions of up to 1,000 documents or 8 MB of content. A
  load is not one transaction: a load that stops keeps the batches it committed
  (`DumpLoadException.Progress`, `LoadDumpReport.LastCommitted`). Loading the same dump again with
  `Merge` and `ExistingDocumentPolicy.Skip` finishes it.
- **A document that fails** (XML or JSON that does not parse, a refused name or content, a document
  that exists, conflicting metadata) is left out alone and named in the report. The store's own
  failure (full, closed), or any other error, stops the load with `DumpLoadException`.
- **Not on a cluster node.** A database that the Raft state machine applies to refuses a load. So
  does a standalone database restored from a cluster node's backup, or copied from its store, with
  its own message.
- **The report** names the containers loaded (created or merged), the counts loaded and skipped, the
  batches, each failure, the dump's scope (`IsPartialDump`), and the time taken.
- Indexes are maintained as for any put, and the full-text queue drains in the background.

The gRPC server offers dump and load to admin keys; see
[Server Mode: Dump and load over gRPC](deployment/server-mode.md#dump-and-load-over-grpc).

### Offline Backup

When the database is not running, you can copy the files directly:

```bash
# Cleanest: stop the writer first, then copy
systemctl stop my-app
cp -r ./data ./backup
systemctl start my-app
```

Copying a live database directory with `cp` risks an inconsistent copy if writes happen during it.

## Disk Space Management

### Monitor Usage

```csharp
var usage = db.GetStorageUsage();
Console.WriteLine($"Used: {usage.UsedBytes / 1024 / 1024} MB");
Console.WriteLine($"Free: {usage.FreeBytes / 1024 / 1024} MB");
Console.WriteLine($"Total: {usage.MapSize / 1024 / 1024} MB ({usage.PercentUsed:F1}% used)");

var stats = db.Statistics;
Console.WriteLine($"{stats.ContainerCount} containers, {stats.TotalDocumentCount} documents, {stats.TotalNodeCount} nodes");
```

`FreeBytes` is the space left before the map is full, not free space on the disk.

## Best Practices

### Container Design

1. **Group related documents** — Put documents that are often queried together in the same container
2. **Separate by access patterns** — Different containers for read-heavy vs write-heavy data
3. **Consider index scope** — Indexes are configured per container

### Document Design

1. **Use meaningful names** — Names should identify the document content
2. **Leverage virtual paths** — Use `/` in names for logical organization and prefix listing
3. **Keep documents focused** — Don't store unrelated data in one document
4. **Use metadata** — Store non-content information as metadata

### Storage

1. **Set an appropriate MapSize** — Larger than the data you expect to hold
2. **Monitor usage** — Watch `GetStorageUsage().PercentUsed`
3. **Regular backups** — Use `BackupAsync`, `BackupToStreamAsync` or `BackupService`
4. **SSD recommended** — For production workloads

### Storage Troubleshooting

**Map full (`PhoenixmlDbStorageException`)** — Dispose the database and reopen it with a larger `MapSize`.

**Max readers reached** — Increase `MaxReaders` or ensure read transactions are being disposed.

**Slow writes** — Check disk I/O, and store many documents with `PutDocumentsAsync` (batched
transactions) rather than one put per document.
