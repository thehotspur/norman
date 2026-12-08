# Using Norman

Norman maps ordinary Pooka classes to tables. A **schema** describes one
table: its key, its typed columns and how to build a record from a row. It
needs no connection, so it can be shared, tested and inspected. An
adapter binds it to a connection as a **repository**: `sqlite.table(db,
schema)` for SQLite, `sql.table(driver, schema)` for PostgreSQL and MySQL.
The README has a complete program.

## Repositories

A repository returns a saved record from `insert` and an optional record from
`find` and `find_by`. Updates and deletes return `Ok(Nil)` when the statement
succeeds, including when the key matched no rows. Adapter errors are preserved.
Use `repository.dynamic()` for filters that need runtime column names.
PostgreSQL and MySQL also support portable schemas with database-generated keys. MySQL generated keys use integer columns.

The legacy SQLite constructor is available as `sqlite.mapped_table`, and
`sqlite.model` continues to support positional mappings and explicit ordering.

## Queries

`repository.query()` starts an immutable selection; nothing runs until
`all`, `first` or `count`. Typed column descriptors build its parts, so a
filter on a text column takes text:

- `where(title().eq("Emma"))`, `gte`, `in_list`, and `contains` on text
  columns, which matches a literal substring;
- `order_by(title().asc())` or `desc()`, once per sort column;
- `limit` and `offset`, for pages.

Every filter must hold. Column names are quoted and every value is bound as
a parameter.

## Changesets

Use `norman.changeset(draft)` for a new record, or
`norman.changes(original, draft)` when editing. Chain typed validators such as
`.require(title(), "Enter a title")`, then use `repository.insert_changes`
or `repository.update_changes`. Invalid changes return their field errors
before calling the adapter. Database failures retain the adapter's error.

## Associations

Build a typed association from the source field and target repository, then
call `query.preload(association).all()`. The result pairs each source record
with its loaded data. A second preload nests the two loaded values in a pair.
Belongs-to and has-one associations return an option. Collection associations
return a list. A many-to-many preload uses one query for the join records and
one for the targets. Empty source results skip the association queries.

Use `norman.belongs_to_optional` with an optional foreign-key field. A NULL
key yields `None` and is omitted from the batch query. Declare relationships
with `schema.with_relationship(...)` when tools need to inspect their
cardinality and column names without a database connection.

## Projections

Use `query.project(title()).all()` to return a list of titles, or
`query.project_pair(id(), title()).all()` to return pairs. The adapter sends
only the projected columns to the database and decodes each one through its
typed descriptor. Filters, ordering, limits, and offsets still apply.

Chain `.distinct()` on a projection to remove duplicate values in SQL before
applying the limit or offset. Distinct results default to the projected
columns in ascending order. If you specify an order, each sort column must
also be projected.

## Aggregates

Call `query.count_by(column)` for one count per distinct column value.
Use `query.count_by_pair(first, second)` for a count per pair.
Nullable columns include a group for NULL when present. Use
`query.average(integer_column)` or `query.average_real(real_column)` for an
optional floating-point average. Use `query.minimum(integer_column)` and `query.maximum(integer_column)` for
optional integer bounds. The database aggregates the filtered page, so
limits and offsets apply to the source rows before grouping or calculating
the bounds.

Besides those, a selection has `sum`, `sum_real`, `count_distinct`, and
`lowest` and `highest` for a column of any type. The `_by` forms
(`sum_by`, `sum_real_by`, `average_by`, `average_real_by`, `lowest_by` and
`highest_by`) give one typed result per value of a group column. A nullable group
column puts the NULL group first. Here, pages per author:

