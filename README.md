# Ezan Vakitleri (Amasya Büyük Camii Temalı)

Türkiye'nin 81 ili için günlük ezan vakitlerini canlı geri sayım ile gösteren, **Ramazan İftar & Sahur** sayacı içeren tek sayfalık web uygulaması.

## Özellikler
- **Amasya Büyük Camii (Sultan II. Bayezid Camii)** arka planlı modern, cam efektli (glassmorphism) arayüz
- **Canlı Geri Sayım:** Bir sonraki ezan vaktine kalan saat, dakika ve saniyeyi sürekli günceller
- **Günlük Vakitler:** Sırasıyla *İmsak, Güneş, Öğle, İkindi, Akşam, Yatsı*
- **Ramazan İftar & Sahur Paneli:** İftar ve sahur saatlerini, kalan süreyi hem saat-dakika hem de toplam dakika olarak gösterir (Ayarlar'dan *Her zaman göster / Sadece Ramazan ayında / Gizle* seçilebilir)
- **81 İl Desteği:** Ayarlar menüsünden seçilen şehir `localStorage` ile tarayıcıda hatırlanır

## Veri Kaynağı
Vakitler, **AlAdhan API** üzerinden **Diyanet İşleri Başkanlığı hesaplama metodu (`method=13`)** kullanılarak çekilir. İnternet bağlantısı olmadığında yerleşik yedek saatler devreye girer.

## GitHub Pages ile Yayınlama
1. Bu klasördeki tüm dosyaları (`index.html`, `assets/`, `README.md`, `.gitignore`) yeni bir GitHub deposuna yükleyin.
2. Depo ayarlarında **Settings → Pages** bölümüne gidin.
3. **Source** olarak **Deploy from a branch**, branch olarak **`main`** (`/root`) seçip **Save** butonuna tıklayın.
4. Birkaç dakika içinde siteniz yayına alınacaktır.
