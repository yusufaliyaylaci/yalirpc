<div align="center">

# YaliRPC

**YaliFM ve Yusuf Ali Yaylacı projeleri için resmi, hafif ve güvenli Discord Rich Presence köprüsü.**

[![Download Latest](https://img.shields.io/badge/İndir-YaliRPC--Setup.exe-000000?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/yusufaliyaylaci/yalirpc/releases/latest/download/YaliRPC-Setup.exe)
[![Website](https://img.shields.io/badge/YaliFM-Canlı_Dinle-111111?style=for-the-badge)](https://yusufaliyaylaci.com/yalifm)
[![License](https://img.shields.io/badge/Lisans-Tüm_Hakları_Saklıdır-b91c1c?style=for-the-badge)](./LICENSE)

*Official lightweight Discord Rich Presence bridge for [YaliFM](https://yusufaliyaylaci.com/yalifm) & [Yusuf Ali Yaylacı](https://yusufaliyaylaci.com) projects.*

</div>

---

## Nedir?

**YaliRPC**, tarayıcıda [YaliFM](https://yusufaliyaylaci.com/yalifm) dinlerken (ve yakında eklenecek diğer Yusuf Ali Yaylacı projelerini kullanırken) aktivitenizi **Discord profilinizde canlı olarak** gösteren, arka planda sessizce çalışan ultra hafif bir Windows uygulamasıdır.

### Özellikler

- **Canlı Discord Rich Presence** — Dinlediğiniz radyo istasyonu, çalan şarkı, albüm kapağı, ülke bayrağı ve canlı yayın göstergesi Discord profilinizde anlık görünür.
- **Birlikte Dinle (Jam) Desteği** — Birlikte dinleme odasındayken Discord profilinizde doğrudan odaya katılım butonu yer alır.
- **Tek Tıkla Kurulum** — `YaliRPC-Setup.exe` dosyasını çalıştırmanız yeterlidir; yönetici izni istemeden `%LOCALAPPDATA%\YaliRPC` klasörüne kurulur ve Windows başlangıcına eklenir.
- **Otomatik & Güvenli Güncelleme** — Yeni sürümleri arka planda otomatik kontrol eder, **SHA-256** doğrulaması ile sessizce günceller.
- **Güvenlik Duvarı Uyarısı Yok** — Yalnızca yerel `127.0.0.1` üzerinden çalışır ve sadece resmi `https://yusufaliyaylaci.com` adresinden gelen istekleri kabul eder.
- **Sıfır Yük** — Saf Rust ile derlenmiştir; sistem tepsisinde (System Tray) minimum RAM ve CPU tüketimiyle çalışır.

---

## Kurulum

1. Yukarıdaki **İndir (YaliRPC-Setup.exe)** butonuna veya [Releases](https://github.com/yusufaliyaylaci/yalirpc/releases/latest) sayfasına tıklayın.
2. İnen `YaliRPC-Setup.exe` dosyasına çift tıklayın.
3. Windows SmartScreen uyarısı çıkarsa **Diğer bilgi → Yine de çalıştır** seçeneğine tıklayın *(uygulama bağımsız geliştirici dağıtımı olduğu için ilk açılışta bu uyarı görülebilir)*.
4. [yusufaliyaylaci.com/yalifm](https://yusufaliyaylaci.com/yalifm) adresini açıp bir radyo başlatın — Discord durumunuz otomatik olarak güncellenecektir.

### Kaldırma

Sistem tepsisindeki (saat yanındaki) **YaliRPC** simgesine sağ tıklayıp **YaliRPC'yi Kaldır** seçeneğine tıklayabilir veya Windows **Ayarlar → Uygulamalar → Yüklü Uygulamalar** üzerinden tek tıkla kaldırabilirsiniz.

---

## Güvenlik ve Gizlilik

- YaliRPC hiçbir kişisel veriyi, Discord token'ını veya tarayıcı geçmişini okumaz, saklamaz ya da dış sunuculara göndermez.
- Yalnızca yerel Discord istemcisi (IPC) ile `yusufaliyaylaci.com` arasında köprü görevi görür.
- Bu depo **yalnızca resmi derlenmiş sürümlerin (Releases) dağıtımı** içindir; kaynak kodları kapalıdır ve paylaşılmamaktadır.

---

## Lisans ve Telif Hakkı / License & Copyright

**Copyright © 2026–2027 Yusuf Ali Yaylacı. Tüm Hakları Saklıdır / All Rights Reserved.**

Bu yazılım özel mülkiyet lisansına tabidir. İzin alınmaksızın kopyalanması, başka platformlarda yeniden paylaşılması, değiştirilmesi, tersine mühendisliğe tabi tutulması veya ticari amaçla kullanılması **kesinlikle yasaktır**. Ayrıntılar için [LICENSE](./LICENSE) dosyasına bakın.

- **Resmi Web Sitesi:** https://yusufaliyaylaci.com
- **YaliFM:** https://yusufaliyaylaci.com/yalifm
- **İletişim:** yusufaliyaylaci@gmail.com
