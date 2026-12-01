# Migration ve fonksiyon yetkileri

<!-- AGENTS.md'den taşındı: her oturumda okunması gerekmeyen ayrıntılar. Metin değiştirilmeden, olduğu gibi aktarıldı. -->

Yeni dosyayı **`npm run db:new -- <ad>`** ile açın; sürümü son migration'ın
ardına kendisi yerleştirir. `npm run check:migrations` CI'da çalışır.
Migration'lar SQL Editor'den elle uygulanır ve **yalnızca ArvoARC'ın kendi
projesine** (`obaskcdxaaezjglayash`): 19 Eylül 2026'da ArvoOS'la paylaşılan
projeden ayrıldık (AYRILMA.md). Eski projedeki `arc_*` tabloları yedektir.
`organizations`, `organization_memberships`, `organization_product_licenses`,
`organization_modules` burada ArvoOS'un kopyasıdır; onları ArvoOS köprüsü
yazar, ArvoARC kodu yazmaz. Bağlı proje: `/api/saglik`.

**Her yeni fonksiyonun ardından `revoke all on function … from public, anon,
authenticated;` yazın**, sonra yalnızca gereken role `grant` verin: sunucunun
çağırdığı fonksiyon `service_role`'e, panelin çağırdığı `authenticated`'a,
vitrinin okuduğu `anon`'a. Postgres yeni fonksiyonu PUBLIC'e (anon dahil)
açık oluşturur ve bu, şema düzeyindeki varsayılan yetki ayarıyla
kapatılamıyor; 20260919114636 yalnızca Supabase'in ayrıca eklediği anon ve
authenticated yetkisini kaldırdı. Taşınırken revoke satırları kaybolduğu için
siparişi "ödendi" yapan fonksiyon birkaç saat vitrinin herkese açık
anahtarına açık kaldı (19.09.2026).
