# Kontroller ve denetim betikleri

<!-- AGENTS.md'den taşındı: her oturumda okunması gerekmeyen ayrıntılar. Metin değiştirilmeden, olduğu gibi aktarıldı. -->

`npx tsc --noEmit`, `npm run lint`, `npm test`, `npm run test:db` — dördü de CI'da
(`.github/workflows/ci.yml`) çalışır. Derleme CI'da yapılmaz, Vercel tarafında.

**RLS denetimi** (`npm run check:rls`): RLS'i açık ama POLİTİKASI
olmayan bir tabloyu, çağıranın yetkisiyle çalışan bir yerin okuyup
okumadığını arar — invoker fonksiyon ya da panel kodu. Böyle bir okuma
hata vermez, sessizce BOŞ döner ve kural "yok" diye yorumlanır.
17.10.2026'da canlıda tam bu vardı: `organization_modules` politikasız
olduğu için `arc_create_order` ve `arc_adjust_inventory` "Commerce
module is disabled" diyordu — manuel sipariş, elle stok hareketi ve
iade tamamlanınca stoğun geri eklenmesi ölüydü, üstelik sonuncusu
sessizce (hata yalnızca sunucu günlüğüne yazılıyordu). Politikasız ama
hiçbir yerden okunmayan tablo (ArvoOS köprüsünün yazdığı kopyalar)
yalnızca listelenir. Denetimin kendisi `tests/check-rls.test.ts` ile
sabitlendi.

**Kiracı sızıntısı** (`tests/db/kiraci-sizintisi.test.mjs`): vitrin
ailesinin BÜTÜN fonksiyonları iki mağazayla sınanır — A'nın adresinden
yalnızca A'nın verisi gelmeli, B'nin tek satırı bile görünmemeli,
alan adını doğrulamamış mağazanın vitrini hiç açılmamalı. Dosyada bir
ÖLÇÜM PLANI var ve yeni bir `arc_storefront_*` fonksiyonu plana
yazılmazsa test düşer: kapsam insan hafızasına bırakılmıyor. Yetki
düzeyleri de burada kayıtlı — kupon ve sipariş oluşturma yalnızca
`service_role`'a açık (tarayıcıdaki anon anahtarıyla çağrılırsa vitrinin
sunucu tarafındaki stok, kupon sınırı ve tutar denetimleri atlanırdı),
iade talebi `authenticated`'a.

**Kiracı ikizleri** (`npm run check:ikizler`): vitrin fonksiyonlarının
iki ailesi var — çok kiracılı `arc_storefront_*` (adresten mağazayı
çözer) ve ArvoCulture'a özel `get_arvoculture_storefront_*`. Gövdeleri
aynı olmak zorunda; farklı olan yalnızca kiracının nasıl bulunduğu.
Denetim ikisini kiracı çözümü ve yorumlar çıkarılmış hâlde
karşılaştırıyor; ikizi olmayan yeni bir `arc_storefront_*` fonksiyonunu
da bildiriyor (bilinçli istisnalar betikteki listede gerekçesiyle
durur).

Kural 17.10.2026'da üç yerde bozulmuş bulundu: arama dizini ve sitemap
sayfalaması çok kiracılı ailede düzeltilmemişti (`limit 20000` ama
PostgREST 1000'de kesiyor ve `p_offset` yok — ArvoCulture'da aynı hata
müşterinin satın alabildiği ürünü arayıp bulamamasına yol açmıştı),
varyant listesinin sınırı ikizde 200'e çıkarken burada 60'ta kalmıştı.
Hiçbiri o gün canlıyı etkilemiyordu çünkü ikinci kiracı yoktu;
açıldığında etkileyecekti. Bir fonksiyonu değiştirirken ikizini AYNI
migration'da değiştirin.

**Şema sözleşmesi** (`npm run check:schema`): koddaki tablo, sütun ve RPC
adları canlı şemanın kataloğuyla (`supabase/schema/katalog.json`)
karşılaştırılır. **Katalog gecikmesini hatadan ayırır** (16.10.2026): adı
yerel bir migration yaratıyorsa uyarı yazılır ve çıkış kodu 0 kalır (kod
kataloğun ilerisinde, olağan akış — migration SQL Editor'den uygulanıyor,
döküm ve katalog sonra yenileniyor); hiçbir migration yaratmıyorsa hata
verir. Bu ayrım olmadığı için CI üç commit boyunca on dört satırla
kırmızı kaldı (sipariş arşivi, kalem düzenleme, tedarikçi stok işleri
canlıya uygulanmış ama katalog yenilenmemişti) ve kırmızıya alışan göz
on beşinci satırı okumaz. Eşleşme adın geçtiği yere değil onu YARATAN
ifadeye bakar, sütunda tabloya bağlıdır ve migration yorumları
ayıklanır: gevşek bir eşleşme yazım hatasını "gecikme" diye örterse
denetim, denetlediği hatadan farksız olur
(`tests/check-schema-usage.test.ts` iki dalı da sabitliyor). Supabase istemcisi tipsiz olduğu için yanlış sütun adı
derlemede görünmez; üretimde sorgu hata verir ve çoğu yerde hata yakalanıp
boş veri gösterilir (Platform → Ödemeler bu yüzden iki gün "sorun yok"
gösterdi). Yeni sütun/fonksiyon kullanan kodu, migration canlıya uygulanıp
katalog yenilendikten sonra birleştirin.
