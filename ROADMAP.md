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

### v0.2.0 (Tamamlandı)
- [x] `join`, `left_join`, `right_join`, `inner_join`
- [x] `group_by` ve `having` (`or_having` dahil)
- [x] `distinct` ve toplu `insert` (`insert_many`)
- [x] PostgreSQL / SQLite için `returning(cols)` desteği
- [x] `first`, `count`, `exists` yardımcı çalıştırma metotları

### v0.3.0 (Mevcut)
- [x] İç içe `WHERE` grupları (`where_group`, `or_where_group`)
- [x] Alt sorgular (`where_in_subquery`, `where_exists`, `where_not_exists`, `from_subquery`) ve CTE (`with`, `with_recursive`) desteği
- [x] `iyi-db` `Transaction` & `Connection` desteği (`Executor = Database | Connection | Transaction`, `knex.transaction`)
- [x] Schema builder (`create_table`, `alter_table`, `rename_table`, `drop_table`, `drop_table_if_exists`)

### v0.4.0 (Planlanan)
- [ ] Upsert desteği (`on_conflict` / `merge` / `ignore` — PostgreSQL & SQLite `ON CONFLICT`, MySQL `ON DUPLICATE KEY UPDATE`)
- [ ] Küme işlemleri (`union`, `union_all`, `intersect`, `except`)
- [ ] Genişletilmiş `WHERE` ve aggregate metotları (`where_between`, `where_not_in`, `where_like`, `where_ilike`, `sum`, `avg`, `min`, `max`)
- [ ] `iyi-db` `derive db_serializable` ile tip güvenli satır eşleme (`query_all(target, as: T)`, `first(target, as: T)`)
- [ ] Schema Builder index yönetimi (`create_index`, `drop_index`) ve `QueryBuilder#clone` (yeniden kullanılabilir sorgu şablonları)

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

### v0.2.0 (Completed)
- [x] `join`, `left_join`, `right_join`, `inner_join`
- [x] `group_by` and `having` (including `or_having`)
- [x] `distinct` and bulk `insert` (`insert_many`)
- [x] `returning(cols)` support for PostgreSQL / SQLite
- [x] Convenience execution helpers: `first`, `count`, `exists`

### v0.3.0 (Current)
- [x] Nested `WHERE` groups (`where_group`, `or_where_group`)
- [x] Subqueries (`where_in_subquery`, `where_exists`, `where_not_exists`, `from_subquery`) and CTE (`with`, `with_recursive`) support
- [x] `iyi-db` `Transaction` & `Connection` support (`Executor = Database | Connection | Transaction`, `knex.transaction`)
- [x] Schema builder (`create_table`, `alter_table`, `rename_table`, `drop_table`, `drop_table_if_exists`)

### v0.4.0 (Planned)
- [ ] Upsert support (`on_conflict` / `merge` / `ignore` — PostgreSQL & SQLite `ON CONFLICT`, MySQL `ON DUPLICATE KEY UPDATE`)
- [ ] Set operations (`union`, `union_all`, `intersect`, `except`)
- [ ] Extended `WHERE` and aggregate helpers (`where_between`, `where_not_in`, `where_like`, `where_ilike`, `sum`, `avg`, `min`, `max`)
- [ ] Typed row mapping via `iyi-db`'s `derive db_serializable` (`query_all(target, as: T)`, `first(target, as: T)`)
- [ ] Schema Builder index helpers (`create_index`, `drop_index`) and `QueryBuilder#clone` for reusable query scopes
