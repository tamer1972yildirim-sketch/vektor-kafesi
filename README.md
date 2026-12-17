# Vektör Kafesi (3B Matematiksel Zeka Oyunu — %100 Offline PWA)

Tasarım & Geliştirme: **Tamer Yıldırım**

## Özellikler
- **%100 Çevrimdışı (Offline) PWA:** Harici CDN bağımlılığı yoktur; tüm stiller (`styles.css`) ve Three.js (`vendor/three.min.js`) yerel olarak paketlenmiştir.
- **3B Görsel Kalite & His:** 1024×1024 yüksek çözünürlüklü küp dokuları, 8 segmentli yuvarlatılmış köşeler, yaylanma (spring ease-out) yerleşme animasyonu ve mobilde dokunsal titreşim (`navigator.vibrate`).
- **3 Tema Seçeneği:** Koyu Uzay, Buzul Kristal ve Altın Gece.
- **Kombo Zinciri (Seri):** Kısa aralıklarla peş peşe hat tamamlandığında `×2` ve `×3` hız çarpanı ile ek puan.
- **Özel Küp Türleri (300+ Puan):**
  - **Joker Küp (`★`):** Konulduğu dolu eksenin hedef toplamını otomatik tamamlar.
  - **Zaman Küpü (`⏱`):** İçinde yer aldığı hat tamamlandığında `+5 sn` yerine `+10 sn` verir.
- **Günlük Kafes (Daily Challenge):** Günün tarihine bağlı sabit tohumlu (seeded RNG) herkes için aynı başlangıç dizilimi ve blok sırası.

## Klasör Yapısı
- `index.html`: Oyunun ana sayfası (PWA etiketleri, Three.js 3B sahnesi ve oyun mantığı)
- `styles.css`: Kendi kendine yeten yerel stil ve tema dosyası
- `manifest.json`: Android ve iOS "Ana Ekrana Ekle" (PWA) yapılandırması
- `sw.js`: Çevrimdışı (offline) önbellekleme sağlayan Service Worker (`vektor-kafesi-v3`)
- `icons/`: `192×192`, `512×512` PNG ve vektörel SVG uygulama ikonları
- `vendor/three.min.js`: Çevrimdışı çalışma için yerel Three.js r128 kütüphanesi
- `.nojekyll`: GitHub Pages statik yayını için Jekyll devre dışı bırakma dosyası

## GitHub Pages ile Telefona Kurulum
1. Tüm dosyaları GitHub depona yükle (`main` dalı).
2. GitHub deposunda **Settings → Pages → Branch: `main` / `(root)`** seçip kaydet.
3. Oluşan `https://<kullanici-adin>.github.io/<depo-adin>/` adresini telefonundan aç:
   - **Android (Chrome):** Menü → **Uygulamayı yükle** / **Ana ekrana ekle**
   - **iPhone (Safari):** Paylaş simgesi → **Ana Ekrana Ekle**
4. İlk açılıştan sonra oyun telefonunda **tamamen internetsiz** çalışacaktır.
