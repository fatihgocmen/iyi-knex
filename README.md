# iyi-knex

[iyi](https://iyi.dev) (`0.22.0+`) programlama dili için [Knex.js](https://knexjs.org/) esinli, hafif, zincirlenebilir ve tip güvenli bir SQL Query Builder paketi (`v0.1.0`).

`iyi-knex`, kendi TCP/protokol veya connection pool katmanını yazmaz; doğrudan [github.com/iyilang/db](https://github.com/iyilang/db) (`v0.6.0`) ortak veritabanı arayüzü üzerinde çalışır.

## Özellikler

- **Kapalı Tipler & Tip Güvenliği:** `iyi 0.22.0+` kurallarına uygun `enum`, `struct` ve `class` mimarisi.
- **Exception Yok (Değer Olarak Hata):** Tüm çalıştırma metotları `ExecResult | DBError` veya `Nil | DBError` döndürür.
- **Çoklu Dialect Desteği:** MySQL, PostgreSQL ve SQLite için otomatik tanımlayıcı kaçışı (identifier quoting) ve parametre yer tutucuları (placeholder).
- **Zincirlenebilir API:** `select`, `where`, `or_where`, `where_in`, `where_null`, `where_not_null`, `order_by`, `limit`, `offset`, `insert`, `update`, `delete`, `raw`.
- **Doğrudan `iyi-db` Entegrasyonu:** `to_sql()` ile derlenen sorguları `exec(conn)` ve `query(conn) { |rs| ... }` ile doğrudan çalıştırma.

## Kurulum

Projenize `iyi-knex` ve `iyi-db` paketlerini ekleyin:

```sh
iyi get github.com/fatihgocmen/iyi-knex --as knex
iyi get github.com/iyilang/db --as db
```

`iyi.mod` dosyanızda aşağıdaki bağımlılıklar yer alacaktır:

```text
require github.com/fatihgocmen/iyi-knex v0.1.0 as knex
require github.com/iyilang/db v0.6.0 as db
```

> Veritabanına gerçek bağlantı kurmak için kullandığınız veritabanının `iyi` sürücüsünü de (ör. `github.com/iyilang/pg`, `github.com/iyilang/mysql` veya `github.com/iyilang/sqlite`) projenize eklemeniz gerekir.

## Desteklenen Dialect'ler

| Dialect | Enum Değeri | Tanımlayıcı Kaçışı (Identifier Quoting) | Parametre Yer Tutucu (Placeholder) |
| --- | --- | --- | --- |
| **MySQL** | `Dialect::MySQL` | Backtick (`` `users` ``, `` `users`.`id` ``) | `?` |
| **PostgreSQL** | `Dialect::PostgreSQL` | Çift tırnak (`"users"`, `"users"."id"`) | `$1`, `$2`, `$3`, ... |
| **SQLite** | `Dialect::SQLite` | Çift tırnak (`"users"`, `"users"."id"`) | `?` |

## Kullanım

### 1. `to_sql()` ile SQL Derleme

Veritabanı bağlantısı olmadan SQL metnini ve sıralı parametre dizisini (`CompiledQuery`) üretebilirsiniz:

```iyi
module app

import db/db/value::{DBValue}
import knex/knex/dialect::{Dialect}
import knex/knex/core::{Knex}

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

### 2. `iyi-db` ile Çalıştırma (`exec` ve `query`)

```iyi
module app

import db
import db/db/core::{Database, ResultSet}
import db/db/errors::{DBError}
import db/db/value::{DBValue}
import sqlite3/sqlite3 # veya pg/pg, mysql/mysql sürücüsü
import knex/knex/dialect::{Dialect}
import knex/knex/core::{Knex}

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

## v0.1.0 API Özeti

- **Giriş:** `Knex.new(dialect)`, `knex.table(name)`, `knex.from(name)`, `knex.raw(sql, params)`
- **Seçim & Filtreleme:** `select(cols)`, `where(col, op, val)`, `or_where(col, op, val)`, `where_in(col, values)`, `where_null(col)`, `where_not_null(col)`, `order_by(col, direction = "ASC")`, `limit(count)`, `offset(count)`
- **Yazma:** `insert(data)`, `update(data)`, `delete()` (`data : Array(Tuple(String, DBValue))`)
- **Ham Sorgu:** `raw(sql, params)`
- **Derleme & Çalıştırma:** `to_sql() -> CompiledQuery`, `exec(conn : Database) -> ExecResult | DBError`, `query(conn : Database, &block) -> Nil | DBError`

## Testleri Çalıştırma

SQL derleme birim testleri veritabanı bağlantısı gerektirmez ve MySQL, PostgreSQL ile SQLite için ayrı ayrı çalışır:

```sh
iyi test
```

## Proje Dokümantasyonu

- [CHANGELOG.md](CHANGELOG.md) — Sürüm geçmişi
- [CONTRIBUTING.md](CONTRIBUTING.md) — Katkı rehberi
- [ROADMAP.md](ROADMAP.md) — Gelecek sürümler için yol haritası
- [LICENSE](LICENSE) — MIT Lisansı
