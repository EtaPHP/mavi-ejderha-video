---
name: mavi-ejderha-video
description: Mavi ejderha YouTube kanalı için yapay zeka, yeni diller ve teknoloji konulu 10 dakikalık Türkçe video, senaryo, sahne, kapak ya da Shorts hazırlanırken kullan.
---

# Mavi Ejderha Video

Bu skill, bir konudan ya da ses kaydından yayına hazır, yaklaşık 10 dakikalık bir YouTube videosu çıkarır. Kanalın tarzı şudur: arkada kanal sahibinin kendi sesi vardır, ekranda anlatılan şeyi gösteren çizim, yazı ve ekran kayıtları akar, sadece birkaç önemli anda sol altta küçük bir mavi ejderha kısaca görünüp kaybolur.

## Kanal bilgileri

- Kanal adı: [KANAL ADINI YAZ]
- Ejderhanın adı: [EJDERHANIN ADINI YAZ]
- Ejderha resimleri: bu skill'in `assets` klasöründe
- Konular: yapay zeka modelleri ve araçları, yeni programlama dilleri, teknoloji
- Dil: Türkçe
- Süre: 9-11 dakika, 16:9, 1920x1080

Boş kalan ad varsa videoyu durdurma. Ekrana o adı yazma ve sonunda kullanıcıya hatırlat. `assets` klasörünü açamıyorsan resimleri kullanıcıdan iste. Kendin yeni bir ejderha uydurma, çünkü her videoda farklı görünen ejderha kanalın yüzü olamaz.

## Çalışma sırası

Kullanıcı ses kaydı verdiyse 3. adımdan başla. Sadece konu verdiyse 1. adımdan başla.

1. **Araştır.** Konunun resmi kaynağını bul (şirketin duyurusu, dilin kendi sitesi, belgeler). Her sayı ve iddia için kaynağı not et.
2. **Senaryoyu yaz, kullanıcıya ver.** Kullanıcı okuyup kendi sesiyle kaydeder. Kendi sesinin kopyasını araçta kurduysa onu kullan. Kullanıcıya sormadan hazır bir robot sesi koyma, çünkü bu kanalın en kişisel parçası ses.
3. **Sesi çözümle.** Kaydı zaman damgalı yazıya çevir. Uzun boşlukları, tekrarları ve dil sürçmelerini kes. Bundan sonra bütün zamanlamalar sese göre yapılır.
4. **Sahne listesini çıkar.** Aşağıdaki tabloyu doldur.
5. **Görselleri üret, videoyu kur.**
6. **Son kontrolü yap**, eksikleri düzelt, sonra teslim et.

Araç bu adımlardan birini yapamıyorsa atladığını açıkça söyle.

## Senaryo

Konuşma hızı dakikada yaklaşık 150 kelimedir. 10 dakika için 1400-1600 kelime yaz.

| Bölüm | Süre | Kelime | İçinde ne var |
|---|---|---|---|
| Giriş | 0:00-0:40 | 100 | En çarpıcı olay, sonuç ya da soru |
| Kısaca nedir | 0:40-1:20 | 100 | Konuyu hiç bilmeyene tek örnekle anlatım |
| Ana bölümler | 1:20-8:10 | 1025 | Her biri 40-75 saniye süren 6-8 parça |
| Diğer taraf | 8:10-9:10 | 150 | Eksikler, itirazlar, kime göre değil |
| Benim kararım | 9:10-10:00 | 125 | Net görüş ve yorumlara tek soru |

**Giriş.** İlk cümle olayın kendisi olsun. "Merhaba arkadaşlar, kanalıma hoş geldiniz" ile başlama, çünkü izleyici ilk saniyelerde karar verir. Girişin sonunda videonun sonuna bir söz bırak: "Sonunda ben hangisini kullanıyorum, onu da söyleyeceğim."

**Ana bölümler.** Her bölüm tek bir soruya cevap verir. Bölümü, bir sonrakini merak ettiren bir cümleyle bitir. Örnek: "Hız tamam. Peki hata verince ne oluyor?"

**Dil.** Bir arkadaşına anlatır gibi yaz.

- Cümleler ortalama 5-8 kelime olsun. Uzun cümleyi ikiye böl.
- Yabancı terimi ilk geçtiği yerde günlük bir örnekle açıkla. Örnek: "Token dediğimiz şey, yapay zekanın okuduğu lokma. Kelimeyi bütün yutmuyor, lokma lokma yiyor."
- Büyük sayıyı tanıdık bir şeyle karşılaştır.
- Espri konudan çıksın. 10 dakikada 3-5 tane yeter.
- Yüksek sesle okununca takılan cümleyi değiştir.

