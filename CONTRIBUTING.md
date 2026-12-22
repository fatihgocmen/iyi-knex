# Katkı Rehberi (Contributing)

`iyi-knex` projesine katkı sağlamak istediğiniz için teşekkürler!

## Gereksinimler

- `iyi` derleyicisi `0.22.0` veya üzeri
- `github.com/iyilang/db` `v0.6.0` (modül bağımlılığı `iyi.mod` içinde tanımlıdır)

## Geliştirme Akışı

1. Depoyu klonlayın ve yeni bir branch açın:
   ```sh
   git clone https://github.com/fatihgocmen/iyi-knex.git
   cd iyi-knex
   git checkout -b feat/yeni-ozellik
   ```
2. Değişikliklerinizi yapın.
3. Tüm testlerin geçtiğinden emin olun:
   ```sh
   iyi test
   ```
4. Değişikliklerinizi açıklayan net bir Pull Request oluşturun.

## Kodlama Kuralları

- **iyi 0.22.0+ uyumluluğu:** Kapalı tipler (`struct`, `enum`, `class`) kullanın; sınıfları yeniden açmayın.
- **Exception yok:** Hataları değer olarak döndürün (`T | DBError` veya `Nil | DBError`).
- **Sıfır ekstra bağımlılık:** `iyi.mod` yalnızca `github.com/iyilang/db` bağımlılığını taşımalıdır; protokol veya connection pool kodu eklemeyin.
- **Dialect kapsamı:** Yeni bir SQL özelliği eklediğinizde `knex/builder_test.iyi` içinde `MySQL`, `PostgreSQL` ve `SQLite` için ayrı ayrı test yazın; özellikle PostgreSQL `$1, $2, ...` parametre numaralandırmasını doğrulayın.
