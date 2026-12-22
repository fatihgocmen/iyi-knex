# Changelog

[Türkçe](#türkçe) | [English](#english)

---

## Türkçe

Bu dosya `iyi-knex` projesindeki tüm önemli değişiklikleri [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) ve [Semantic Versioning](https://semver.org/) standartlarına uygun olarak belgelemektedir.

### [0.3.0] - 2026-12-22

#### Eklenenler
- İç içe parantezli `WHERE` grupları: `where_group { |g| ... }` ve `or_where_group { |g| ... }`.
- CTE desteği: `with(name, query)` ve `with_recursive(name, query)` (PostgreSQL `$1..$N` sıralı parametre numaralandırması ile).
- Alt sorgu (subquery) desteği: `where_in_subquery`, `where_exists`, `where_not_exists`, `from_subquery`.
- `iyi-db` `Transaction` & `Connection` desteği: `Executor = Database | Connection | Transaction` ve `knex.transaction(conn) { |tx| ... }`.
- `iyi_knex/schema.iyi`: `SchemaBuilder`, `TableBuilder` ve `ColumnDef` ile dialect uyumlu `create_table`, `alter_table`, `rename_table`, `drop_table`, `drop_table_if_exists`.

### [0.2.0] - 2026-12-22

#### Eklenenler
- `join`, `inner_join`, `left_join`, `right_join` desteği.
- `distinct`, `group_by` (tekli ve çoklu sütun), `having` ve `or_having` desteği (PostgreSQL `$1..$N` sıralı numaralandırma ile).
- `insert_many` ile toplu `INSERT` desteği.
- PostgreSQL ve SQLite için `INSERT`, `UPDATE`, `DELETE` sorgularında `returning(cols)` desteği (MySQL'de güvenli şekilde atlanır).
- `first(conn, &block)`, `count(conn, col = "*")`, `exists(conn)` çalıştırma yardımcıları ile `to_count_sql` ve `to_exists_sql` derleme metotları.
- MySQL, PostgreSQL ve SQLite için `v0.2.0` birim testleri.

### [0.1.0] - 2026-12-22

#### Eklenenler
- `iyi_knex.iyi`: Alt modülleri `pub import` ile dışa aktaran kök paket giriş noktası, `VERSION` sabiti ve `create(dialect)` kısayolu.
- `iyi_knex/dialect.iyi`: `Dialect` enum (`MySQL`, `PostgreSQL`, `SQLite`), tanımlayıcı kaçışı (`quote_identifier`) ve 1-tabanlı parametre yer tutucuları (`placeholder`).
- `iyi_knex/compiled.iyi`: Derlenmiş SQL metni ve sıralı parametre listesini tutan `CompiledQuery` yapısı.
- `iyi_knex/core.iyi`: `Knex` giriş sınıfı, zincirlenebilir `QueryBuilder` (`select`, `where`, `or_where`, `where_in`, `where_null`, `where_not_null`, `order_by`, `limit`, `offset`, `insert`, `update`, `delete`, `raw`, `to_sql`) ve `iyi-db` (`v0.6.0`) çalıştırma metotları (`exec`, `query`).
- `iyi_knex/builder_test.iyi`: MySQL, PostgreSQL, SQLite ve kök giriş noktası için veritabanı bağlantısı gerektirmeyen SQL derleme birim testleri.
- Çift dilli (TR/EN) `README.md`, `CHANGELOG.md`, `CONTRIBUTING.md`, `ROADMAP.md` ve MIT `LICENSE` dokümantasyonu.

---

## English

All notable changes to `iyi-knex` are documented in this file following [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and [Semantic Versioning](https://semver.org/).

### [0.3.0] - 2026-12-22

#### Added
- Nested parenthesized `WHERE` groups: `where_group { |g| ... }` and `or_where_group { |g| ... }`.
- CTE support: `with(name, query)` and `with_recursive(name, query)` with continuous PostgreSQL `$1..$N` placeholder numbering.
- Subquery support: `where_in_subquery`, `where_exists`, `where_not_exists`, and `from_subquery`.
- `iyi-db` `Transaction` & `Connection` support via `Executor = Database | Connection | Transaction` and `knex.transaction(conn) { |tx| ... }`.
- `iyi_knex/schema.iyi`: Dialect-aware `SchemaBuilder`, `TableBuilder`, and `ColumnDef` (`create_table`, `alter_table`, `rename_table`, `drop_table`, `drop_table_if_exists`).

### [0.2.0] - 2026-12-22

#### Added
- `join`, `inner_join`, `left_join`, and `right_join` support.
- `distinct`, `group_by` (single and multi-column), `having`, and `or_having` support with continuous PostgreSQL `$1..$N` placeholder numbering.
- Bulk `INSERT` support via `insert_many`.
- `returning(cols)` support on `INSERT`, `UPDATE`, and `DELETE` for PostgreSQL and SQLite (safely omitted on MySQL).
- Execution helpers `first(conn, &block)`, `count(conn, col = "*")`, and `exists(conn)`, plus SQL compilation helpers `to_count_sql` and `to_exists_sql`.
- `v0.2.0` unit tests covering MySQL, PostgreSQL, and SQLite.

### [0.1.0] - 2026-12-22

#### Added
- `iyi_knex.iyi`: Package root entry point re-exporting submodules via `pub import`, `VERSION` constant, and `create(dialect)` shortcut.
- `iyi_knex/dialect.iyi`: `Dialect` enum (`MySQL`, `PostgreSQL`, `SQLite`), identifier quoting (`quote_identifier`), and 1-based parameter placeholders (`placeholder`).
- `iyi_knex/compiled.iyi`: `CompiledQuery` struct holding the compiled SQL string and ordered parameter array.
- `iyi_knex/core.iyi`: `Knex` entry class, chainable `QueryBuilder` (`select`, `where`, `or_where`, `where_in`, `where_null`, `where_not_null`, `order_by`, `limit`, `offset`, `insert`, `update`, `delete`, `raw`, `to_sql`), and `iyi-db` (`v0.6.0`) execution methods (`exec`, `query`).
- `iyi_knex/builder_test.iyi`: Database-free SQL compilation unit tests covering MySQL, PostgreSQL, SQLite, and the root entry point.
- Bilingual (TR/EN) `README.md`, `CHANGELOG.md`, `CONTRIBUTING.md`, `ROADMAP.md`, and MIT `LICENSE`.

[0.3.0]: https://github.com/fatihgocmen/iyi-knex/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/fatihgocmen/iyi-knex/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/fatihgocmen/iyi-knex/releases/tag/v0.1.0