```pooka
module main

import norman
import norman/sqlite
import sqliter
import sqliter/value

class Author(id: Int, name: String)

class Book(id: Int, author: Int, pages: Int)

author_id() -> norman.Column(Author, Int) {
  norman.integer_column("id", fn(author: Author) { author.id })
}

author() -> norman.Column(Book, Int) {
  norman.integer_column("author_id", fn(book: Book) { book.author })
}

pages() -> norman.Column(Book, Int) {
  norman.integer_column("pages", fn(book: Book) { book.pages })
}

authors_schema() -> norman.Schema(Author, Int) {
  let id = norman.integer_key("id", fn(author: Author) { author.id }).generated()
  let name = norman.text_column("name", fn(author: Author) { author.name })
  norman.schema("authors", id, [name.field()], fn(row) {
    Ok(Author(id.column.read(row)?, name.read(row)?))
  })
}

books_schema() -> norman.Schema(Book, Int) {
  let id = norman.integer_key("id", fn(book: Book) { book.id }).generated()
  norman.schema("books", id, [author().field(), pages().field()], fn(row) {
    Ok(Book(id.column.read(row)?, author().read(row)?, pages().read(row)?))
  })
}

main() {
  let outcome = sqliter.with_connection(sqliter.Memory(), sqliter.defaults(), fn(db) {
    let _ = sqliter.execute(db, "CREATE TABLE authors (id INTEGER PRIMARY KEY, name TEXT NOT NULL)", value.none())?
    let _ = sqliter.execute(db, "CREATE TABLE books (id INTEGER PRIMARY KEY, author_id INTEGER NOT NULL, pages INTEGER NOT NULL)", value.none())?
    let authors = sqlite.table(db, authors_schema())
    let books = sqlite.table(db, books_schema())
    let _ = authors.insert(Author(0, "Eliot"))?
    let _ = authors.insert(Author(0, "Austen"))?
    let _ = books.insert(Book(0, 1, 723))?
    let _ = books.insert(Book(0, 2, 474))?
    let _ = books.insert(Book(0, 2, 245))?
    books.query().sum_by(author(), pages())
  })
  assert outcome == Ok([#(1, 723), #(2, 719)])
}
```

## Subqueries

Build a single-column query with `selection.subquery(column)`. Pass it to
`selection.where_in_subquery(outer_column, inner_query)`; the outer and inner
column types must agree. Filters and pagination on the inner selection
stay in SQL. Both tables must be accessible through the outer repository's
connection, which executes the entire statement. Membership follows SQL's
usual NULL semantics. Use `where_scalar(column, operator, inner_query)` to
compare against the first value in the inner query's order.

`where_exists(column, related)` and `where_not_exists` keep rows that have,
or lack, a related row: authors with a book over 400 pages, or authors with
no books at all. The related selection keeps its own filters; its order and
page are ignored. Both tables may be the same table. Here, authors with a
book of 700 pages or more:

```pooka
module main

import norman
import norman/sqlite
import sqliter
import sqliter/value

class Author(id: Int, name: String)

class Book(id: Int, author: Int, pages: Int)

author_id() -> norman.Column(Author, Int) {
  norman.integer_column("id", fn(author: Author) { author.id })
}

author() -> norman.Column(Book, Int) {
  norman.integer_column("author_id", fn(book: Book) { book.author })
}

pages() -> norman.Column(Book, Int) {
  norman.integer_column("pages", fn(book: Book) { book.pages })
}

authors_schema() -> norman.Schema(Author, Int) {
  let id = norman.integer_key("id", fn(author: Author) { author.id }).generated()
  let name = norman.text_column("name", fn(author: Author) { author.name })
  norman.schema("authors", id, [name.field()], fn(row) {
    Ok(Author(id.column.read(row)?, name.read(row)?))
  })
}

books_schema() -> norman.Schema(Book, Int) {
  let id = norman.integer_key("id", fn(book: Book) { book.id }).generated()
  norman.schema("books", id, [author().field(), pages().field()], fn(row) {
    Ok(Book(id.column.read(row)?, author().read(row)?, pages().read(row)?))
  })
}

main() {
  let outcome = sqliter.with_connection(sqliter.Memory(), sqliter.defaults(), fn(db) {
    let _ = sqliter.execute(db, "CREATE TABLE authors (id INTEGER PRIMARY KEY, name TEXT NOT NULL)", value.none())?
    let _ = sqliter.execute(db, "CREATE TABLE books (id INTEGER PRIMARY KEY, author_id INTEGER NOT NULL, pages INTEGER NOT NULL)", value.none())?
    let authors = sqlite.table(db, authors_schema())
    let books = sqlite.table(db, books_schema())
    let _ = authors.insert(Author(0, "Eliot"))?
    let _ = authors.insert(Author(0, "Austen"))?
    let _ = books.insert(Book(0, 1, 723))?
    let _ = books.insert(Book(0, 2, 474))?
    let _ = books.insert(Book(0, 2, 245))?
    let long = books.query().where(pages().gte(700)).subquery(author())
    authors.query().where_exists(author_id(), long).all()
  })
  assert outcome == Ok([Author(1, "Eliot")])
}
```

## Joins and scoped writes

