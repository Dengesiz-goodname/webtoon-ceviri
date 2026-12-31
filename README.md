# Webtoon Çeviri

Webtoon bölümlerini telefonda Türkçeye çevirip okutan Android uygulaması. Bölümü telefon indirir, balonlardaki yazıyı okur, Google Gemini ile çevirir ve balonların içine yazar. Bilgisayar gerekmez. Android 10 ve üstünde çalışır.

Çevirirken internet gerekir, okurken gerekmez.

## 1. Uygulamayı kur

1. Telefonda şu bağlantıya dokun: **[webtoon-ceviri.apk indir](https://github.com/Dengesiz-goodname/webtoon-ceviri/releases/latest/download/webtoon-ceviri.apk)**
2. Dosyayı aç ve **Yükle**'ye bas. Uygulama mağazada olmadığı için telefon önce uyarır, bu kaynaktan yüklemeye izin ver.
3. Yeni sürümü eskisini silmeden üstüne kur; kitaplığın durur.

## 2. Ücretsiz çeviri anahtarını al

Çeviriyi Google Gemini yapar. Herkes **kendi** anahtarını alır: ücretsizdir, kart gerekmez, bir kez yapılır.

1. Uygulamayı ilk açtığında **Kitaplık**'ta çıkan **Ücretsiz anahtar al**'a bas (aynı düğme **Ayarlar**'da da var). Tarayıcıda [Google AI Studio](https://aistudio.google.com/apikey) açılır.
2. Google hesabınla giriş yap, çıkarsa kullanım koşullarını kabul et. Google bazı hesaplardan ek doğrulama ister.
3. **Create API key** (API anahtarı oluştur) düğmesine bas. Proje sorarsa yeni bir proje oluştur.
4. Oluşan uzun yazıyı **kopyala**.
5. Uygulamaya dön, **Anahtarı buraya yapıştır** kutusuna yapıştır ve **Kaydet**'e bas.
6. **Çeviri anahtarı kayıtlı** yazınca tamamdır. Hata verirse bir dakika bekleyip yeniden dene: yeni anahtar hemen etkinleşmeyebilir.

Anahtarını kimseyle paylaşma: başkası kullanırsa senin günlük ücretsiz hakkın harcanır.

## 3. Kaynaklar'a Keiyoushi'yi ekle

Siteler uygulamayla gelmez. Keiyoushi, Mihon'un da kullandığı uzantı deposudur; adresini bir kez girince siteleri listeden eklersin.

1. Alttaki **Kaynaklar** sekmesini aç.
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

1. **Kaynaklar → Eklenen siteler**'den siteyi aç, seriyi ara ve seç.
2. Bölümleri işaretle, **Çevir**'e bas. Ne durumda olduğu **İşlemler**'de görünür.
3. Biten bölüm **Kitaplık**'ta durur, internetsiz okunur.

Sitesi listede yoksa **Site** sekmesinde siteyi aç, bölüme gir ve **Bu bölümü çevir**'e bas.

**Türkçe tanıtımlar:** Kaynaklar'da açtığın serinin konusu Türkçe gösterilir. Her tanıtım bir kez çevrilir ve günlük ücretsiz Gemini hakkından bir istek harcar.

## 5. Yeni bölümleri takip et

1. **Kaynaklar**'da seriyi aç ve kalbe bas. Seri kitaplığına eklenir.
2. Yeni bölümleri **Yeniler** sekmesinde gününe göre sıralanır.
3. Okumak istediğin bölümde **Çevir**'e bas.

**Yeniler** sekmesinin üstündeki sayı, henüz görmediğin yeni bölümleri gösterir. Sekmeye bakınca silinir.

Yeni bölümler yalnızca Kaynaklar'dan eklediğin serilerde aranır. **Site** sekmesinden çevirdiğin seriler burada çıkmaz.

## Sorun çıkarsa

| Sorun | Çözüm |
| --- | --- |
| "Bu sayfada bölüm görseli bulunamadı" | Bölümün kendi sayfasında mısın? Sayfa yavaş yükleniyorsa biraz kaydırıp tekrar bas. Görselleri korumalı çizen siteler desteklenmez. |
| "Site robot olmadığını görmek istiyor" | **Siteyi aç**'a bas, kontrolü geç, geri dönüp **Tekrar dene**'ye bas. |
| Uygulama kapanınca çeviri duruyor | vivo, Xiaomi, Oppo gibi telefonlar arka plandaki işi durdurabilir. Uygulamayı yeniden açınca kaldığı yerden sürer. |
| "Bugünkü ücretsiz çeviri hakkı doldu" | Yarın tekrar dene ya da **Ayarlar**'dan öteki modeli seç. |

## Bilmen gerekenler

- Yazıyı telefondaki Google ML Kit okur. Görseller telefondan çıkmaz; yalnızca okunan metin ve açtığın serilerin tanıtımı Gemini'ye gider. ML Kit Google'a kullanım istatistiği yollar.
- Uzantılar başkalarının yazdığı programlardır ve uygulamanın içinde çalışır; yalnızca güvendiğin deponun adresini ekle.
- Kişisel okuma içindir. Çevirdiğin bölümleri yayımlama; sevdiğin serileri resmî sitelerinden destekle.
