# Sipariş, ödeme, stok ve iade değişmezleri

<!-- AGENTS.md'den taşındı: her oturumda okunması gerekmeyen ayrıntılar. Metin değiştirilmeden, olduğu gibi aktarıldı. -->

- **Para kuruş cinsinden tamsayıdır.** Kullanıcı ve CSV girdisi için
  `parseMoneyToCents`: iki ayırıcı varsa sondaki ondalıktır ("1.234,56" ve
  "1,234.56" aynı), tek ayırıcı ve son grup tam 3 haneyse binliktir
  ("1.234" = 1.234 ₺). Geçersiz ve eksi değer 0.
- **Tarih Türkiye saatiyle.** Gün sınırı, gün grupları ve `datetime-local`
  değerleri Türkiye saatine göre okunur; UTC'ye göre hesaplamak gece
  00:00–03:00 arasında siparişi bir önceki güne düşürür.
  Veritabanının saat dilimi de Türkiye (20261016080951): sipariş
  numarası `to_char(now(), …)` ile UTC gününü basıyordu ve 16.10.2026
  02:23'teki sipariş "AC261015-…" oldu. Gün alan SQL yine dilimi açıkça
  yazar (`now() at time zone 'Europe/Istanbul'`) — bağlantı ya da rol
  düzeyindeki bir ayar veritabanı ayarını ezebilir. Kodda gün anahtarı
  `trToday()` (lib/tr-time). `npm run check:saat-dilimi` CI'da ikisini
  de arıyor; bilerek dilimsizse satıra `dilim-tamam: <sebep>` yazılır.
- **"Satılabilir mi" sorusunun tek yanıtı `arc_variant_available`**
  (`stock`, `allow_backorder`, `supplier`). Tedarikçi tamponunu bilen tek
  yer orası; ham `stock > 0 or allow_backorder` ifadesi altı vitrin
  fonksiyonunda duruyordu ve tampon 5 / stok 3 olan varyant koleksiyon
  kartında "Sepete ekle" derken `arc_create_order` aynı varyantı
  reddediyordu — müşteri adresini girdikten sonra "Insufficient stock"
  alıyordu (20261017120705). Yeni bir listede stok koşulu yazmayın,
  bu fonksiyonu çağırın.
- **Sipariş kalemi SKU ile kurulur.** `arc_create_order` SKU bulamazsa
  ürün slug'ına düşüp stokta olan HERHANGİ bir varyantı seçiyor
  (`order by (v.stock > 0) desc`). Yedek yol bilerek duruyor (tek
  varyantlı ürün) ama vitrin tarafı SKU'yu yazmak zorunda; vitrinin
  AGENTS.md'sinde "Sepete her zaman varyant SKU'su yazılır" başlığı
  bunu anlatıyor.

- **PayTR anahtarları mağaza başınadır**, `arc_store_settings`'te AES-256-GCM
  ile şifreli. Ortam değişkenlerindeki anahtarlar yalnızca
  `PAYTR_LEGACY_ORGANIZATION_SLUG` ile eşleşen tek eski mağaza içindir ve
  ArvoCulture'ın hesabına aittir; başka mağazada kullanılırsa tahsilat yanlış
  hesaba düşer.
- **`PAYTR_TEST_MODE` tanımlı değilse test moduna düşer.** Canlıda bu satır
  unutulursa eski mağazanın ödemeleri gerçekten tahsil edilmez; açıkça `0`
  yazılmalıdır.
- **PayTR bildirimine her durumda `OK` dönülür**, ama hata sessizce
  yutulmaz: sipariş bulunamadığında ya da imza tutmadığında günlüğe yazılır.
  `OK` dönmemek PayTR'ın bildirimi tekrarlamasına yol açar.
- **İade tamamlanınca stok geri eklenir, ama kararı operasyoncu verir.**
  İade akışı stoğa hiç dokunmuyordu: müşteri ürünü geri gönderiyor,
  para iade ediliyor, sistem ürünü hâlâ satılmış sayıyordu — oysa
  sipariş iptalinde stok geri veriliyor (aynı fiziksel olay, iki farklı
  sonuç). Geri gelen ürün hasarlı olabileceği için ekranda onay kutusu
  var; hareket `return` türünde ve `reference_type='return_request'`
  ile kütüğe yazılır. Stok hatası para iadesini geçersiz saymaz.
- **Kısmi iade siparişi kapatmaz.** Sipariş akışta ilerlemeye devam eder;
  yalnızca iade toplamı sipariş tutarına ulaşınca kapanır. Kargo çıkmadıysa
  kargo bedeli de iadeye girer, çıktıysa girmez. Tahsil edilenden fazlası
  iade edilemez.
- **Vitrin (ArvoCulture-site) ArvoARC'ın hesabını aynalar.** Sipariş
  fonksiyonunda ya da `api/storefront/odeme`'de kargo, kupon veya havale
  kuralı değişirse vitrindeki `src/lib/order-quote.ts` ve testi aynı gün
  güncellenmeli; kural değişikliği tek başına yapılınca müşteri ödemede ArvoARC'ın
  tahsil ettiğinden farklı tutar görür (17 Eylül 2026'da oldu). Vitrinin
  okuduğu ayarlar `get_arvoculture_storefront_settings` ile açılır; bu
  fonksiyonun döndürdüğü alanlar vitrinin sözleşmesidir.
