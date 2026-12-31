# Webtoon Çeviri

Webtoon bölümlerini telefonda Türkçeye çevirip okutan Android uygulaması. Bölümü telefon indirir, balonlardaki yazıyı okur, Google Gemini ile çevirir ve balonların içine yazar. Bilgisayar gerekmez. Android 10 ve üstünü kullanan 64 bit telefonlarda çalışır.

Çevirirken internet gerekir, okurken gerekmez. Bölümleri çevirmeden, sitedeki diliyle de okuyabilirsin.

**[Son sürümü indir](https://github.com/Dengesiz-goodname/webtoon-ceviri/releases/latest/download/webtoon-ceviri.apk)** · [Bu sürümde neler var](https://github.com/Dengesiz-goodname/webtoon-ceviri/releases/latest)

## 1. Uygulamayı kur ya da güncelle

**İlk kez kuruyorsan**

1. Telefonda şu bağlantıya dokun: **[webtoon-ceviri.apk indir](https://github.com/Dengesiz-goodname/webtoon-ceviri/releases/latest/download/webtoon-ceviri.apk)**
2. Dosyayı aç ve **Yükle**'ye bas. Uygulama mağazada olmadığı için telefon önce uyarır, bu kaynaktan yüklemeye izin ver.

**Uygulama zaten varsa**

1. Eski uygulamayı **silme**. Aynı bağlantı hep son sürümü verir, yeni dosyayı indir.
2. Dosyayı aç. Telefon "Bu uygulamayı güncellemek istiyor musunuz?" diye sorar, **Güncelle**'ye bas.
3. Kitaplığın, bölümlerin ve ayarların durur. Kurulu sürüm **Daha fazla → Ayarlar**'ın altında yazar.

## 2. Ücretsiz çeviri anahtarını al

Çeviriyi Google Gemini yapar. Herkes **kendi** anahtarını alır: ücretsizdir, kart gerekmez, bir kez yapılır. Yalnızca orijinalini okuyacaksan bu adımı atla.

1. Uygulamayı ilk açtığında **Kitaplık**'ta çıkan **Ücretsiz anahtar al**'a bas (aynı düğme **Daha fazla → Ayarlar → Çeviri**'de de var). Tarayıcıda [Google AI Studio](https://aistudio.google.com/apikey) açılır.
2. Google hesabınla giriş yap, çıkarsa kullanım koşullarını kabul et. Google bazı hesaplardan ek doğrulama ister.
3. **Create API key** (API anahtarı oluştur) düğmesine bas. Proje sorarsa yeni bir proje oluştur.
4. Oluşan uzun yazıyı **kopyala**.
5. Uygulamaya dön, **Anahtarı buraya yapıştır** kutusuna yapıştır ve **Kaydet**'e bas.
6. **Çeviri anahtarı kayıtlı** yazınca tamamdır. Hata verirse bir dakika bekleyip yeniden dene: yeni anahtar hemen etkinleşmeyebilir.

Anahtarını kimseyle paylaşma: başkası kullanırsa senin günlük ücretsiz hakkın harcanır.

## 3. Gözat'a Keiyoushi'yi ekle

Siteler uygulamayla gelmez. Keiyoushi, Mihon'un da kullandığı uzantı deposudur; adresini bir kez girince siteleri listeden eklersin.

1. Alttaki **Gözat** sekmesini aç.
2. Şu adresi kopyala ve **Depo adresi** kutusuna yapıştır:

   ```
   https://raw.githubusercontent.com/keiyoushi/extensions/repo/index.pb
   ```

3. **Depoyu ekle**'ye bas ve site listesinin gelmesini bekle.
4. **Site ekle** bölümünde **Site ara** kutusuna okuduğun sitenin adını yaz (örneğin MangaDex ya da Webtoons.com).
5. Sitenin yanındaki **Ekle**'ye bas, çıkan soruyu da **Ekle** ile onayla.
6. Site artık **Eklenen siteler**'de. İstediğin kadar site ekleyebilirsin.

Adres kabul edilmezse eksik kopyalanmadığına ve internetin açık olduğuna bak. Yanlış depo eklediysen **Site ekle** listesinin en altındaki **Depoyu değiştir**'e bas.

## 4. Bölüm çevir ve oku

1. **Gözat → Eklenen siteler**'den siteyi aç, seriyi ara ve seç.
2. Bölümleri işaretle, **Çevir**'e bas. Ne durumda olduğu **Daha fazla → İşlemler**'de görünür.
3. Biten bölüm **Kitaplık**'ta durur, internetsiz okunur.

Çevirmeden okumak için bölümün yanındaki **Orijinali oku**'ya bas: anahtar gerekmez, günlük hakkın harcanmaz.

Sitesi listede yoksa **Daha fazla → Site**'de siteyi aç, bölüme gir ve **Bu bölümü çevir**'e bas.

## 5. Yeni bölümleri takip et

1. **Gözat**'ta seriyi aç ve kalbe (**Kitaplığa ekle**) bas.
2. Yeni bölümleri **Yeniler** sekmesinde gününe göre sıralanır. Sekmenin üstündeki sayı henüz bakmadıklarını gösterir.
3. İstediğin bölümde **Çevir**'e bas.

Uygulama yeni bölümlere açılınca ve arka planda birkaç saatte bir bakar. Hemen bakmak için **Kitaplık**'ı aşağı çek.

## Öteki özellikler

- **Devam et:** serinin sayfasında sağ altta durur, kaldığın bölümü açar.
- **Serinin adına dokun:** eklediğin bütün sitelerde İngilizcesi ve öteki adlarıyla da aranır. **Kapağa dokun:** büyür, paylaşabilir ya da galeriye kaydedebilirsin.
- **Geçmiş:** son okuduklarının listesi.
- **Kitaplık**'ın üstündeki süzgeç düğmesi serileri süzer ve sıralar. Kapağın sol üstündeki sayı okunmamış bölüm sayısıdır.
- Bir bölüme **basılı tut:** okundu ya da okunmadı yap, çevir, sil.
- Okurken **ortaya dokun:** sayfa sürgüsü, otomatik kaydırma, karartma ve gece filtresi çıkar. Sayfaya basılı tutunca paylaşılır ya da galeriye kaydedilir.
- **Yedek:** **Daha fazla → Veri ve depolama → Yedek al**. Çevrilmiş bölümler ve anahtar yedeğe girmez.
- **Mihon'dan geçiyorsan:** Mihon'da **Daha çok → Veri ve depolama → Yedek oluştur**, burada **Daha fazla → Veri ve depolama → Mihon yedeğini seç**. Serilerin, okuduğun bölümler ve kaldığın yerler gelir; hangi siteleri eklemen gerektiğini uygulama yazar.

## Sorun çıkarsa

| Sorun | Çözüm |
| --- | --- |
| Telefonda iki Webtoon Çeviri görünüyor | Çoğu zaman tek uygulamadır: telefonlar son kullandığını ya da önerdiğini ayrı bir satırda bir kez daha gösterir. Telefonun **Ayarlar → Uygulamalar** listesine bak, orada bir taneyse sorun yok. Orada da iki taneyse biri telefonun uygulama klonu olabilir. Kitaplığının hangisinde olduğuna bakmadan silme. |
| Telefon uygulamanın uyumlu olmadığını söylüyor, kurulmuyor | Telefon Android 10'dan eski ya da 32 bit olabilir. Bazı uygun fiyatlı telefonlar yeni Android'de de 32 bittir; uygulama bunlara kurulmaz. |
| "Bu sayfada bölüm görseli bulunamadı" | Bölümün kendi sayfasında mısın? Sayfa yavaş yükleniyorsa biraz kaydırıp tekrar bas. Görselleri korumalı çizen siteler desteklenmez. |
| "Site robot olmadığını görmek istiyor" | Kontrol ekranın altında küçük bir pencerede açılır; çoğu zaman kendiliğinden geçer, kutu çıkarsa dokun. Pencere açılmadıysa **Siteyi aç**'a bas. İznin ne kadar süreceğini site belirler. |
| Site yalnızca VPN ile açılıyor | Uygulama VPN'siz açmayı da dener ama her operatörde işe yaramayabilir. Site adres değiştirdiyse **Gözat → Siteleri güncelle**'ye bas. |
| "Site bu bölümün görsellerini vermedi" | Bölüm kilitli ya da yalnızca üyelere açık olabilir. **Siteyi aç**'a bas, site isterse kendi hesabınla giriş yap ve **Geri**'ye bas. |
| Uygulama kapanınca çeviri duruyor | vivo, Xiaomi, Oppo gibi telefonlar arka plandaki işi durdurabilir. Uygulamayı yeniden açınca kaldığı yerden sürer. |
| "Google'ın çeviri sunucusu şu an yanıt veremiyor" | Ücretsiz sunucu yoğun. Biraz sonra **Tekrar dene**'ye bas. |
| Çeviri çok yavaş | **Daha fazla → Ayarlar → Çeviri**'de **Günde çok bölüm**'ü seç, daha hızlı yanıt verir. |
| "Bugünkü ücretsiz çeviri hakkı doldu" | Yarın tekrar dene ya da **Daha fazla → Ayarlar → Çeviri**'den öteki modeli seç. |

## Bilmen gerekenler

- Yazıyı telefondaki Google ML Kit okur. Görseller telefondan çıkmaz; yalnızca okunan metin ve açtığın serilerin adı ve tanıtımı Gemini'ye gider. ML Kit Google'a kullanım istatistiği yollar.
- Serinin tanıtımı da Türkçe gösterilir; her tanıtım bir kez çevrilir ve günlük haktan bir istek harcar.
- Uzantılar başkalarının yazdığı programlardır ve uygulamanın içinde çalışır; yalnızca güvendiğin deponun adresini ekle. 18+ uzantılar listede görünmez.
- Kişisel okuma içindir. Çevirdiğin bölümleri yayımlama; sevdiğin serileri resmî sitelerinden destekle.
