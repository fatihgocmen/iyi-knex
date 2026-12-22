# Roadmap / Yol Haritası

[Türkçe](#türkçe) | [English](#english)

---

## Türkçe

`iyi-knex` için planlanan sürüm yol haritası:

### v0.1.0 (Tamamlandı)
- [x] Paket kök giriş noktası (`iyi_knex.iyi`) ve `iyi_knex/` modül yapısı
- [x] `Dialect` desteği (`MySQL`, `PostgreSQL`, `SQLite`)
- [x] `CompiledQuery` (`sql`, `params`)
- [x] `Knex` ve zincirlenebilir `QueryBuilder`
- [x] `select`, `where`, `or_where`, `where_in`, `where_null`, `where_not_null`, `order_by`, `limit`, `offset`
- [x] `insert`, `update`, `delete`, `raw`
- [x] `iyi-db` (`v0.6.0`) üzerinden `exec(conn)` ve `query(conn, &block)` çalıştırma
- [x] Veritabanı bağlantısı gerektirmeyen SQL derleme birim testleri

### v0.2.0 (Mevcut)
- [x] `join`, `left_join`, `right_join`, `inner_join`
- [x] `group_by` ve `having` (`or_having` dahil)
- [x] `distinct` ve toplu `insert` (`insert_many`)
- [x] PostgreSQL / SQLite için `returning(cols)` desteği
- [x] `first`, `count`, `exists` yardımcı çalıştırma metotları

### v0.3.0 (Planlanan)
- [ ] İç içe `WHERE` grupları (parantezli koşullar)
- [ ] Alt sorgular (subqueries) ve CTE (`WITH`) desteği
- [ ] `iyi-db` `Transaction` desteği (`exec` / `query` için `SessionMethods` uyumu)
- [ ] Schema builder (`create_table`, `alter_table`, `drop_table`)

---

## English

Planned release roadmap for `iyi-knex`:

### v0.1.0 (Completed)
- [x] Package root entry point (`iyi_knex.iyi`) and `iyi_knex/` module structure
- [x] `Dialect` support (`MySQL`, `PostgreSQL`, `SQLite`)
- [x] `CompiledQuery` (`sql`, `params`)
- [x] `Knex` and chainable `QueryBuilder`
- [x] `select`, `where`, `or_where`, `where_in`, `where_null`, `where_not_null`, `order_by`, `limit`, `offset`
- [x] `insert`, `update`, `delete`, `raw`
- [x] Execution via `iyi-db` (`v0.6.0`) with `exec(conn)` and `query(conn, &block)`
- [x] Database-free SQL compilation unit tests

### v0.2.0 (Current)
- [x] `join`, `left_join`, `right_join`, `inner_join`
- [x] `group_by` and `having` (including `or_having`)
- [x] `distinct` and bulk `insert` (`insert_many`)
- [x] `returning(cols)` support for PostgreSQL / SQLite
- [x] Convenience execution helpers: `first`, `count`, `exists`

### v0.3.0 (Planned)
- [ ] Nested `WHERE` groups (parenthesized conditions)
- [ ] Subqueries and CTE (`WITH`) support
- [ ] `iyi-db` `Transaction` support (`SessionMethods` compatibility for `exec` / `query`)
- [ ] Schema builder (`create_table`, `alter_table`, `drop_table`)
