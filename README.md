# iyi-knex

[Türkçe](#türkçe) | [English](#english)

---

## Türkçe

[iyi](https://iyi.dev) (`0.22.0+`) programlama dili için [Knex.js](https://knexjs.org/) esinli, hafif, zincirlenebilir ve tip güvenli bir SQL Query Builder paketi (`v0.3.0`).

`iyi-knex`, kendi TCP/protokol veya connection pool katmanını yazmaz; doğrudan [github.com/iyilang/db](https://github.com/iyilang/db) (`v0.6.0`) ortak veritabanı arayüzü üzerinde çalışır.

### Özellikler

- **Kapalı Tipler & Tip Güvenliği:** `iyi 0.22.0+` kurallarına uygun `enum`, `struct` ve `class` mimarisi.
- **Exception Yok (Değer Olarak Hata):** Tüm çalıştırma metotları `ExecResult | DBError` veya `Nil | DBError` döndürür.
- **Çoklu Dialect Desteği:** MySQL, PostgreSQL ve SQLite için otomatik tanımlayıcı kaçışı (identifier quoting) ve parametre yer tutucuları (placeholder).
- **Zincirlenebilir API:** `with`, `with_recursive`, `from_subquery`, `distinct`, `select`, `join`, `inner_join`, `left_join`, `right_join`, `where`, `or_where`, `where_group`, `or_where_group`, `where_in`, `where_in_subquery`, `where_exists`, `where_not_exists`, `where_null`, `where_not_null`, `group_by`, `having`, `or_having`, `order_by`, `limit`, `offset`, `insert`, `insert_many`, `update`, `delete`, `returning`, `raw`.
- **Schema Builder (DDL):** `create_table`, `alter_table`, `rename_table`, `drop_table`, `drop_table_if_exists`.
- **Doğrudan `iyi-db` Entegrasyonu:** `Database`, `Connection` ve `Transaction` üzerinde `exec`, `query`, `first`, `count`, `exists` ve `knex.transaction(conn) { |tx| ... }`.

### Proje Yapısı

```text
iyi-knex/
├── iyi.mod
├── iyi_knex.iyi
├── iyi_knex/
│   ├── dialect.iyi
│   ├── compiled.iyi
│   ├── schema.iyi
│   ├── core.iyi
│   └── builder_test.iyi
├── README.md
├── CHANGELOG.md
├── CONTRIBUTING.md
├── ROADMAP.md
└── LICENSE
```

### Kurulum

Projenize `iyi-knex` ve `iyi-db` paketlerini ekleyin:

```sh
iyi get github.com/fatihgocmen/iyi-knex --as knex
iyi get github.com/iyilang/db --as db
```

`iyi.mod` dosyanızda aşağıdaki bağımlılıklar yer alacaktır:

```text
require github.com/fatihgocmen/iyi-knex v0.3.0 as knex
require github.com/iyilang/db v0.6.0 as db
```

> Veritabanına gerçek bağlantı kurmak için kullandığınız veritabanının `iyi` sürücüsünü de (ör. `github.com/iyilang/pg`, `github.com/iyilang/mysql` veya `github.com/iyilang/sqlite`) projenize eklemeniz gerekir.

### Desteklenen Dialect'ler

| Dialect | Enum Değeri | Tanımlayıcı Kaçışı (Identifier Quoting) | Parametre Yer Tutucu (Placeholder) |
| --- | --- | --- | --- |
| **MySQL** | `Dialect::MySQL` | Backtick (`` `users` ``, `` `users`.`id` ``) | `?` |
| **PostgreSQL** | `Dialect::PostgreSQL` | Çift tırnak (`"users"`, `"users"."id"`) | `$1`, `$2`, `$3`, ... |
| **SQLite** | `Dialect::SQLite` | Çift tırnak (`"users"`, `"users"."id"`) | `?` |

### Kullanım

#### 1. `to_sql()` ile SQL Derleme

Veritabanı bağlantısı olmadan SQL metnini ve sıralı parametre dizisini (`CompiledQuery`) üretebilirsiniz:

```iyi
module app

import db/db/value::{DBValue}
import knex/iyi_knex/dialect::{Dialect}
import knex/iyi_knex/core::{Knex}

pg = Knex.new(Dialect::PostgreSQL)

compiled = pg
  .table("users")
  .select(["id", "email"])
  .where("status", "=", "active")
  .where_in("role", ["admin", "editor"])
  .where_null("deleted_at")
  .order_by("created_at", "DESC")
  .limit(10)
  .offset(20)
  .to_sql

puts compiled.sql
# => SELECT "id", "email" FROM "users" WHERE "status" = $1 AND "role" IN ($2, $3) AND "deleted_at" IS NULL ORDER BY "created_at" DESC LIMIT 10 OFFSET 20

puts compiled.params
# => ["active", "admin", "editor"]
```

Kök giriş noktası (`iyi_knex.iyi`) üzerinden de `create(dialect)` kısayolunu kullanabilirsiniz:

```iyi
import knex::{create}
import knex/iyi_knex/dialect::{Dialect}

pg = create(Dialect::PostgreSQL)
```

#### 2. `iyi-db` ile Çalıştırma (`exec` ve `query`)

```iyi
module app

import db
import db/db/core::{Database, ResultSet}
import db/db/errors::{DBError}
import db/db/value::{DBValue}
import sqlite3/sqlite3 # veya pg/pg, mysql/mysql sürücüsü
import knex/iyi_knex/dialect::{Dialect}
import knex/iyi_knex/core::{Knex}

def run_app : Nil | DBError
  knex = Knex.new(Dialect::SQLite)

  Db.open("sqlite3:./app.db") do |conn|
    # INSERT
    insert_data = [
      {"name", "Ada Lovelace".as(DBValue)},
      {"age", 36.as(DBValue)},
    ]
    res = knex.table("users").insert(insert_data).exec(conn)!
    puts "Eklenen satır sayısı: #{res.rows_affected}"

    # UPDATE
    update_data = [{"age", 37.as(DBValue)}]
    knex
      .table("users")
      .update(update_data)
      .where("name", "=", "Ada Lovelace")
      .exec(conn)!

    # SELECT + query
    knex
      .from("users")
      .select(["id", "name", "age"])
      .where("age", ">=", 18)
      .order_by("id", "ASC")
      .query(conn) do |rs|
        rs.each do
          id = rs.read(Int64)!
          name = rs.read(String)!
          age = rs.read(Int32)!
          puts "#{id}: #{name} (#{age})"
        end!
      end!

    # DELETE
    knex.table("users").delete.where("age", "<", 18).exec(conn)!

    # RAW
    knex.raw("PRAGMA integrity_check").query(conn) do |rs|
      rs.each do
        puts rs.read(String)!
      end!
    end!

    nil
  end
end

case run_app
in Nil
  puts "Tamamlandı."
in DBError
  puts "Veritabanı hatası: #{it.message}"
end
```

### v0.3.0 API Özeti

- **Kök Modül (`iyi_knex.iyi`):** `import knex` (`pub import` ile `iyi_knex/dialect`, `iyi_knex/compiled`, `iyi_knex/schema`, `iyi_knex/core`), `VERSION`, `create(dialect)`
- **Giriş:** `Knex.new(dialect)`, `knex.table(name)`, `knex.from(name)`, `knex.from_subquery(sub, alias)`, `knex.raw(sql, params)`, `knex.schema`, `knex.transaction(conn) { |tx| ... }`
- **CTE, Join & Gruplama:** `with(name, sub)`, `with_recursive(name, sub)`, `distinct()`, `select(cols)`, `join`, `inner_join`, `left_join`, `right_join`, `group_by(col_or_cols)`, `having`, `or_having`
- **Filtreleme & Alt Sorgular:** `where`, `or_where`, `where_group { |g| ... }`, `or_where_group { |g| ... }`, `where_in`, `where_in_subquery`, `where_exists`, `where_not_exists`, `where_null`, `where_not_null`, `order_by`, `limit`, `offset`
- **Yazma:** `insert(data)`, `insert_many(rows)`, `update(data)`, `delete()`, `returning(cols)` (PostgreSQL & SQLite)
- **Schema Builder (`iyi_knex/schema.iyi`):** `create_table`, `alter_table` (`add` / `rename_column` / `drop_column`), `rename_table`, `drop_table`, `drop_table_if_exists`, `to_sql()`, `exec(target)`
- **Derleme & Çalıştırma (`Executor = Database | Connection | Transaction`):** `to_sql()`, `to_count_sql(col = "*")`, `to_exists_sql()`, `exec(target)`, `query(target, &block)`, `first(target, &block)`, `count(target, col = "*")`, `exists(target)`

### Testleri Çalıştırma

SQL derleme birim testleri veritabanı bağlantısı gerektirmez ve MySQL, PostgreSQL ile SQLite için ayrı ayrı çalışır:

```sh
iyi test
```

---

## English

A lightweight, chainable, type-safe SQL Query Builder for the [iyi](https://iyi.dev) (`0.22.0+`) programming language inspired by [Knex.js](https://knexjs.org/) (`v0.3.0`).

`iyi-knex` does not implement its own TCP/protocol layer or connection pool; it builds directly on top of the [github.com/iyilang/db](https://github.com/iyilang/db) (`v0.6.0`) common database interface.

### Features

- **Closed Types & Type Safety:** Built with `enum`, `struct`, and `class` following `iyi 0.22.0+` rules.
- **No Exceptions (Errors as Values):** All execution methods return `ExecResult | DBError` or `Nil | DBError`.
- **Multi-Dialect Support:** Automatic identifier quoting and parameter placeholders for MySQL, PostgreSQL, and SQLite.
- **Chainable API:** `with`, `with_recursive`, `from_subquery`, `distinct`, `select`, `join`, `inner_join`, `left_join`, `right_join`, `where`, `or_where`, `where_group`, `or_where_group`, `where_in`, `where_in_subquery`, `where_exists`, `where_not_exists`, `where_null`, `where_not_null`, `group_by`, `having`, `or_having`, `order_by`, `limit`, `offset`, `insert`, `insert_many`, `update`, `delete`, `returning`, `raw`.
- **Schema Builder (DDL):** `create_table`, `alter_table`, `rename_table`, `drop_table`, `drop_table_if_exists`.
- **Direct `iyi-db` Integration:** Execute across `Database`, `Connection`, and `Transaction` via `exec`, `query`, `first`, `count`, `exists`, and `knex.transaction(conn) { |tx| ... }`.

### Project Structure

```text
iyi-knex/
├── iyi.mod
├── iyi_knex.iyi
├── iyi_knex/
│   ├── dialect.iyi
│   ├── compiled.iyi
│   ├── schema.iyi
│   ├── core.iyi
│   └── builder_test.iyi
├── README.md
├── CHANGELOG.md
├── CONTRIBUTING.md
├── ROADMAP.md
└── LICENSE
```

### Installation

Add `iyi-knex` and `iyi-db` to your project:

```sh
iyi get github.com/fatihgocmen/iyi-knex --as knex
iyi get github.com/iyilang/db --as db
```

Your `iyi.mod` will contain:

```text
require github.com/fatihgocmen/iyi-knex v0.3.0 as knex
require github.com/iyilang/db v0.6.0 as db
```

> To connect to a real database, also install the appropriate `iyi` driver (e.g., `github.com/iyilang/pg`, `github.com/iyilang/mysql`, or `github.com/iyilang/sqlite`).

### Supported Dialects

| Dialect | Enum Variant | Identifier Quoting | Parameter Placeholders |
| --- | --- | --- | --- |
| **MySQL** | `Dialect::MySQL` | Backticks (`` `users` ``, `` `users`.`id` ``) | `?` |
| **PostgreSQL** | `Dialect::PostgreSQL` | Double quotes (`"users"`, `"users"."id"`) | `$1`, `$2`, `$3`, ... |
| **SQLite** | `Dialect::SQLite` | Double quotes (`"users"`, `"users"."id"`) | `?` |

### Usage

#### 1. Compiling SQL with `to_sql()`

Compile SQL text and ordered bound parameters (`CompiledQuery`) without a database connection:

```iyi
module app

import db/db/value::{DBValue}
import knex/iyi_knex/dialect::{Dialect}
import knex/iyi_knex/core::{Knex}

pg = Knex.new(Dialect::PostgreSQL)

compiled = pg
  .table("users")
  .select(["id", "email"])
  .where("status", "=", "active")
  .where_in("role", ["admin", "editor"])
  .where_null("deleted_at")
  .order_by("created_at", "DESC")
  .limit(10)
  .offset(20)
  .to_sql

puts compiled.sql
# => SELECT "id", "email" FROM "users" WHERE "status" = $1 AND "role" IN ($2, $3) AND "deleted_at" IS NULL ORDER BY "created_at" DESC LIMIT 10 OFFSET 20

puts compiled.params
# => ["active", "admin", "editor"]
```

You can also use the `create(dialect)` shortcut from the root module (`iyi_knex.iyi`):

```iyi
import knex::{create}
import knex/iyi_knex/dialect::{Dialect}

pg = create(Dialect::PostgreSQL)
```

#### 2. Executing with `iyi-db` (`exec` & `query`)

```iyi
module app

import db
import db/db/core::{Database, ResultSet}
import db/db/errors::{DBError}
import db/db/value::{DBValue}
import sqlite3/sqlite3 # or pg/pg, mysql/mysql driver
import knex/iyi_knex/dialect::{Dialect}
import knex/iyi_knex/core::{Knex}

def run_app : Nil | DBError
  knex = Knex.new(Dialect::SQLite)

  Db.open("sqlite3:./app.db") do |conn|
    # INSERT
    insert_data = [
      {"name", "Ada Lovelace".as(DBValue)},
      {"age", 36.as(DBValue)},
    ]
    res = knex.table("users").insert(insert_data).exec(conn)!
    puts "Rows affected: #{res.rows_affected}"

    # UPDATE
    update_data = [{"age", 37.as(DBValue)}]
    knex
      .table("users")
      .update(update_data)
      .where("name", "=", "Ada Lovelace")
      .exec(conn)!

    # SELECT + query
    knex
      .from("users")
      .select(["id", "name", "age"])
      .where("age", ">=", 18)
      .order_by("id", "ASC")
      .query(conn) do |rs|
        rs.each do
          id = rs.read(Int64)!
          name = rs.read(String)!
          age = rs.read(Int32)!
          puts "#{id}: #{name} (#{age})"
        end!
      end!

    # DELETE
    knex.table("users").delete.where("age", "<", 18).exec(conn)!

    # RAW
    knex.raw("PRAGMA integrity_check").query(conn) do |rs|
      rs.each do
        puts rs.read(String)!
      end!
    end!

    nil
  end
end

case run_app
in Nil
  puts "Done."
in DBError
  puts "Database error: #{it.message}"
end
```

### v0.3.0 API Summary

- **Root Module (`iyi_knex.iyi`):** `import knex` (`pub import` for `iyi_knex/dialect`, `iyi_knex/compiled`, `iyi_knex/schema`, `iyi_knex/core`), `VERSION`, `create(dialect)`
- **Entry:** `Knex.new(dialect)`, `knex.table(name)`, `knex.from(name)`, `knex.from_subquery(sub, alias)`, `knex.raw(sql, params)`, `knex.schema`, `knex.transaction(conn) { |tx| ... }`
- **CTEs, Joins & Grouping:** `with(name, sub)`, `with_recursive(name, sub)`, `distinct()`, `select(cols)`, `join`, `inner_join`, `left_join`, `right_join`, `group_by(col_or_cols)`, `having`, `or_having`
- **Filtering & Subqueries:** `where`, `or_where`, `where_group { |g| ... }`, `or_where_group { |g| ... }`, `where_in`, `where_in_subquery`, `where_exists`, `where_not_exists`, `where_null`, `where_not_null`, `order_by`, `limit`, `offset`
- **Write Operations:** `insert(data)`, `insert_many(rows)`, `update(data)`, `delete()`, `returning(cols)` (PostgreSQL & SQLite)
- **Schema Builder (`iyi_knex/schema.iyi`):** `create_table`, `alter_table` (`add` / `rename_column` / `drop_column`), `rename_table`, `drop_table`, `drop_table_if_exists`, `to_sql()`, `exec(target)`
- **Compilation & Execution (`Executor = Database | Connection | Transaction`):** `to_sql()`, `to_count_sql(col = "*")`, `to_exists_sql()`, `exec(target)`, `query(target, &block)`, `first(target, &block)`, `count(target, col = "*")`, `exists(target)`

### Running Tests

SQL compilation unit tests require no database connection and run across MySQL, PostgreSQL, and SQLite:

```sh
iyi test
```

### Documentation / Dokümantasyon

- [CHANGELOG.md](CHANGELOG.md) — Release history / Sürüm geçmişi
- [CONTRIBUTING.md](CONTRIBUTING.md) — Contributing guide / Katkı rehberi
- [ROADMAP.md](ROADMAP.md) — Roadmap / Yol haritası
- [LICENSE](LICENSE) — MIT License / MIT Lisansı
