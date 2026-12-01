# ArvoARC

Çok mağazalı e-ticaret paneli ve vitrin arka ucu. Next.js · Supabase.
Kurulum notları `KURULUM.md`, depo onarım geçmişi `ONARIM.md`.

Her oturumda okunur; yalnızca her işte gereken kurallar burada. Gerekçe ve
ayrıntılar `docs/` altında: bir alana dokunmadan önce ilgili dosyayı okuyun.

## Yapı

- `src/app/` sayfalar ve API uçları (`api/storefront/*` vitrin, `api/cron/*`)
- `src/components/` UI · `src/lib/` mantık (`lr/`, `whatsapp/`, `ceviri/`)
- `supabase/` şema, migration'lar, canlı şema dökümü · `scripts/` denetimler
- `tests/` saf mantık · `tests/db/` PGlite üzerinde veritabanı kuralları
- Komutlar: `npm run dev`, yeni migration `npm run db:new -- <ad>`, kontroller aşağıda

## Dil

Arayüz metinleri, hata mesajları ve kod yorumları **Türkçe**. Yorumlar "ne
yaptığını" değil **neden öyle olduğunu** anlatır; bir hata düzeltiliyorsa eski
davranış da yazılır ("Önceden … okunuyordu"). Yeni kod bu üsluba uyar.

## Değişmezler

- **Her şey mağaza kapsamlıdır.** Sorgu, RPC ve arka plan işi
  `organization_id` ile sınırlanmalı. Tek bir mağazaya sabitlenmiş kod bu
  projede somut hasara yol açtı: `settle_arvoculture_storefront_order` ve
  tedarikçi stok yazımı ArvoCulture'a sabitliydi; diğer mağazalarda kartla
  ödeme alınıyor ama sipariş sonsuza kadar "ödeme bekliyor"da kalıyordu.
  Yeni bir RPC ya da uç yazarken mağaza kapsamını açıkça verin.

Sipariş, ödeme, stok ve iade için `docs/siparis-odeme-stok.md`'ye bakın:

- **Para kuruş cinsinden tamsayıdır** (`parseMoneyToCents`).
- **Tarih Türkiye saatiyle** (`trToday()`, SQL'de `now() at time zone 'Europe/Istanbul'`).
- **"Satılabilir mi" sorusunun tek yanıtı `arc_variant_available`**; ham stok koşulu yazmayın.
- **Sipariş kalemi SKU ile kurulur.**
- **PayTR anahtarları mağaza başınadır.** **`PAYTR_TEST_MODE` tanımlı değilse
  test moduna düşer.** **PayTR bildirimine her durumda `OK` dönülür.**
- **İade tamamlanınca stok geri eklenir, ama kararı operasyoncu verir.**
  **Kısmi iade siparişi kapatmaz.**
- **Vitrin (ArvoCulture-site) ArvoARC'ın hesabını aynalar**: kargo, kupon,
  havale kuralı değişirse vitrindeki `src/lib/order-quote.ts` aynı gün güncellenir.

Entegrasyonlar için `docs/entegrasyonlar.md`'ye bakın:

- **WhatsApp'a doğrudan çağrı yapılmaz** (ArvoOS kapısı, `waSiparisBildirimi`).
- **ArvoOS'un veritabanına doğrudan yazılmaz** (`lib/arvoos-bildirim.ts`).
- **OTO çağrısının hatası yutulmaz.** **Sorunlu gönderide müşteriye OTOMATİK
  bildirim gitmez.** **Panelde iptal edilen OTO gönderisi OTO'da da iptal
  edilir.** **OTO gönderisi kayıtlı bir GÖNDERİCİ KONUMU ister.**

Güvenlik için `docs/guvenlik.md`'ye bakın:

- **Sırlar sabit zamanlı karşılaştırılır.**
- **E-postaya giren her kullanıcı metni HTML'e kaçışla girer.**
- **İşlem sonucu adreste taşınmaz** (`lib/panel-bildirim.ts`).
- **Geri dönüş adresi doğrulanır.**

Diğer konular:

- **Panel kenar çubuğu HER İKİ TEMADA DA KOYU:** `docs/panel-tema.md`.
- **LR fiyatları İKİ YOLDAN geliyor ve ikisi de fiyatı KENDİ YAZMIYOR:** `docs/lr-fiyatlari.md`.
- Günlük öz denetim (`/api/cron/oz-denetim`): `docs/oz-denetim.md`.
- İngilizce katalog betikleri (sıra zorunlu): `docs/ingilizce-katalog.md`.

## Migration

Yeni dosyayı **`npm run db:new -- <ad>`** ile açın; sürümü son migration'ın
ardına kendisi yerleştirir. `npm run check:migrations` CI'da çalışır.
Migration'lar SQL Editor'den elle uygulanır ve **yalnızca ArvoARC'ın kendi
projesine** (`obaskcdxaaezjglayash`): 19 Eylül 2026'da ArvoOS'la paylaşılan
projeden ayrıldık (AYRILMA.md). Eski projedeki `arc_*` tabloları yedektir.
`organizations`, `organization_memberships`, `organization_product_licenses`,
`organization_modules` burada ArvoOS'un kopyasıdır; onları ArvoOS köprüsü
yazar, ArvoARC kodu yazmaz. Bağlı proje: `/api/saglik`.

**Her yeni fonksiyonun ardından `revoke all on function … from public, anon,
authenticated;` yazın**, sonra yalnızca gereken role `grant` verin. Gerekçe:
`docs/veritabani.md`.

## Testler

`npm test` saf mantığı, `npm run test:db` veritabanı kurallarını sınar. Bir hata
düzeltince onu sabitleyen testi de ekleyin. **`tests/db/yetki.test.mjs` hangi
fonksiyonun kime açık olduğunu sabitler.** Ayrıntı: `docs/testler.md`.

## Gizli bilgi ve veri

- Anahtar, token ve `.env*` içeriği ekrana basılmaz, log'a yazılmaz, commit'lenmez.
  Yeni değişken `.env.example`'a yalnızca adıyla eklenir.
- Testte, örnekte ve ekran görüntüsünde gerçek müşteri verisi kullanılmaz; sahte veri üretilir.

## Kontroller

`npx tsc --noEmit`, `npm run lint`, `npm test`, `npm run test:db` — dördü de CI'da
(`.github/workflows/ci.yml`) çalışır. Derleme CI'da yapılmaz, Vercel tarafında.

RLS denetimi, kiracı sızıntısı, kiracı ikizleri ve şema sözleşmesi için
`docs/kontroller.md`'ye bakın. **Bir fonksiyonu değiştirirken ikizini AYNI
migration'da değiştirin.**

## Ortam değişkenleri

Tamamı `.env.example` içinde, her biri için eksik olduğunda ne olacağı
yazılı. Sırlar `NEXT_PUBLIC_` ile başlamaz.
