# Önerdiğim Uygulama ve Eklentiler-macOS

> macOS ve günlük kullanım için özenle seçilmiş uygulama rehberleri — kurulum, ayar ve kullanım adımlarıyla birlikte.

macOS · Homebrew · Ücretsiz seçenekler ağırlıklı · Bilgilendirme amaçlı

> **Windows kullanıcısı mısın?** Aynı koleksiyonun Windows rehberleri: [Önerdiğim Uygulama ve Eklentiler](https://github.com/dogukannparlak/Onerdigim-uygulama-ve-eklentiler) · Tarayıcı eklentileri: [Chromium Eklentileri](https://github.com/dogukannparlak/Onerdigim-uygulama-ve-eklentiler-chromium)

---

## Genel Bakış

Bu repository, kişisel kullanım için seçtiğim uygulamaların son kullanıcı rehberlerini içerir. Her rehberde kurulum yöntemleri (Homebrew ve resmi indirme), önerilen ayarlar, temel kullanım ve bilinen sorunlar yer alır; mümkün olduğunca resmi kaynaklara yönlendirilir.


| Koleksiyon             | İçerik                 |
| ---------------------- | ---------------------- |
| **Uygulamalar**        | 31 rehber · 8 kategori |


---

## Depo Yapısı

```
Onerdigim-uygulama-ve-eklentiler-macos/
│
├── Kurulum ve Paket Yönetimi/
│   ├── Homebrew.md
│   └── Applite.md
│
├── Üretkenlik/
│   ├── Raycast.md
│   ├── Maccy.md
│   └── MacSai.md
│
├── Pencere ve Masaüstü/
│   ├── AltTab.md
│   ├── DockDoor.md
│   ├── DynamicNotch.md
│   ├── Rectangle.md
│   └── MiddleClick.md
│
├── Ekran Yönetimi/
│   ├── BetterDisplay.md
│   └── MonitorControl.md
│
├── Sistem Bakımı/
│   ├── AppCleaner.md
│   ├── ClearDisk.md
│   ├── Latest.md
│   ├── OnyX.md
│   ├── Mos.md
│   └── Thaw.md
│
├── Tarayıcılar/
│   └── Brave.md
│
├── Medya ve Dosya/
│   ├── VLC.md
│   ├── Stremio.md
│   ├── PeaZip.md
│   └── QBittorrent.md
│
├── TEMPLATE.md
└── README.md
```

---

## Uygulamalar

### Kurulum ve Paket Yönetimi

macOS'ta yazılım kurulumu ve güncelleme altyapısı.


| Uygulama                | Ne işe yarar                                                                |
| ----------------------- | --------------------------------------------------------------------------- |
| [Homebrew](Homebrew.md) | CLI araçları ve masaüstü uygulamaları için komut satırı paket yöneticisi    |
| [Applite](Applite.md)   | Homebrew Cask uygulamalarını grafik arayüzden kurma, güncelleme ve kaldırma |


### Üretkenlik

Klavye odaklı iş akışı, pano ve sistem bakım araçları.


| Uygulama              | Ne işe yarar                                                                |
| --------------------- | --------------------------------------------------------------------------- |
| [Raycast](Raycast.md) | Klavye odaklı başlatıcı; uygulama açma, pano, snippet ve eklenti ekosistemi |
| [Maccy](Maccy.md)     | Hafif, klavye odaklı pano geçmişi yöneticisi                                |
| [Mac Sai](MacSai.md)  | Disk temizliği, malware tarama ve uygulama kaldırma                         |
| [DigUp](DigUp.md) | İçeriğe (anlama) göre fotoğraf, PDF, ses/video ve kod arayan, cihaz üzerinde çalışan arama aracı |


### Pencere ve Masaüstü

Pencere düzeni, geçiş ve menü çubuğu / notch özelleştirme.


| Uygulama                        | Ne işe yarar                                                           |
| ------------------------------- | ---------------------------------------------------------------------- |
| [AltTab](AltTab.md)             | Windows tarzı pencere geçişi ve küçük resim önizlemeleri               |
| [DockDoor](DockDoor.md)         | Dock'ta canlı pencere önizlemeleri ve `Option + Tab` geçişi            |
| [DynamicNotch](DynamicNotch.md) | Notch'u medya, indirme ve sistem olayları için canlı yüzeye dönüştürme |
| [Rectangle](Rectangle.md)       | Klavye kısayolları ve sürükle-bırak ile pencere boyutlandırma          |
| [MiddleClick](MiddleClick.md)   | Trackpad ve Magic Mouse'ta orta tık simülasyonu                        |
| [WheelClick](WheelClick.md) | MiddleClick'in halefi: trackpad ve Magic Mouse'ta orta tık, ek hareketler ve eklentiler |


### Ekran Yönetimi

Çoklu monitör, parlaklık ve HiDPI ayarları.


| Uygulama                            | Ne işe yarar                                                       |
| ----------------------------------- | ------------------------------------------------------------------ |
| [BetterDisplay](BetterDisplay.md)   | HiDPI ölçekleme, çözünürlük, XDR parlaklık ve sanal ekran yönetimi |
| [MonitorControl](MonitorControl.md) | Harici monitör parlaklık, ses ve kontrast kontrolü                 |


### Sistem Bakımı

Temizlik, bakım, güncelleme ve menü çubuğu / fare ayarları.


| Uygulama                    | Ne işe yarar                                                     |
| --------------------------- | ---------------------------------------------------------------- |
| [AppCleaner](AppCleaner.md) | Uygulamayı tercih ve önbellek dosyalarıyla birlikte tam kaldırma |
| [ClearDisk](ClearDisk.md)   | Geliştirici önbelleklerini tarayıp güvenli disk temizliği        |
| [Latest](Latest.md)         | Mac'teki uygulama güncellemelerini tek yerden kontrol            |
| [OnyX](OnyX.md)             | macOS bakım, disk doğrulama ve Finder / Dock ince ayarları       |
| [Mos](Mos.md)               | Harici fare kaydırmayı trackpad kalitesinde pürüzsüzleştirme     |
| [Thaw](Thaw.md)             | Menü çubuğu simgelerini gizleme, düzenleme ve notch desteği      |
| [Vorssaint](Vorssaint.md) | Ses mikseri, sistem monitörü, pencere/pano araçları ve daha fazlasını toplayan menü çubuğu araç seti |


### Tarayıcılar

Tarayıcı kurulum ve ayar rehberleri.


| Uygulama          | Ne işe yarar                                                            |
| ----------------- | ----------------------------------------------------------------------- |
| [Brave](Brave.md) | Gizlilik odaklı Chromium tarayıcı; yerleşik reklam / izleyici engelleme |


### Medya ve Dosya

Video, arşiv ve indirme araçları.


| Uygulama                      | Ne işe yarar                                       |
| ----------------------------- | -------------------------------------------------- |
| [VLC](VLC.md)                 | Çok formatlı medya oynatıcı                        |
| [Stremio](Stremio.md)         | Film / dizi izleme merkezi                         |
| [PeaZip](PeaZip.md)           | 200+ arşiv formatını açma, sıkıştırma ve şifreleme |
| [qBittorrent](QBittorrent.md) | Açık kaynak torrent istemcisi                      |
| [Open Video Downloader](Open-Video-Downloader.md) | yt-dlp tabanlı, yüzlerce siteden video/ses/altyazı indiren arayüz |

### Kendi Uygulamalarım

Doğukan'ın geliştirdiği açık kaynak macOS uygulamaları.


| Uygulama | Ne işe yarar |
| -------- | ------------ |
| [Kervan](Kervan.md) | yt-dlp ve aria2 üzerine IDM tarzı yerel indirme yöneticisi; menü çubuğu uygulaması, CLI ve Chromium eklentisi |
| [MacUpdaterGuide](MacUpdaterGuide.md) | Homebrew, App Store ve kendini güncelleyen uygulamaları tek yerden güncelleyen menü çubuğu uygulaması |
| [Mail Sender Extractor](Mail-Sender-Extractor.md) | Gmail'i göndericiye göre tarayıp toplu çöpe atan, tek tıkla abonelikten çıkaran yerel uygulama |
| [Session Archive](Session-Archive.md) | Claude Code oturum geçmişi için yerel, salt okunur, aranabilir web görüntüleyici |


---

## Chrome Eklentileri

Chrome, Edge ve Brave eklenti rehberleri artık ayrı bir depoda, Windows ve macOS için ortak: **[Önerdiğim Uygulama ve Eklentiler — Chromium Eklentileri](https://github.com/dogukannparlak/Onerdigim-uygulama-ve-eklentiler-chromium)**

---

## Nasıl Kullanılır?

1. Yukarıdaki kategoriden ihtiyacına uygun uygulamayı veya eklentiyi seç
2. İlgili `.md` dosyasını aç; kurulum ve ayar adımlarını oku
3. Yazılımı **yalnızca resmi kaynaktan** indir (Homebrew, Mac App Store, GitHub, resmi site)
4. Sistem araçlarında değişiklik yapmadan önce Time Machine veya tam yedek al

> Yeni rehber eklerken [TEMPLATE.md](TEMPLATE.md) dosyasını şablon olarak kullanabilirsin.

---

## Notlar

Rehberler kişisel kullanım ve bilgilendirme amaçlıdır; uygulama sürümleri ve arayüzler zamanla değişebilir. Güncel bilgi için her zaman resmi dokümantasyonu kontrol et.

---

## Sorumluluk Reddi

Bu repository yalnızca bilgilendirme amaçlıdır. Burada önerilen uygulamalar ve eklentiler:

- **Kendi sorumluluğunuzda kullanın** — Sisteminizde oluşabilecek sorun, veri kaybı veya hasardan sorumlu değiliz
- **Resmi kaynaklardan indirin** — Uygulamaları resmi web sitelerinden veya güvenilir kaynaklardan edinin
- **Güncellik garantisi yoktur** — Bilgiler zaman içinde güncelliğini yitirebilir
- **Virüs / malware kontrolü yapın** — İndirdiğiniz dosyaları güvenlik yazılımınızla tarayın
- **Sistem yedeklemesi alın** — Önemli verilerinizi yedeklemeden yeni yazılım kurmayın
- **Lisans koşullarına dikkat edin** — Her uygulamanın kendi lisans koşulları vardır
- **Kişisel veri güvenliği** — Uygulamaların gizlilik politikalarını inceleyin

**Kullanım öncesi mutlaka araştırma yapın ve bu uygulamaları kendi riskinizle kullanın.**

---

*Son güncelleme: 2026-06-18*