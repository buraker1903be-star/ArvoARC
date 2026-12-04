# LR fiyatları

<!-- AGENTS.md'den taşındı: her oturumda okunması gerekmeyen ayrıntılar. Metin değiştirilmeden, olduğu gibi aktarıldı. -->

- **LR fiyatları İKİ YOLDAN geliyor ve ikisi de fiyatı KENDİ YAZMIYOR.**
  Müşteri fiyatı (bizim tavanımız) LR'ın `/cms/<ÜLKE>/<dil>/…` kategori
  sayfalarında GİRİŞSİZ görünüyor: sunucu kendisi tarıyor
  (`lib/lr/*`, `api/cron/lr-fiyatlari`, günde bir). Alış fiyatı yalnızca
  girişli sayfada; orası CAS SSO'nun arkasında ve taklit etmek
  kullanıcının LR ŞİFRESİNİ SAKLAMAYI gerektirirdi, o yüzden bir yer imi
  (`public/fiyat-toplayici.js`) kullanıcının kendi oturumundaki açık
  sayfayı okuyup `/api/fiyat-toplayici`'ye bırakıyor. Her iki yol da
  listeyi `arc_price_collections`'a koyuyor; fiyatı panelde insan
  onaylıyor — LR kalıbı değiştirdiği gün bütün kataloğa yanlış fiyat
  yazmak demek olurdu.
  **Karttaki üç sayıdan yalnızca biri fiyattır** (27.09.2026'da ölçüldü):
  `<del>` indirimden önceki fiyat, `div.hint` içindeki parantezli sayı
  LİTRE fiyatı, geçerli fiyat ise `div.price` içindeki `<span>`. Litre
  fiyatı büyük ambalajlarda üründen düşük çıkıyor; elenmezse ürün onun
  fiyatına satılırdı.
  Sayfa getirme `lib/lr/istek.ts`: yönlendirmeler elle izleniyor ve
  çerez taşınıyor (çerezsiz istek 404 dönüyor), yalnızca `*.lrworld.com`
  adreslerine gidiliyor. Yer imi ucu jetonu doğruluyor
  (`lib/fiyat-toplayici-jeton.ts`: mağaza kimliği + bitiş,
  PAYMENT_CREDENTIALS_KEY'den alan ayrımıyla türetilmiş anahtarla imzalı;
  anahtar yoksa 401). Tablonun INSERT politikası yok, yazma servis
  anahtarıyla. Kuruşa çevirme tarayıcıda DEĞİL `parseMoneyToCents`'te.
  **LR stoksuz ürünü katalogdan düşürüyor**, yani tarama onu hiç
  görmüyor ve fiyatı en son görüldüğü gündeki değerde donuyor. Yanlış
  bir şey yazılmıyor ama sessiz: panel bu yüzden "bu turda görünmeyen
  ürünler"i önceki taramalarla karşılaştırıp söylüyor
  (`gorunmeyenler`). Ölçüt katalogdaki bir işaret değil, ÖNCEKİ
  TARAMALAR: "LR ürünü" diye bir alan yok ve SKU biçiminden tahmin
  etmek (kesme işaretiyle başlayanlar) veri temizlendiği gün sessizce
  yanılırdı.
