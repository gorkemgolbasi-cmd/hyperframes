# rmgbuyukbeden.com — SEO düzeltmeleri (panelden yapılacaklar)

Hepsi Ticimax panelindeki özel kod alanında ya da tema/ayar ekranlarında. Ticimax API'si bunlara erişemiyor.

---

## 1) Kargo + iade yapısal verisi (madde 2)

Paneldeki özel kodda `RMG-ORGANIZATION-SCHEMA` yorumuyla başlayan bloğu bul ve **tamamını** aşağıdakiyle değiştir.
Değişenler: `taxID`, `contactPoint` ve iade politikası (`hasMerchantReturnPolicy`) eklendi. Bilgiler sitedeki "İade / Değişim / Kargo" sayfasından alındı: 14 gün, Aras Kargo ile ücretsiz iade, tam para iadesi.

```html
<!-- RMG-ORGANIZATION-SCHEMA: firma + iade politikasi yapisal verisi (guncelleme: 30 Kasim 2026) -->
<script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@type": "Organization",
    "@id": "https://www.rmgbuyukbeden.com/#organization",
    "name": "RMG Büyük Beden",
    "alternateName": "RMG",
    "legalName": "Gölbaşı Tekstil Triko Konfeksiyon San. ve Tic. Ltd. Şti.",
    "taxID": "4070238796",
    "url": "https://www.rmgbuyukbeden.com/",
    "logo": "https://static.ticimax.cloud/6601/uploads/images/logo.png",
    "description": "RMG Büyük Beden, 44-58 beden aralığında kadın giyim üreten ve satan bir markadır. 1983'ten beri hazır giyimde faaliyet gösteren Gölbaşı Tekstil'in markası olan RMG, 1998'den bu yana elbise, abiye, bluz, pantolon, triko ve dış giyim modellerini büyük beden vücut ölçülerine göre hazırlanan özel kalıplarla İstanbul Güngören'deki kendi atölyesinde üretir ve aracısız olarak online satar.",
    "foundingDate": "1983",
    "email": "siparis@rmgbuyukbeden.com",
    "telephone": "+90-212-507-90-52",
    "address": {
      "@type": "PostalAddress",
      "streetAddress": "M.Nesih Özmen Mh. Sedir Sk. No:25/2",
      "addressLocality": "Güngören",
      "addressRegion": "İstanbul",
      "addressCountry": "TR"
    },
    "contactPoint": {
      "@type": "ContactPoint",
      "telephone": "+90-212-507-90-52",
      "email": "siparis@rmgbuyukbeden.com",
      "contactType": "customer service",
      "availableLanguage": "tr"
    },
    "hasMerchantReturnPolicy": {
      "@type": "MerchantReturnPolicy",
      "applicableCountry": "TR",
      "returnPolicyCountry": "TR",
      "returnPolicyCategory": "https://schema.org/MerchantReturnFiniteReturnWindow",
      "merchantReturnDays": 14,
      "returnMethod": "https://schema.org/ReturnByMail",
      "returnFees": "https://schema.org/FreeReturn",
      "refundType": "https://schema.org/FullRefund",
      "merchantReturnLink": "https://www.rmgbuyukbeden.com/iade-degisim-kargo"
    },
    "sameAs": [
      "https://www.instagram.com/rmgbuyukbedencom/",
      "https://www.facebook.com/rmgbuyukbeden/",
      "https://www.youtube.com/channel/UCWvA4r-LAdSnRknGOJCHBFg"
    ]
  }
</script>
```

Yapıştırdıktan sonra https://search.google.com/test/rich-results adresinde ana sayfayı test et.

**Kargo bilgisi:** 1.500 TL üstü ücretsiz, altı 99,90 TL, 24 saatte kargoya verilir. En güvenilir yolu Google Merchant Center > Kargo ve iade ayarlarına girmek. Merchant Center hesabı yoksa Ticimax'a "ürün schema'sına `shippingDetails` eklenebilir mi" diye sor.

---

## 2) Sayfa hızı (madde 3)

Ölçemedim, ama sayfada gereksiz yük olduğu kesin:

1. **X (Twitter) paylaşım butonunu kapat.** Ürün sayfalarında `widgets.js` ve 3 ayrı iframe yüklüyor. Panelde ürün detay ayarlarında sosyal paylaşım / Tweet butonu seçeneğini kapat.
2. **Kullanmadığın uygulama ve scriptleri kaldır.** Ürün sayfasında 143 script var. Panelde ve özel kodda kullanılmayan entegrasyonları (eski piksel, test scriptleri vb.) temizle.
3. Değişikliklerden sonra https://pagespeed.web.dev adresinde mobil skoru ölç.

---

## 3) Paylaşım etiketleri (madde 4)

- **Ana sayfa:** og:title ve og:description eksik. Panelde ana sayfa SEO ayarlarından başlık ve açıklama girildiyse Ticimax bunları og etiketine de basıyor olmalı. Basmıyorsa Ticimax'a sor.
- **Ürün sayfasındaki ikinci og:image:** Özel koddaki `RMG | Varsayılan paylaşım görseli` bloğundan geliyor. Ürün görseli sayfada daha önce geldiği için Facebook ilkini alır, risk düşük. Tamamen temizlemek istersen bu bloğu genel koddan kaldırıp sadece ana sayfaya ekle (panel sayfa bazlı koda izin veriyorsa).

---

## 4) Küçük temizlikler (madde 5)

| Sorun                                    | Nerede                                                               | Ne yapılmalı                                                                                        |
| ---------------------------------------- | -------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| Organization schema iki kez              | Biri Ticimax'ın otomatik bloğu, biri yukarıdaki özel kod             | Panelde Ticimax'ın kendi firma schema'sı kapatılabiliyorsa kapat. Kapatılamıyorsa bırak, zararı yok |
| Beden tablosu görselinde alt yok         | Ürün açıklamasındaki `<img src=".../Buyuk-Beden-Beden-Tablosu.jpg">` | Aşağıdaki küçük scripti özel kodun en altına ekle (tüm ürünlerde tek seferde çözer)                 |
| Galerideki bir görselde alt yok          | Tema                                                                 | Ticimax desteğine bildir                                                                            |
| `/Iletisim` ve `/iletisim` iki ayrı link | Üst menü (usernav) `/Iletisim`, footer `/iletisim`                   | Üst menüdeki linki `/iletisim` yap                                                                  |
| İade sayfası `nofollow`                  | Footer linkinde `rel="nofollow"`, sayfada `robots: index, nofollow`  | İkisini de kaldır, sayfa `index, follow` olsun                                                      |

**Beden tablosu alt metni scripti** (genel özel koda, en alta):

```html
<!-- RMG: beden tablosu gorseline alt metin (30 Kasim 2026) -->
<script>
  document.addEventListener("DOMContentLoaded", function () {
    document.querySelectorAll('img[src*="Beden-Tablosu"]').forEach(function (i) {
      if (!i.getAttribute("alt")) i.setAttribute("alt", "Büyük beden kadın giyim beden tablosu");
    });
  });
</script>
```