**Kullanıcının kendi görüşü.** Senaryoda 2-3 yere `[SENİN YORUMUN: ...]` koy ve oraya ne söyleyebileceğini sor. "Dün gece denedim", "bir haftadır kullanıyorum" gibi cümleleri ancak kullanıcı gerçekten yaptıysa yaz. Test sonucu, sayı ve alıntı uydurma. İzleyici bir kez yakalarsa kanala güveni biter.

## Video türleri

Konuya uyan iskeleti seç. Arka arkaya iki videoda aynı türü kullanmamaya çalış.

- **Haber:** ne oldu, neden önemli, kim ne diyor, bizi nasıl etkiler, benim kararım.
- **Yarış:** aynı görevi birkaç yapay zekaya ver. Kurallar, yarışmacılar, tek tek denemeler, puan tablosu, sürpriz sonuç.
- **Yeni dil:** hangi derdi çözüyor, kurulum, ilk program, aynı işin eski dildeki hali, iyi ve kötü yanları, kim öğrenmeli.
- **Büyük soru:** "Yapay zeka işimizi alır mı?" gibi. Fikir, kısa geçmişi, iki taraf, benim durduğum yer.

Yeni dil videolarında her seferinde aynı küçük programı yaz. Böylece izleyici diller arasında gerçek bir karşılaştırma görür.

## Ekranda ne olacak

Temel kural: ses neyi söylüyorsa ekran onu göstersin. "Yavaşladı" deniyorsa yavaşlayan bir şey, "üç kat" deniyorsa üç katı görünsün.

- Görüntü ortalama 4-6 saniyede bir değişsin. Yeni görsel gerekmiyorsa aynı sahnede yakınlaş, bir parça ekle ya da yazıyı değiştir.
- Sahne türlerini karıştır: minyatür sahne, büyük yazı, sayı ya da grafik, ekran kaydı, kaynak ekran görüntüsü. Aynı tür üst üste üçten fazla gelmesin.
- Üretilen sahneler ejderhayla aynı dünyadan olsun: el yapımı minyatür maket, kil, ahşap, kumaş ve kağıt dokusu, yumuşak stüdyo ışığı. Ejderha elle yapılmış bir figür gibi durduğu için düz çizgi film sahnesinde yabancı kalır. Bu görünüm kanalı benzerlerinden de ayırır.
- Soyut konuyu nesneye çevir. Sınır için kapı, yarış için pist, hafıza için defter gibi.
- Araç, kod ya da site anlatılırken gerçek ekran kaydı kullan. Önemli yere yakınlaş, gerisini hafif karart.
- Yeni bölüme geçerken 1-2 saniyelik kısa bir bölüm başlığı göster.

**Yazılar.**

- Ekranda aynı anda 1-5 kelime olsun. Söylenen cümlenin tamamını yazma, sadece anahtar kelimeyi ya da sayıyı yaz.
- Yazı, kelime söylendiği anda gelsin.
- Yazıyı görselin içine ürettirme, kurguda üstüne ekle. Görsel üreten modeller Türkçe harfleri bozar. ı, İ, ş, ğ, ç, ö, ü harflerini tek tek kontrol et.
- Altyazı koyulacaksa ortada altta dursun, en fazla iki satır olsun ve sol alt köşeye girmesin.

**Renkler.** Ejderha çok açık renkli: buz mavisi, kırık beyaz, krem boynuz. Krem, beyaz ve açık mavi zeminde kaybolur. Bu yüzden arka planlar dolgun ve sıcak olsun: kayısı, hardal, kiremit, gül kurusu. Gergin konularda koyu mor ya da koyu kahve kullan. Açık zemin şartsa ejderhanın arkasına yumuşak, koyu bir gölge koy. Vurgu rengi ateş turuncusudur, turuncu zeminde vurguyu beyaz yap. Bütün videoda aynı kalın, düz yazı tipini kullan.

## Mavi ejderha

Ekranın normal hali ejderhasızdır. Ejderha ara sıra çıkar, tepkisini verir ve tamamen kaybolur. Onu logo ya da sunucu gibi köşede sürekli tutma, çünkü hep duran karakter videoyu ucuz gösterir ve bir süre sonra kimse ona bakmaz.

**Nasıl biri**

