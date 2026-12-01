# Testler

<!-- AGENTS.md'den taşındı: her oturumda okunması gerekmeyen ayrıntılar. Metin değiştirilmeden, olduğu gibi aktarıldı. -->

```bash
npm test
```

`tests/` altında saf mantık modülleri sınanır (para, tarih, sipariş akışı,
iade, kilit, hız sınırı, e-posta metinleri, geri dönüş adresi). Node
TypeScript'i kendisi sıyırıyor, `tests/register.mjs` yalnızca `@/` takma adını
çözüyor — derleme adımı ve ek bağımlılık yok.

Bir hata düzeltince onu sabitleyen testi de ekleyin. Bir mantık parçası test
edilemiyorsa nedeni genellikle Next/Supabase'e bağlı bir dosyanın içinde
durmasıdır — ayırın.

`tests/db/` (`npm run test:db`) canlı şema dökümünü (`supabase/schema/canli-sema.sql`)
ve dökümden sonraki migration'ları PGlite'a kurar; kuralları Supabase
rolleriyle (anon, authenticated, service_role) doğrudan veritabanına gelen
isteklerle sınar. Döküm yenilendiğinde `tests/db/ortam.mjs` içindeki
`ILK_UYGULANAN` sürümünü ileri alın.

**`tests/db/yetki.test.mjs` hangi fonksiyonun kime açık olduğunu sabitler.**
Yeni fonksiyonu oraya bilerek ekleyin; liste değişmeden test kırılır. Postgres
yeni fonksiyonu PUBLIC'e açık oluşturur ve Supabase varsayılanı anon'a da
EXECUTE verir — bu yüzden her fonksiyonun ardından `revoke all on function …
from public, anon, authenticated;` yazılır (19.09.2026: siparişi "ödendi"
yapan fonksiyon herkese açık kalmıştı).
