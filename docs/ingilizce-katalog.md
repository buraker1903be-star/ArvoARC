# İngilizce katalog

<!-- AGENTS.md'den taşındı: her oturumda okunması gerekmeyen ayrıntılar. Metin değiştirilmeden, olduğu gibi aktarıldı. -->

Vitrinin İngilizce sürümü `name_en`, `description_en` ve `title_en`
alanlarından okuyor; boşsa Türkçeye düşüyor. Üç betik, **bu sırayla**:

1. `npm run ceviri -- --adet 500` — ürün ADLARINI çevirir. Model
   senin makinende (Ollama); betik de orada koşar.
2. `npm run aciklama -- --yaz` — açıklamayı EŞLEME TABLOSUYLA çevirir
   (`src/lib/ceviri/aciklama.ts`). Model kullanmaz, kesindir, hızlıdır.
3. `npm run aciklama-model -- --yaz` — tablonun kapatamadığı DÜZYAZI
   hücrelerini modele sorar; karşılığı benzersiz metin başına bir kez
   alıp aynı cümlenin geçtiği her ürüne yazar.

Sıra zorunlu: ikisi de yalnızca ADI çevrilmiş ürüne bakıyor ve
üçüncüsü ikincisinin bıraktığını alıyor. Hepsi kaldığı yerden devam
eder, yarıda kesilmek veri bozmaz.

**Kural düzelince eski satırlar kendiliğinden düzelmez.** Üç betiğin
ikisinde `--yeniden` var: çevirisi OLAN ama bugünkü denetimden
geçemeyen kayıtları da alıyor. Denetimden geçen kayıt ellenmiyor —
üç bin doğru adı yeniden üretmek saatler sürer ve iyileştirme
garantisi yok. `npm run ceviri -- --yeniden --temizle` bir adım daha
atıyor: model DÜZELTEMEDİĞİ adı boşaltıyor, ürün İngilizce vitrinde
Türkçe adıyla görünüyor ve panelde "Çevirisi eksik" süzgeciyle
bulunuyor. Silme geri alınamadığı için ayrı bir bayrak.

**Açıklama MODELE TOPTAN SORULMAZ.** Açıklama bir HTML tablosu ve
sayıları beden-kilo eşlemesi; 3 KB HTML'i 7b bir model bozuyor ve bir
kilonun kayması ekranda hiç görünmeden müşteriye yanlış beden
aldırıyor. Modele yalnızca tek tek HÜCRE metni gider; yapı ve sayılar
bu tarafta kalır ve her kayıtta rakamlar yazmadan önce karşılaştırılır.

**İstem ÖRNEĞE bakar, kurala değil.** 25.10.2026'da ölçüldü: ürün
isteminin üç çalışılmış örneğinin üçü de `"description": ""`
gösterdiği için 7b model her kaydın açıklamasını boş döndürüyordu
(`finish_reason` "stop" — kesilme değil, yazmama). Aynı istem adı da
bozuyordu: beş açıklama istemi 13 KB'a çıkarıyor ve aynı on üründe
kabul 0/10 oluyordu; açıklamasız istemde 8/10. Bir isteme yeni bir
alan eklerken örneği de DOLU yazın.

**Mekanik denetim ANLAM hatasını yakalayamaz; iki yönü de kapatın.**
`src/lib/ceviri/dogrula.ts` iki tabloyla koruyor: `GIYSI_TURU`
(kaynaktaki tür çeviride var mı, ve kaynakta olmayan tür çeviride
yok mu) ve `UYDURMA` (çeviride geçen özelliğin kaynakta karşılığı
var mı). İkincisi 25.10.2026'da eklendi: yazılmış 3.198 adın 379'u
kaynakta HİÇ OLMAYAN bir özellik taşıyordu — "Bisiklet Yaka
T-Shirt" → "HOODED T-Shirt", "Düz Tişört" → "PIQUÉ PRINTED",
"Pamuklu" → "WOOL". Hepsi geçerli İngilizce, Türkçe harf yok,
kaynaktan farklı, sayılar yerinde.

Örüntü şu: **model bilmediği kumaşı bildiği bir kumaşla
değiştiriyor.** O yüzden doğru karşılığı sözlüğe yazmak, uydurmayı
reddetmekten iyi bir çözüm — ret kaydı çevirisiz bırakır, sözlük
onu kurtarır.

**Karşılık listeleri YAZIM HATALARINI da içermeli.** Katalog
tedarikçiden geliyor: "Kapaşonlu", "Farmuarlı", "Kıloya", "Dık",
"Adetir". Dar bir liste doğru çeviriyi "uydurma" sayar ve
`--temizle` ile birlikte DOĞRU bir adı siler; bu, denetimin en
pahalı hatasıdır. Aynı tuzağa üç kez düşüldü, üçünde de ölçüm
betiğinin kendisi yanıldı.

**`/i` bayrağı Türkçe İ/ı çiftini KATLAMIYOR.** `/iplik/i` kalıbı
"İplik"i görmez; kaynak önce `toLocaleLowerCase("tr")` ile
küçültülüp ı→i'ye indirilir. Bu depoda dört ayrı yerde aynı hata
yapıldı (kiloya, su itici, balıkcı, uydurma denetimi).

**Çevrilmeyen kayıt Türkçe kalır ve bu doğrudur.** Yarı Türkçe bir ad
ya da tablo, Türkçe olanından kötü: biri görünür bir eksik, öteki
görünmeyen bir hata. Denetimler (`src/lib/ceviri/dogrula.ts`) kuşkulu
çıktıyı atar; atılan kayıt panelden elle yazılabilir.
