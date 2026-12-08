# Norman

[![Package Version](https://img.shields.io/hexpm/v/norman?style=for-the-badge&color=75618E)](https://hex.pm/packages/norman)
[![Hex Docs](https://img.shields.io/website?url=https%3A%2F%2Fnorman.hexdocs.pm%2F&style=for-the-badge&label=hex&up_message=docs&up_color=FF891F&down_message=not%20found&down_color=lightgrey)](https://norman.hexdocs.pm/)
[![Tests](https://img.shields.io/github/actions/workflow/status/thehotspur/norman/test.yml?branch=main&style=for-the-badge&label=tests)](https://github.com/thehotspur/norman/actions/workflows/test.yml)

Typed relational models for Pooka: CRUD, queries and relations over a
database adapter. SQLite is built in through Sqliter.

## Installation

```sh
pooka add norman
pooka add sqliter
```

## Example

A schema describes an ordinary Pooka class independently of a connection.
Each typed descriptor supplies the column name, its value type, and its codec.

```pooka
module main

import norman
import norman/sqlite
import sqliter
import sqliter/value

class Book(id: Int, title: String)

title() -> norman.TextColumn(Book) {
  norman.text_column("title", fn(book: Book) { book.title })
}

schema() -> norman.Schema(Book, Int) {
  let id = norman.integer_key("id", fn(book: Book) { book.id }).generated()
  norman.schema("books", id, [title().field()], fn(row) {
    let id = id.column.read(row)?
    let title = title().read(row)?
    Ok(Book(id, title))
  })
}

main() {
  let outcome = sqliter.with_connection(sqliter.Memory(), sqliter.defaults(), fn(db) {
    let _ = sqliter.execute(
      db,
      "CREATE TABLE books (id INTEGER PRIMARY KEY, title TEXT NOT NULL)",
      value.none()
    )?
    let books = sqlite.table(db, schema())
    let _ = books.insert(Book(0, "Middlemarch"))?
    books.query().where(title().contains("march")).order_by(title().asc()).all()
  })
  assert outcome == Ok([Book(1, "Middlemarch")])
}
```

`norman/sqlite` is built in. PostgreSQL and MySQL adapters build on
`norman/sql`. The [guide](docs/guide.md) covers queries, changesets,
relations, aggregates, batches, upserts, transactions and writing an
adapter.

## Licence

Licensed under the [Apache License, Version 2.0](LICENSE).
