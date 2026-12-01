# Güvenlik değişmezleri

<!-- AGENTS.md'den taşındı: her oturumda okunması gerekmeyen ayrıntılar. Metin değiştirilmeden, olduğu gibi aktarıldı. -->

- **Sırlar sabit zamanlı karşılaştırılır** ve uzunluk farkı önce elenir:
  `timingSafeEqual` farklı uzunlukta istisna fırlatır. Değişken tanımlı
  değilse karşılaştırma `false` döner — kapalı başarısızlık.

- **E-postaya giren her kullanıcı metni HTML'e kaçışla girer** (müşteri adı,
  not, adres).

- **İşlem sonucu adreste taşınmaz.** Mesaj `?error=`/`?saved=` ile
  gidince dışarıdan gönderilen bir bağlantı, kullanıcıya sistemin
  ürettiği gibi görünen uydurma bir mesaj gösterebiliyordu; sayfalar
  tanımadıkları kodu `ERRORS[kod] ?? kod` ile olduğu gibi basıyordu ve
  şifre sıfırlama ekranı `?neden=` değerini doğrudan yazdırıyordu
  (27.09.2026). Sonuç kısa ömürlü, tek kullanımlık bir çerezle taşınır
  (`lib/panel-bildirim.ts`), metni işlem çözer, sayfa yalnızca yazılanı
  gösterir. Sayı ve sipariş numarası gibi değerler de mesajın içine
  girer, adrese değil. `tests/panel-bildirim.test.ts` kalıbın geri
  gelmesini engeller.

- **Geri dönüş adresi doğrulanır**: başka bölüme ya da dış adrese
  yönlendirme engellenir, filtre ve sayfa korunur.
