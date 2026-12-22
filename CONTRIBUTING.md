# Contributing / Katkı Rehberi

[Türkçe](#türkçe) | [English](#english)

---

## Türkçe

`iyi-knex` projesine katkı sağlamak istediğiniz için teşekkürler!

### Gereksinimler

- `iyi` derleyicisi `0.22.0` veya üzeri
- `github.com/iyilang/db` `v0.6.0` (modül bağımlılığı `iyi.mod` içinde tanımlıdır)

### Geliştirme Akışı

1. Depoyu klonlayın ve yeni bir branch açın:
   ```sh
   git clone https://github.com/fatihgocmen/iyi-knex.git
   cd iyi-knex
   git checkout -b feat/yeni-ozellik
   ```
2. Değişikliklerinizi `iyi_knex/` veya `iyi_knex.iyi` üzerinde yapın.
3. Tip kontrolünü ve tüm testleri çalıştırın:
   ```sh
   iyi check iyi_knex.iyi
   iyi test
   ```
4. Değişikliklerinizi açıklayan net bir Pull Request oluşturun.

### Kodlama Kuralları

- **`iyi 0.22.0+` uyumluluğu:** Kapalı tipler (`struct`, `enum`, `class`) kullanın; sınıfları yeniden açmayın.
- **Exception yok:** Hataları değer olarak döndürün (`T | DBError` veya `Nil | DBError`).
- **Sıfır ekstra bağımlılık:** `iyi.mod` yalnızca `github.com/iyilang/db` bağımlılığını taşımalıdır; protokol veya connection pool kodu eklemeyin.
- **Dialect kapsamı:** Yeni bir SQL özelliği eklediğinizde `iyi_knex/builder_test.iyi` içinde `MySQL`, `PostgreSQL` ve `SQLite` için ayrı ayrı test yazın; özellikle PostgreSQL `$1, $2, ...` parametre numaralandırmasını doğrulayın.

---

## English

Thank you for your interest in contributing to `iyi-knex`!

### Requirements

- `iyi` compiler `0.22.0` or later
- `github.com/iyilang/db` `v0.6.0` (declared in `iyi.mod`)

### Development Workflow

1. Clone the repository and create a new branch:
   ```sh
   git clone https://github.com/fatihgocmen/iyi-knex.git
   cd iyi-knex
   git checkout -b feat/new-feature
   ```
2. Make your changes in `iyi_knex/` or `iyi_knex.iyi`.
3. Run type checking and the full test suite:
   ```sh
   iyi check iyi_knex.iyi
   iyi test
   ```
4. Open a clear Pull Request describing your changes.

### Coding Guidelines

- **`iyi 0.22.0+` compliance:** Use closed types (`struct`, `enum`, `class`); do not reopen classes.
- **No exceptions:** Return errors as values (`T | DBError` or `Nil | DBError`).
- **Zero extra dependencies:** `iyi.mod` must only depend on `github.com/iyilang/db`; do not add protocol or connection pool layers.
- **Dialect coverage:** Whenever adding a new SQL feature, add unit tests for `MySQL`, `PostgreSQL`, and `SQLite` in `iyi_knex/builder_test.iyi`, paying special attention to PostgreSQL `$1, $2, ...` placeholder numbering.
