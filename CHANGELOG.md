# Changelog

Bu dosya `iyi-knex` projesindeki tüm önemli değişiklikleri [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) ve [Semantic Versioning](https://semver.org/) standartlarına uygun olarak belgelemektedir.

## [0.1.0] - 2026-12-22

### Added
- `knex/dialect.iyi`: `Dialect` enum (`MySQL`, `PostgreSQL`, `SQLite`), tanımlayıcı kaçışı (`quote_identifier`) ve 1-tabanlı parametre yer tutucuları (`placeholder`).
- `knex/compiled.iyi`: Derlenmiş SQL metni ve sıralı parametre listesini tutan `CompiledQuery` yapısı.
- `knex/core.iyi`: `Knex` giriş sınıfı, zincirlenebilir `QueryBuilder` (`select`, `where`, `or_where`, `where_in`, `where_null`, `where_not_null`, `order_by`, `limit`, `offset`, `insert`, `update`, `delete`, `raw`, `to_sql`) ve `iyi-db` (`v0.6.0`) çalıştırma metotları (`exec`, `query`).
- `knex/builder_test.iyi`: MySQL, PostgreSQL ve SQLite için veritabanı bağlantısı gerektirmeyen SQL derleme birim testleri.
- `README.md`, `LICENSE` (MIT), `CONTRIBUTING.md` ve `ROADMAP.md` dokümantasyonu.

[0.1.0]: https://github.com/fatihgocmen/iyi-knex/releases/tag/v0.1.0
