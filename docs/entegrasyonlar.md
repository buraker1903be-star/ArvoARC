# Entegrasyonlar: WhatsApp, ArvoOS bildirimi, OTO kargo

<!-- AGENTS.md'den taşındı: her oturumda okunması gerekmeyen ayrıntılar. Metin değiştirilmeden, olduğu gibi aktarıldı. -->

- **WhatsApp'a doğrudan çağrı yapılmaz.** Dört ürün de ArvoOS'taki
  ortak kapıdan geçer (`ARVOOS_BRIDGE_URL` + `PRODUCT_BRIDGE_SECRET`
  → ArvoOS `app/api/bridge/whatsapp`); izin verilen ürünler
  listesinde `"arc"` zaten yazılı. Gönderen numara MAĞAZA AYARINDA
  DEĞİL KURUMDA: kurum numarasını ArvoOS panelinden bağlıyor
  (Ayarlar → Entegrasyonlar) ve token orada şifreli duruyor.
  17.10.2026'da burada doğrudan `graph.facebook.com` çağrısı, ArvoARC'a
  ait ikinci bir token ve `arc_whatsapp_messages` adında ikinci bir
  mesaj kütüğü yazılmıştı; ArvoOS'ta aynı işi yapan kapı 21–27 Eylül'den
  beri duruyordu. Bedeli: iki token (sızma yüzeyi iki katı), "mesaj
  gitti mi" sorusunun iki ayrı yanıtı ve GELEN mesajın hiçbir yere
  düşmemesi — kapıdan geçince müşterinin yanıtı ArvoOS'un CRM gelen
  kutusuna düşüyor ve personel 24 saatlik pencerede cevap verebiliyor.
  Yeni bir bildirim eklerken şablonu `lib/whatsapp/sablonlar.ts`'e
  yazın, gönderimi `waSiparisBildirimi` üzerinden yapın.
- **ArvoOS'un veritabanına doğrudan yazılmaz.** Panel bildirimi de
  WhatsApp gibi kapıdan geçer (`lib/arvoos-bildirim.ts` →
  `ARVOOS_BRIDGE_URL/api/bridge/bildirim`, aynı
  `PRODUCT_BRIDGE_SECRET`). Bildirim ikincil iştir: fonksiyon hiçbir
  zaman fırlatmaz — ödeme kesinleşmesi bildirim yazılamadı diye geri
  alınamaz — ama sessiz de kalmaz, başarısızlık günlüğe düşer. Yeni
  bir olay bağlarken TEKRAR ANAHTARI verin ve akışın her dalını
  gözden geçirin: sipariş bildirimi önce yalnızca kartlı ödemeye
  bağlanmıştı, havale siparişi ödeme onayından geçmediği için
  görünmüyordu.

- **OTO çağrısının hatası yutulmaz.** 27.09.2026'da üç ayrı yerde boş
  `catch` vardı (konum listesi, etiket bilgisi, firma listesi) ve üçü de
  boş liste dönüyordu. Sonuç: kullanıcının OTO panelinde dört gönderici
  konumu varken ayar ekranı "konum tanımlı değil" diyordu, gönderiler
  kayıtlı konum olmadan oluştu, OTO siparişi açıp gönderiyi ve etiketi
  üretmedi ve sebep hiçbir ekranda görünmedi. Hata mesajı durum koduyla
  birlikte gösterilir; 401 ile 403 ayrı şeylerdir ve HTTP 200 +
  `success:false` üçüncü bir durumdur.
- **Sorunlu gönderide müşteriye OTOMATİK bildirim gitmez.** OTO'nun
  `returned`, `lost` ve `failed` durumları `arc_shipments.status` alanında
  `failed` oluyor. Müşteriye kendiliğinden "paketiniz kayboldu" demek,
  durum incelenmeden gitmiş olur ve paket çoğu zaman birkaç gün sonra
  teslim edilir. Uyarı OPERASYONCUYA gidiyor (bildirim çekmecesi +
  sipariş listesinde `?kargo=sorunlu`), müşteri sipariş sayfasında ne
  olduğunu ve ne yapacağını görüyor; haber verme kararı insanın.
  27.09.2026'da bilerek böyle bırakıldı.
- **Panelde iptal edilen OTO gönderisi OTO'da da iptal edilir.** Önce
  yalnızca `arc_shipments.status` işaretleniyordu ve gönderi OTO'da
  canlı kalıyordu: kurye alıma gelebiliyor, tedarikçi etiketi
  yapıştırıp gönderebiliyor, harcanan bakiye geri gelmiyordu. OTO iptal
  etmezse BİZİM kayıt da iptal edilmez — tersi, panelin "iptal" dediği
  bir paketin yola çıkması demek. Taslak ve `source=manual` kayıtlar
  OTO'ya hiç dokunmadığı için yalnızca yerel iptal edilir.
- **OTO gönderisi kayıtlı bir GÖNDERİCİ KONUMU ister.** `senderInformation`
  ile adresi tek tek yazmak siparişi açıyor ama gönderiyi açmıyor; etiket
  hiç üretilmiyor. Ayrıca `createOrder` içindeki `createShipment:true`
  bayrağı yoksayılıyor — gönderi ayrı `createShipment` çağrısıyla
  (`orderId` + `deliveryOptionId`) açılır.