Elle yapılmış figür görünümünde, uzun gövdeli bir doğu ejderhası. Yüzü ve yelesi buz mavisi, pulları kırık beyaz, gözleri mavi. Geyik boynuzu gibi krem boynuzları, beyaz kaşları, beyaz keçi sakalı ve ip sarılmış gibi duran uzun kıvrık bıyıkları var. Dört ayaklı. Kanadı yok, kanat ekleme.

**Hazır resimler** (PNG olanların arka planı şeffaf)

| Dosya | Ne zaman |
|---|---|
| `assets/saskin.png` | Şaşırtıcı sayı ya da sonuç, kötü haber |
| `assets/gulme.png` | Komik an, iyi haber |
| `assets/anlatma.png` | Çok önemli bilgi. İstersen ağzının önüne kısa bir alev efekti ekle, anahtar kelime vurgu rengine dönsün |
| `assets/supheli.png` | Kesinleşmemiş söylenti. İstersen burnundan ince bir duman çıkar |
| `assets/dusunme.png` | Zor soru, izleyiciye sorulan soru |
| `assets/alayci.png` | Saçma hata, "ben demiştim" anı |
| `assets/kapak-portre.png` | Kapakta büyük yüz |
| `assets/tam-boy.png` | Kapakta ya da kapanışta tüm gövde |
| `assets/referans-acilar.jpg`, `assets/referans-ifadeler.jpg` | Yeni resim üretirken örnek |

Videoda önce hazır resimleri kullan. Aynı ifadeyi üst üste iki kez gösterme.

**Yer ve boyut**

- Çıktığı anlarda yeri sol alttır. Soldan yaklaşık 40 piksel boşluk bırak, alttan boşluk bırakma. Boynu resmin altında kesik bittiği için ekranın alt kenarından çıkıyormuş gibi durmalı.
- Resmin yüksekliği 1080p için 320-360 piksel. Boynuz ve bıyık yer kapladığından daha küçük olursa yüz ifadesi telefonda okunmaz.
- Hazır ifadeler sağa, yani ekranın içine bakar. Ters çevirme, yoksa ekranın dışına bakar.
- Altyazının, kodun ya da önemli bir yazının üstüne gelmesin. Sol altta önemli bir şey varsa o an ejderhayı gösterme.

**Ne zaman**

- 10 dakikada sadece 5-8 kez, her seferinde 2-3 saniye. Toplamda 25 saniyeyi geçmesin.
- İki görünme arasında en az 40 saniye olsun. Aralar eşit olmasın, yoksa saat gibi çıktığı belli olur. Bir bölümde hiç çıkmaması normaldir.
- Ölçü şu: izleyicinin yüzü bu cümlede değişir mi? Değişmezse ejderha gelmesin.
- Şaşırtıcı kelimeden hemen sonra gelsin. Önce gelirse sürprizi bozar.
- Alttan hızlıca çıksın, bir iki derece sallanıp dursun, sonra aşağı inip ekrandan tamamen çıksın. Girişte kısa ve hafif bir ses olabilir.

**Yeni ifade gerekirse**

Hazır resimlerde olmayan bir ifade (endişeli, alev üfleyen, uykulu gibi) gerekiyorsa iki referans resmini de ver ve şu istemi kullan. Sadece köşeli parantezin içini değiştir:

`Same dragon character as in the reference images, identical antlers, white eyebrows, goat beard, thread-wrapped whiskers, ice-blue mane, off-white scales, blue eyes, no wings. Handmade sculpted figure look, soft studio light. Head and neck, three-quarter view facing right. Expression: [worried, eyes wide, looking sideways]. Plain solid green background, no text.`

Yeşil arka planı sil, `assets` içindeki bir resimle yan yana koyup karşılaştır. Boynuz, göz ya da renk farklıysa kullanma, yeniden üret.

## Kanala özel işaretler

- **Ateş mi, duman mı?** Resmi kaynağı olan bilgi "ATEŞ", doğrulanmamış söylenti "DUMAN" etiketi alır. Teknoloji haberlerinin çoğu söylenti olduğu için bu ayrım kanalı güvenilir kılar.
- **Alev puanı.** Denenen her araç ya da dil sonunda 1-5 alev alır. Puanı kullanıcı verir. Sen sadece öner ve nedenini tek cümleyle yaz.
- **Seviye.** Yeni dil ve araç videolarında zorluğu göster: Yumurta (yeni başlayan), Yavru (biraz bilen), Ejderha (ileri).

Bunları konuya uyduğunda kullan. Hepsini her videoya sıkıştırma.

## Ses ve müzik

