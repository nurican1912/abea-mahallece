# Mahallece

**Mahallece: Afet Risk Azaltma Gönüllü Ağı** projesinin tek sayfalık sitesi.
Avrasya Tüneli ile Afet Bilinci Eğitim ve Araştırma Derneği'nin iş birliğiyle yürütülen proje için hazırlandı.
Ana siteden (`abea-web`) bağımsızdır; kendi deposu ve kendi yayını vardır.

## Nasıl çalışır

Düz HTML, CSS ve biraz JavaScript. Derleme adımı ve kurulacak paket yok.

Bilgisayarda açmak için klasörde:

```
python -m http.server 4100
```

Sonra tarayıcıda `http://localhost:4100`.

Yayın: Vercel bu depoyu olduğu gibi yayınlar (ayar gerekmez). `main` dalına gönderilen her değişiklik kendiliğinden yayına girer.

## Nerede ne var

| Dosya | İçerik |
|---|---|
| `index.html` | Sayfanın tamamı: metinler, bölümler, sorular, logolar |
| `assets/css/style.css` | Görünüm. Renkler en üstte (`:root`) tanımlı, Mahallece logosundan alındı |
| `assets/js/main.js` | Formun sayfa içinde açılması, bölümlerin belirmesi |
| `assets/img/` | Mahallece logosu, Avrasya Tüneli logosu, sekme ikonu, paylaşım önizleme görseli |

Metinler `Mahallece WEB içerik.docx`ten (5 Aralık 2026) kelimesi kelimesine alındı. Sayfa artık
YOTA Temel Eğitimi'ne (11 Ocak 2027 Pazartesi, 13.00–16.00) çağrı yapar. Eğitim yeri kesinleşti:
Kandilli Rasathanesi, Çengelköy. Son başvuru 8 Ocak 2027.

Logonun orijinal dosyası olmadığından Mahallece logosu (`mahallece-logo.svg`) eldeki en büyük
görselden (1600 px) vektöre çevrildi: şekiller kenar izlemeyle çizildi, halkaların renkleri görselden
açı açı ölçüldü; kaynakla şekil örtüşmesi %99. Yatay sürümde aynı simge ve aynı "mahallece" yazısı
yeni yatay görseldeki ölçülerle yan yana dizildi. Vektör olduğu için her ekranda nettir.
Tasarımcının orijinal dosyası gelirse onunla değiştirilmesi en doğrusudur.

"Aklınıza Takılabilecek Sorular" bölümü tarayıcının kendi açılır kutusuyla (`<details>`) yapıldı;
JavaScript olmadan da çalışır, JavaScript varsa `main.js` cevabı yumuşakça açıp kapatır (ana sitedeki
açılır panelle aynı süre ve eğri). Görünüm ana sitenin kart dilini izler: bej zemin, beyaz kartlar,
açık soruda turkuaz halka ve alt çizgi. Yeni soru eklemek için `index.html`'de bir
`<details class="faq__item">` bloğu kopyalanıp metni değiştirilir.

## Gönüllü başvuru formu

Form Jotform'da durur (`form.jotform.com/263355999689990`) ve sayfanın içinde bir çerçevede açılır; ziyaretçi siteden çıkmaz.

- Form ancak "Eğitime Katıl" / "Başvuru formunu aç" butonuna basılınca yüklenir.
- Formdaki her değişiklik Jotform'da yapılır; sitede kendiliğinden görünür.
- Başka bir form bağlanacaksa `assets/js/main.js` içindeki `FORM_ID` ve `index.html`'deki `form.jotform.com/...` bağlantıları değiştirilir.
- `…/#basvuru` adresi sayfayı form açık olarak getirir.

## Yayına alırken

Site şu an demo olduğu için arama motorlarına kapalı. Yayına alırken:

1. `index.html` içindeki `<meta name="robots" content="noindex, nofollow">` satırı silinir.
2. `robots.txt` içindeki `Disallow: /` satırı `Allow: /` yapılır.
3. ✅ (Aralık 2026) Alan adı bağlandı: `https://mahallece.afetbilinci.org`. Vercel'de projeye eklendi;
   Natro DNS'inde `mahallece` CNAME kaydı Vercel'in verdiği adresi gösteriyor. Sertifikayı Vercel kendisi yeniler.
   Natro'daki diğer kayıtlara (ana alan adı, www, e-posta MX/SPF) dokunulmamalı.
4. ✅ `og:image` (paylaşım önizleme görseli) yeni alan adını gösteriyor; adresi tam yazılmak zorundadır.