Use a typed `join_on(key, value)` input with `inner_join` or `left_join`.
Each input applies its own filters and page before joining. The outer
repository executes the join, and the result is ordered by the join keys.
A missing right row produces `None`, and a matched row with a nullable
projection can produce `Some(None)`.

Use `repository.patch(id, [title().set("Emma")])` to update selected
fields on one record. `query.update_all(...)` and `query.delete_all()`
require a filter and reject pagination. A successful write returns
`Ok(Nil)` even when no rows matched.

## Large selections

`each_batch(size, visit)` walks every matching record in key order, `size`
at a time, with one query per batch that starts after the last key seen,
so a table of any size is read without holding it all. `visit` gets each
batch and can stop the walk by returning an error. The selection must not
set its own order, limit or offset. The result is how many records were
visited.

## Inserting many, and upserts

`repository.insert_many(records)` sends one parameterized INSERT on SQLite,
PostgreSQL, and MySQL. Explicit-key schemas keep their supplied keys.
Generated-key schemas let the database assign the keys. Use `insert` when you
need a returned record.

An empty batch succeeds without a query. Norman refuses batches above 999
bound values and accepts one row per call for generated-key schemas that
contain only the key. Use transactional tables in MySQL if the batch must
roll back on a constraint failure.

`repository.upsert(record)` inserts a record, or replaces every field of
the row with the same key, in one statement, and returns the stored
record. SQLite and PostgreSQL use `ON CONFLICT` on the key. On MySQL a
clash with any unique key, not only the primary one, updates that row.

## Transactions and timing

Use the adapter's `transaction` callback and bind repositories inside the
callback. SQLite supplies a reserved session. The PostgreSQL and MySQL
adapters supply a driver on the transaction connection.

Use `repository.observed(report)` to receive start, stop and failure timing
events for repository operations and typed query execution. Events carry
the table, operation, and elapsed time. Hotspur can forward them to a Tattle
bus with `hotspur/telemetry.database(bus)`.

Use `repository.update_matched(record)` when the caller needs to tell a
missing primary key from a successful update. SQLite, PostgreSQL, and MySQL
return `Ok(True)` for a matched record, including when its values are
unchanged, and `Ok(False)` for a missing key. Use `update(record)` when the
caller only needs the statement result.

## Errors

Use the adapter's `database_failure` function to classify a database error.
The resulting `norman/error.Failure` has a portable `kind` and keeps the
original error in `source`. Existing repository results retain their adapter
error type.

Use an adapter's `observed_transaction` when you need timing that includes
commit or rollback. The observer sees the operation, outcome, and elapsed time.

SQLite supports `transaction_isolated` with `Default` or `Serializable`.
Use the transaction handle it supplies with `sqlite.savepoint` to isolate a
nested callback. Returning an error from the nested callback rolls back the
savepoint while the outer transaction can continue.

## Dynamic and positional models

`repository.dynamic()` takes column names at run time, for admin screens
and reports. The original SQLite constructors remain: `sqlite.model` and
`sqlite.mapped_table` map a table positionally with explicit ordering, and
the module-level `norman.query()` pipeline works with them:

`norman.query()` starts a query for every row. Pipe it through:

- `where` with an operator (`Equal`, `NotEqual`, `Less`, `LessOrEqual`,
  `Greater`, `GreaterOrEqual` or `Like`), or the `equals` shortcut;
- `one_of` for a list of values, where an empty list matches nothing;
- `order_by`, called once per sort column;
- `limit` and `offset`, for pages.

Then pass it to `select`, `first` or `count`. Every condition must hold.
Comparing with `norman.Null()` means `IS NULL` for `Equal` and `IS NOT NULL`
for `NotEqual`. Values are Norman's own (`Integer`, `Real`, `Text`,
`Boolean`, `Null`), so a query means the same to every adapter. The SQLite
adapter quotes column names as identifiers and binds every value as a
parameter.

## Writing an adapter

An adapter implements the `norman.Model` interface for its database
client: the operations above, plus `key`, `key_column` and `key_value`,
which let the relation helpers build their queries.

`norman/conformance` holds the checks every adapter must pass: typed
CRUD, NULL values, generated keys, transactions, queries and relations. An
adapter's tests build an `Author` model and a `Book` model over fresh
tables, and pass them in a `Harness` along with a way to run work in a
transaction. The SQLite adapter's harness in `test/conformance.spec.pooka`
is the pattern to follow.