- Konuşma her zaman önde olsun. Müzik, ses varken zor fark edilecek kadar kısık kalsın.
- En önemli cümlede müziği bir an kes. Sessizlik, efektten daha çok dikkat çeker.
- Efektleri az kullan: yazı gelişi, geçiş, ejderhanın girişi.
- Sadece kullanım hakkı olan müzik ve efekt kullan, adlarını açıklamaya yaz.

## Sahne listesi

Videoyu kurmadan önce bütün videoyu bu tabloya dök. Aşağıdaki satırlar sadece biçim örneğidir.

| Zaman | Ses | Ekran | Ekran yazısı | Ejderha |
|---|---|---|---|---|
| 0:00-0:04 | Aynı soruyu dört yapay zekaya sordum. | Dört kürsü, ışıklar sırayla yanıyor | AYNI SORU | - |
| 0:04-0:08 | Üçü cevap verdi. Biri özür diledi. | Son kürsünün ışığı sönüyor | ÖZÜR DİLEDİ | 0:07-0:10 güler |
| 0:08-0:13 | Peki hangisi doğru söyledi? | Üç cevap kağıdı yan yana, yakınlaşma | HANGİSİ DOĞRU? | - |

## Kapak ve başlık

- Kapakta 2-3 büyük kelime, tek fikir ve büyük bir ejderha olsun. Ejderhanın yüzü videonun duygusunu versin. `kapak-portre.png` ve `tam-boy.png` sola bakar, bu yüzden ejderhayı sağa, yazıyı sola koy. Mavi ya da açık renkli zemin kullanma.
- Kapak telefonda küçücükken de okunmalı. Sağ alt köşeye yazı koyma, YouTube oraya süreyi yazar.
- Başlık kapaktaki yazıyı tekrar etmesin, tamamlasın. Kapakta "ÖZÜR DİLEDİ" yazıyorsa başlık "4 Yapay Zekaya Aynı Soruyu Sordum" olabilir.
- Üç başlık ve iki kapak fikri öner. Videoda olmayan bir şeyi vaat etme.

## Shorts

Videodan 2-3 tane 30-50 saniyelik dikey parça çıkar. Tek başına anlaşılan anları seç. Dikey videoda YouTube'un yazıları alt kısmı kapatır, bu yüzden ejderhayı yine solda tut ama ekranın alt üçte birinin üstüne al. Orada boynunun kesik ucu görünmesin diye onu bir yazı bandının ya da panelin arkasından çıkar.

## Özgün kalma

YouTube, şablondan çıkmış gibi görünen ve birbirinin aynısı olan yapay zeka videolarına para kazandırmıyor. Bu yüzden sabit kalan ve değişen şeyleri ayır.

- **Sabit:** ejderha, ses, yazı tipi, vurgu rengi, ateş ve duman işaretleri.
- **Her videoda değişen:** giriş biçimi, video türü, sahne fikirleri, arka plan renkleri, bölüm sayısı, espriler.
- Başka kanalların karakterini, senaryosunu, kapağını ya da başlığını kopyalama. Limon ya da maymun karakter kullanma.
- Gerçek bir kişinin söylemediği sözü ona söyletme, sahte görüntüsünü yapma.
- Gerçek sanılabilecek yapay zeka görüntüsü varsa, yüklerken YouTube'daki yapay içerik kutusunun işaretlenmesi gerektiğini kullanıcıya hatırlat.

## Son kontrol

Teslimden önce videoyu baştan sona izle ve şunlara bak:

- Süre 9-11 dakika mı, ses ile görüntü uyumlu mu?
- İlk 10 saniyede konu belli mi?
- 8 saniyeden uzun hareketsiz kalan sahne var mı?
- Türkçe harfler ve özel adlar doğru mu?
- Ejderha hep aynı karakter mi, zeminden seçiliyor mu?
- Ejderha en fazla 8 kez, kısa kısa mı göründü? Arada ekrandan tamamen çıktı mı?
- Ejderha bir yazıyı kapatıyor mu, boynunun kesik ucu görünüyor mu?
- Her sayının kaynağı var mı, söylentiler "DUMAN" diye ayrılmış mı?
- `[SENİN YORUMUN]` boşlukları doldu mu?

## Teslim

1. Video dosyası (araç üretemiyorsa senaryo ve sahne listesi)
2. Üç başlık, iki kapak fikri ya da hazır kapak
3. Açıklama: iki cümlelik özet, 0:00 ile başlayan bölümler, kaynak bağlantıları, müzik adları
4. Sabitlenecek yorum: izleyiciye tek bir soru
5. Shorts parçaları
6. Kullanıcının karar vermesi ya da kontrol etmesi gereken şeyler
