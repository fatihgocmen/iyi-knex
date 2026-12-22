# Roadmap

`iyi-knex` için planlanan sürüm yol haritası:

## v0.1.0 (Mevcut)
- [x] `Dialect` desteği (`MySQL`, `PostgreSQL`, `SQLite`)
- [x] `CompiledQuery` (`sql`, `params`)
- [x] `Knex` ve zincirlenebilir `QueryBuilder`
- [x] `select`, `where`, `or_where`, `where_in`, `where_null`, `where_not_null`, `order_by`, `limit`, `offset`
- [x] `insert`, `update`, `delete`, `raw`
- [x] `iyi-db` (`v0.6.0`) üzerinden `exec(conn)` ve `query(conn, &block)` çalıştırma
- [x] Veritabanı bağlantısı gerektirmeyen SQL derleme birim testleri

## v0.2.0 (Planlanan)
- [ ] `join`, `left_join`, `right_join`, `inner_join`
- [ ] `group_by` ve `having`
- [ ] `distinct` ve toplu `insert` (bulk insert)
- [ ] PostgreSQL / SQLite için `returning(cols)` desteği
- [ ] `first`, `count`, `exists` yardımcı çalıştırma metotları

## v0.3.0 (Planlanan)
- [ ] İç içe `WHERE` grupları (parantezli koşullar)
- [ ] Alt sorgular (subqueries) ve CTE (`WITH`) desteği
- [ ] `iyi-db` `Transaction` desteği (`exec` / `query` için `SessionMethods` uyumu)
- [ ] Schema builder (`create_table`, `alter_table`, `drop_table`)
