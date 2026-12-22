# Changelog

[Türkçe](#türkçe) | [English](#english)

---

## Türkçe

Bu dosya `iyi-knex` projesindeki tüm önemli değişiklikleri [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) ve [Semantic Versioning](https://semver.org/) standartlarına uygun olarak belgelemektedir.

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

### [0.1.0] - 2026-12-22

#### Added
- `iyi_knex.iyi`: Package root entry point re-exporting submodules via `pub import`, `VERSION` constant, and `create(dialect)` shortcut.
- `iyi_knex/dialect.iyi`: `Dialect` enum (`MySQL`, `PostgreSQL`, `SQLite`), identifier quoting (`quote_identifier`), and 1-based parameter placeholders (`placeholder`).
- `iyi_knex/compiled.iyi`: `CompiledQuery` struct holding the compiled SQL string and ordered parameter array.
- `iyi_knex/core.iyi`: `Knex` entry class, chainable `QueryBuilder` (`select`, `where`, `or_where`, `where_in`, `where_null`, `where_not_null`, `order_by`, `limit`, `offset`, `insert`, `update`, `delete`, `raw`, `to_sql`), and `iyi-db` (`v0.6.0`) execution methods (`exec`, `query`).
- `iyi_knex/builder_test.iyi`: Database-free SQL compilation unit tests covering MySQL, PostgreSQL, SQLite, and the root entry point.
- Bilingual (TR/EN) `README.md`, `CHANGELOG.md`, `CONTRIBUTING.md`, `ROADMAP.md`, and MIT `LICENSE`.

[0.1.0]: https://github.com/fatihgocmen/iyi-knex/releases/tag/v0.1.0
