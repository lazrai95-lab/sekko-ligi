# Sekko'nun Ligi — Android starter project

Bu proje Android WebView kabuğu içinde çalışan mobil futbol arayüzü içerir.

## APK oluşturma (GitHub Actions)
1. Bu klasörü yeni bir GitHub deposuna yükleyin.
2. Actions sekmesine girin.
3. `Build Android APK` iş akışını çalıştırın (veya main'e push edin).
4. Tamamlanınca `sekko-ligi-debug-apk` artifact'ini indirin; içindeki `app-debug.apk` dosyasını Android telefona kurun.

## İlk sürümde bulunanlar
- Koyu siyah/altın Sekko tasarımı, ana sayfa ve alt gezinme.
- ESPN'in herkese açık scoreboard uç noktasından maç listesi denemesi; 90 saniyede yenileme.
- Fikstür görünümü, lig seçimi.
- Kanal kataloğu: kullanıcı kendi yetkili HTTPS HLS/DASH URL'sini ekleyebilir.
- Ayarlar ekranı ve veri kaynağı hata/boş durumları.

## Sınırlamalar
- ESPN web uç noktası resmi/garantili bir geliştirici API'si değildir; kullanılabilirlik, kapsam ve kullanım koşulları değişebilir. Üretim için lisanslı bir futbol veri sağlayıcısı ve kendi backend proxy'niz bağlanmalıdır.
- Puan tablosu ve detay istatistikleri için ayrı, güvenilir bir API adaptörü gerekir; mevcut uç nokta her ligde tablo sağlamayabilir.
- Yayın kataloğu boş başlar. Yalnızca yayın hakkına sahip olduğunuz veya açıkça izin verilen HTTPS yayın adreslerini ekleyin. Bu proje herhangi bir IPTV listesi, ücretli kanal akışı veya izinsiz yayın adresi içermez.
- Bu bir ilk çalışan iskelettir; kullanıcının gönderdiği referans uygulamanın ekran kaydı olmadan birebir menü/ekran eşleşmesi iddia edilmez.
