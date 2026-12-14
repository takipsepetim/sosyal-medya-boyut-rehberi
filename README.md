# Sosyal Medya Görsel, Video Boyutları ve Karakter Limitleri Rehberi (2026)

Instagram, TikTok, YouTube ve X (Twitter) için güncel **piksel ölçüleri**, **en-boy oranları**, **video süreleri** ve **metin/karakter sınırlarını** içeren açık kaynak Türkçe referans veri seti.

> Makine tarafından okunabilir JSON sürümü için repodaki [`specs.json`](./specs.json) dosyasını kullanabilirsiniz.

---

## Instagram Boyutları ve Limitleri

| Format | Önerilen Çözünürlük (px) | En-Boy Oranı | Maks. Süre / Limit |
| :--- | :--- | :--- | :--- |
| **Profil Fotoğrafı** | `320 x 320` (önerilen `1080 x 1080`) | `1:1` | Daire kırpma uygulanır |
| **Dikey Gönderi (Feed)** | `1080 x 1350` | `4:5` | Carousel: en fazla 20 görsel |
| **Kare Gönderi (Feed)** | `1080 x 1080` | `1:1` | JPG / PNG |
| **Yatay Gönderi (Feed)** | `1080 x 566` | `1.91:1` | JPG / PNG |
| **Reels & Story** | `1080 x 1920` | `9:16` | Story: 60 sn / Reels: 3 dk |
| **Reels Güvenli Alan** | Üstten `250 px`, alttan `420 px` boşluk | `9:16` | Metin ve buton çakışmasını önler |
| **Biyografi / Açıklama** | Biyografi: `150` krk. / Gönderi: `2.200` krk. | — | Hashtag: 3–5 odaklı etiket önerilir |

---

## TikTok Boyutları ve Limitleri

| Format | Önerilen Çözünürlük (px) | En-Boy Oranı | Maks. Süre / Limit |
| :--- | :--- | :--- | :--- |
| **Dikey Video** | `1080 x 1920` | `9:16` | Uygulama içi: 10 dk / Yükleme: 60 dk |
| **Profil Fotoğrafı** | `200 x 200` (önerilen `500 x 500`) | `1:1` | Daire kırpma uygulanır |
| **Fotoğraf Carousel** | `1080 x 1920` | `9:16` | En fazla 35 görsel |
| **Biyografi / Açıklama** | Biyografi: `80` krk. / Açıklama: `4.000` krk. | — | MP4 veya MOV (H.264) |

---

## YouTube Boyutları ve Limitleri

| Format | Önerilen Çözünürlük (px) | En-Boy Oranı | Maks. Süre / Limit |
| :--- | :--- | :--- | :--- |
| **Standart Video (Full HD)** | `1920 x 1080` | `16:9` | 4K için `3840 x 2160` |
| **YouTube Shorts** | `1080 x 1920` | `9:16` | En fazla 3 dakika |
| **Küçük Resim (Thumbnail)** | `1280 x 720` | `16:9` | Maks. `2 MB` (JPG / PNG) |
| **Kanal Banner (Kapak)** | `2560 x 1440` | `16:9` | Güvenli metin alanı: `1546 x 423 px` |
| **Profil Fotoğrafı** | `800 x 800` | `1:1` | Maks. `4 MB` |
| **Başlık / Açıklama** | Başlık: `100` krk. / Açıklama: `5.000` krk. | — | İlk 60 karakter mobilde kesilmez |

---

## X (Twitter) Boyutları ve Limitleri

| Format | Önerilen Çözünürlük (px) | En-Boy Oranı | Not |
| :--- | :--- | :--- | :--- |
| **Profil Fotoğrafı** | `400 x 400` | `1:1` | Maks. `2 MB` |
| **Kapak Fotoğrafı (Header)** | `1500 x 500` | `3:1` | Maks. `5 MB` |
| **Tekli Gönderi Görseli** | `1600 x 900` | `16:9` | Önizlemede kırpılmaz |
| **Video** | `1920 x 1080` veya `1080 x 1920` | `16:9` / `9:16` | Standart hesap: 140 sn |

---

## İlgili Ücretsiz Araçlar

Bu veri seti **[TakipSepetim](https://www.takipsepetim.com)** ekibi tarafından hazırlanmıştır. İçerik üretiminde kullanabileceğiniz ücretsiz web araçları:

- [Instagram Reels İndirme Aracı](https://www.takipsepetim.com/instagram-reels-indir)
- [Etkileşim Oranı Hesaplama](https://www.takipsepetim.com/etkilesim-orani-hesaplama)
- [YouTube İzlenme Saati Hesaplama](https://www.takipsepetim.com/youtube-izlenme-saati-hesaplama)
- [Tüm Ücretsiz Araçlar](https://www.takipsepetim.com/ucretsiz-araclar)

## Lisans

Bu depo [MIT Lisansı](./LICENSE) altında açık kaynak olarak sunulmaktadır.
