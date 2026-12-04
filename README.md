# @tabnas/xml

<!-- tabnas-badges -->
[![npm](https://tabnas.github.io/status/badges/xml-npm.svg)](https://www.npmjs.com/package/@tabnas/xml)
[![CI](https://github.com/tabnas/xml/actions/workflows/ci.yml/badge.svg)](https://github.com/tabnas/xml/actions/workflows/ci.yml)
[![go](https://tabnas.github.io/status/badges/xml-go.svg)](https://pkg.go.dev/github.com/tabnas/xml/go)
[![crates.io](https://tabnas.github.io/status/badges/xml-crate.svg)](https://crates.io/crates/tabnas-xml)
[![tabnas standard](https://tabnas.github.io/status/badges/xml-standard.svg)](https://tabnas.github.io/status/)
<!-- /tabnas-badges -->

A grammar plugin for the [tabnas](https://github.com/tabnas/parser) parser
engine that parses XML text into a tree of elements: attributes, mixed
content, namespaces, entities, CDATA, comments, PIs, and DOCTYPE. The
same parser ships in three languages: a TypeScript/JavaScript package
on npm, a Go module, and a Rust crate.

Docs, guides, the error reference and the playground: **[tabnas.dev](https://tabnas.dev)**.

| Language   | Package                                  | Source                     |
| ---------- | ---------------------------------------- | -------------------------- |
| TypeScript | [`@tabnas/xml`](ts/)                     | [`ts/src/xml.ts`](ts/src/xml.ts) |
| Go         | [`github.com/tabnas/xml/go`](go/)        | [`go/xml.go`](go/xml.go)   |
| Rust       | [`tabnas-xml`](rs/)                      | [`rs/src/lib.rs`](rs/src/lib.rs) |

## Install

```sh
# TypeScript / JavaScript
npm install @tabnas/parser @tabnas/xml

# Go
go get github.com/tabnas/xml/go

# Rust (see rs/README.md)
cargo add tabnas-xml tabnas-parser
```

## Example

**TypeScript**

```js
const { Tabnas } = require('@tabnas/parser')
const { Xml } = require('@tabnas/xml')

const xml = new Tabnas().use(Xml)

xml.parse('<greeting lang="en">Hi <b>world</b></greeting>')
// => {
//   name: 'greeting', localName: 'greeting',
//   attributes: { lang: 'en' },
//   children: ['Hi ', { name: 'b', localName: 'b', attributes: {}, children: ['world'] }],
// }
```

**Go**

```go
import (
	tabnas "github.com/tabnas/parser/go"
	tabnasxml "github.com/tabnas/xml/go"
)

j := tabnas.Make()
j.UseDefaults(tabnasxml.Xml, tabnasxml.Defaults)
result, _ := j.Parse(`<greeting lang="en">Hi <b>world</b></greeting>`)
```

**Reading from a reader.** `make()` in TypeScript, `Make()` in Go and
`make()` in Rust build the same parser and declare the engine's window
option, so the engine's `parseReader`, `ParseReader` and `parse_reader`
hold a document read from a reader a window at a time, some 64 KiB past
the cursor, rather than whole. The value and the errors are those of a
parse of the same text. The [TypeScript](ts/doc/reference.md#reading-from-a-reader)
and [Go](go/doc/reference.md#reading-from-a-reader) references and
[`rs/README.md`](rs/README.md) have the details.

## Documentation

Each language guide follows the [Diátaxis](https://diataxis.fr)
framework: a tutorial, how-to recipes, a complete reference, and an
explanation of how it works.

| | TypeScript | Go |
| --- | --- | --- |
| Learn | [tutorial](ts/doc/tutorial.md) | [tutorial](go/doc/tutorial.md) |
| Do | [guide](ts/doc/guide.md) | [guide](go/doc/guide.md) |
| Look up | [reference](ts/doc/reference.md) | [reference](go/doc/reference.md) |
| Understand | [concepts](ts/doc/concepts.md) | [concepts](go/doc/concepts.md) |

The repository layout:

| Path | Description |
|---|---|
| [`ts/`](ts/) | TypeScript / JavaScript implementation. |
| [`go/`](go/) | Go port. |
| [`rs/`](rs/) | Rust port. |
| [`test/spec/`](test/spec/) | Shared conformance fixtures, run by all three runtimes. |

## Grammar diagram

The installed grammar as a railroad/syntax diagram, generated from the
live grammar with
[`@tabnas/railroad`](https://github.com/tabnas/railroad):

![xml grammar railroad diagram](ts/doc/grammar.svg)

An ASCII version is in [`ts/doc/grammar.txt`](ts/doc/grammar.txt).

The grammar is defined once in the top-level
[`xml-grammar.jsonic`](xml-grammar.jsonic).
[`ts/embed-grammar.js`](ts/embed-grammar.js) reads it with jsonic at
build time and writes it into [`ts/src/xml.ts`](ts/src/xml.ts) as JSON,
so no runtime needs jsonic to read it; [`go/xml.go`](go/xml.go) mirrors
the same rules, and [`rs/src/lib.rs`](rs/src/lib.rs) carries the same
JSON, checked against the file by the Rust suite. Run
`cd ts && npm run embed` after editing the grammar to re-embed it (the
TypeScript suite fails while the embedded copy is stale).

## License

MIT. Copyright (c) Richard Rodger and other contributors.
