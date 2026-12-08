---
title: JSON Storage
description: How JSON documents are stored, the XML mapping, and storage options
sort: 1
---

# JSON Storage

This guide covers how JSON documents are stored, the options that apply, and what is and is not available.

## Storing JSON Documents

### Basic Storage

JSON goes through the same `PutDocumentAsync` as XML:

```csharp
var container = await db.OpenOrCreateContainerAsync("data");

// Store a JSON string (detected from the leading '{' or '[')
await container.PutDocumentAsync("doc.json", jsonString);

// Store from an object
var user = new { Name = "Alice", Age = 30 };
await container.PutDocumentAsync("user.json", JsonSerializer.Serialize(user));

// Force JSON handling regardless of content
await container.PutDocumentAsync("doc.json", jsonString,
    new DocumentOptions { ContentType = ContentType.Json });
```

The document name's extension plays no part in detection.

### Storage Options

The options are the ordinary `DocumentOptions`:

| Property | Effect for JSON |
|----------|-----------------|
| `ContentType` | `ContentType.Json` forces JSON parsing; `null` (default) detects from the content |
| `Overwrite` | `false` throws `DocumentExistsException` if the name exists (default `true`) |
| `Metadata` | Metadata written with the document |

There are no JSON-specific storage options.

### What Is Stored

The JSON is converted to its `fn:json-to-xml` XML representation (namespace `http://www.w3.org/2005/xpath-functions`) and only that is stored:

```csharp
await container.PutDocumentAsync("user.json", """
    {
        "name": "Alice",
        "score": 95.5
    }
    """);

var doc = await container.GetDocumentAsync("user.json");
Console.WriteLine(doc!.ContentType);            // Json
Console.WriteLine(await doc.GetContentAsync());
// <?xml version="1.0" encoding="utf-8"?><map xmlns="http://www.w3.org/2005/xpath-functions"><string key="name">Alice</string><number key="score">95.5</number></map>

// Back to JSON text
await foreach (var json in container.QueryAsync(
    "xml-to-json(/fn:map)", variables: null, documentNameFilter: n => n == "user.json"))
    Console.WriteLine(json);                     // {"name":"Alice","score":95.5}
```

The original text, including its whitespace, is not preserved. `SizeBytes` reports the UTF-8 length of the JSON as submitted. See [JSON Support](index.md#json-to-xml-mapping) for the full mapping.

### Strings keep every character

A JSON document's strings and keys keep every character, in every container:

- A carriage return in a string is stored and read back: `"a\rb"` stays `"a\rb"`, and `"a\r\nb"`
  stays `"a\r\nb"`. The XML form writes it as `&#xD;`.
- A whitespace-only string (`" "`, `"\t"`, `"\n"`) is stored as written, whatever the container's
  `PreserveWhitespace` is. Whitespace stripping applies to XML indentation; the XML form of a JSON
  document has no text but its strings and numbers.

### Existing databases

A JSON document in an existing database keeps what was stored. A carriage return that was stored as
a line feed stays a line feed, and a whitespace-only string that was stored empty stays empty. Store
the document again to keep those characters.

## Reading JSON back

By default the embedded API returns the stored XML form: `IDocument.GetContentAsync`,
`ContainerReadExtensions.ReadDocumentAsync` and `ReadContentAsync`. The servers answer with JSON text
by default, turned back from the stored form as a dump does: members in stored order, numbers as
stored. Every route can give either form; the XML form is the stored form, exactly as the embedded
API returns it.

| Server | Routes that answer with JSON text |
|---|---|
| XRX web API (XRX Server and EPS Server) | `GET …/documents/{docId}` (`Content`, `Format: Json`); `GET …/documents/{docId}/content` (`application/json`); `GET …/documents/{docId}?version=N` of a version kept from a JSON document; the answers of `POST …/documents`, `PUT …/documents/{docId}`, `PUT …/documents/{docId}/content` and `POST …/documents/{docId}/versions/{version}/restore`; the `Content-Length` of `HEAD …/documents/{docId}` |
| gRPC server | `GetDocument`, `BulkGetDocuments` |

### Choosing the form

| Where | How | Values |
|---|---|---|
| XRX web API, routes that answer with a document envelope (all above but `…/content`) | Request header `X-Json-Content-Form` (`Accept` chooses how the envelope itself is serialized) | `json` (the default, also when the header is absent) or `xml`, in any case. Any other value is `400`, and nothing is read or written. `HEAD` honours it too (`ETag`, `Content-Length`) |
| XRX web API, `GET …/documents/{docId}/content` | `Accept` | `application/xml` or `text/xml` preferred over `application/json` (by quality, then order) answers the XML form with that media type. `application/json`, `*/*`, no `Accept`, or none of the three answers JSON text as `application/json` |
| gRPC `GetDocument`, `BulkGetDocuments` | Field `json_form` (enum `JsonContentForm`) on `GetDocumentRequest` and `BulkGetRequest` | `JSON_CONTENT_FORM_UNSPECIFIED` (unset) and `JSON_CONTENT_FORM_JSON` answer JSON text, `JSON_CONTENT_FORM_XML` the XML form. An unknown value is refused (`InvalidArgument` text in `error`; nothing is read). The `output_format` field is not read |
| Embedded | `PhoenixmlDb.Storage.JsonReadForm` (`Xml`, the default, or `Json`) | `IDocument.GetContentAsync(JsonReadForm, CancellationToken)`, `IDocument.GetContentStreamAsync(JsonReadForm, CancellationToken)` (extension methods in `DocumentReadExtensions`, for documents of `PhoenixmlDb.Storage`'s `DocumentDatabase`; others are `ArgumentException`), and `ContainerReadExtensions.ReadDocumentAsync(name, JsonReadForm, …)` / `ReadContentAsync(name, JsonReadForm, …)`. A document from `DocumentDatabase.GetDocumentByIdAsync` takes the same overloads |

The gRPC client library (`PhoenixmlDb.Client`) answers JSON text and has no form option.

An XML document is answered as stored, whatever form is asked for. `GET …/content` of an XML document
is `application/xml`, also when `Accept` asks only for `application/json`. In the embedded API, the
content type that decides the conversion is the one of the version read, in the same read
transaction. `StoredDocument.ContentSha256` is the hash of the stored form, whichever form `Content`
is in.

**ETags.** Each form of a JSON document has its own ETag. The XML form's ETag is the hash of the
stored form; the JSON form's is that hash followed by `-json`. So an `If-None-Match` with one form's
ETag is never answered `304` for the other form. Both change exactly when the document changes.
`If-Match` on `PUT`, `PUT …/content`, `DELETE` and a restore accepts either; a stale one is `412` with
the current ETag of the same form. An XML document has one ETag. The ETag of `?version=N` follows the
same rule, and the version list's `etag` is the stored form's. Responses name what they vary on:
`Vary: X-Json-Content-Form` on the envelope routes, `Vary: Accept` on `…/content`.

Also:

- A transformation whose source is a stored JSON document sees the stored XML form.
- The `contentLength` of a JSON version in the version list is the size of the stored form.

**Restoring a version.** On the XRX web API, `POST api/containers/{id}/documents/{docId}/versions/{v}/restore`
writes the version in the format the version list gives it. A version kept from a JSON document is
restored as a JSON document: the restore's answer, `GET …/documents/{docId}`, the container's
document list and `GET …/content` (`application/json`) all give `Json`, and the content is the
document's content when the version was kept. An XML version is restored as XML, also over a JSON
document. The version that a restore keeps of the document it replaces is listed in that document's
format. Restoring a JSON version is a JSON write: where the container does not allow JSON
(`AllowJson`), it answers `400` (`VALIDATION_ERROR`, naming `AllowJson`) and changes nothing.

## JSON Validation

### Syntax

Content handled as JSON is parsed with `System.Text.Json`. Malformed JSON throws `System.Text.Json.JsonException` and nothing is written:

```csharp
try
{
    await container.PutDocumentAsync("bad.json", """{"id": 1,""");
}
catch (JsonException ex)
{
    Console.WriteLine(ex.Message);
}
```

### Schema Validation

There is no JSON Schema validation. Validate in your application before calling `PutDocumentAsync` if you need it.

## Indexing JSON

Indexes are declared on `ContainerOptions.Indexes` when the container is created, or added later with `AddIndexAsync` ([Indexing](../indexing.md#adding-and-dropping-indexes)), and apply to the XML representation. See [JSON Indexing](json-indexing.md) for what path patterns can and cannot address in JSON documents.

```csharp
db.EnableIndexing();

var data = await db.CreateContainerAsync("data", opts =>
    opts.Indexes.AddFullTextIndex());   // every element's text
```

## Bulk Import

There are no JSON import helpers. Store many documents with `PutDocumentsAsync`, which commits up to 1,000 documents per LMDB write transaction:

```csharp
// One document per line of an NDJSON file
var inputs = File.ReadLines("data.ndjson")
    .Where(line => line.Length > 0)
    .Select((line, i) => new DocumentInput($"record-{i}.json", line));

int count = await container.PutDocumentsAsync(inputs);
Console.WriteLine($"Imported {count} documents");
```

## JSON Document Metadata

Metadata works exactly as for XML documents:

```csharp
await container.PutDocumentAsync("user.json", json);
await container.SetMetadataAsync("user.json", "source", "api");

// Query by metadata (phx prefix is predeclared)
await foreach (var name in container.QueryAsync(
    "/fn:map[phx:metadata(., 'source') = 'api']/fn:string[@key='name']/string()"))
{
    Console.WriteLine(name);
}
```

## Migration from Other Formats

### From CSV

```csharp
// Convert CSV rows to JSON documents
using var reader = new StreamReader("data.csv");
using var csv = new CsvReader(reader, CultureInfo.InvariantCulture);

int index = 0;
var inputs = new List<DocumentInput>();
foreach (var record in csv.GetRecords<dynamic>())
{
    inputs.Add(new DocumentInput($"row-{index++}.json", JsonSerializer.Serialize(record)));
}

await container.PutDocumentsAsync(inputs);
```

(`CsvReader` is from the third-party CsvHelper library.)

## Best Practices

1. **Consistent naming** — Use a `.json` extension so documents are recognisable in listings
2. **Index deliberately** — Path patterns address element names, not JSON keys; see [JSON Indexing](json-indexing.md)
3. **Validate before storing** — There is no schema validation on write
4. **Batch imports** — Use `PutDocumentsAsync` for large datasets
5. **Convert on the way out** — In the embedded API, use `xml-to-json()` when callers need JSON text; the servers answer with JSON text

## Next Steps

| Queries | Indexing | Performance |
|---------|----------|-------------|
| **[JSON Queries](json-queries.md)**<br>Query patterns for JSON | **[JSON Indexing](json-indexing.md)**<br>Full indexing through XML | **[Performance Tuning](../performance-tuning.md)**<br>Optimization tips |
