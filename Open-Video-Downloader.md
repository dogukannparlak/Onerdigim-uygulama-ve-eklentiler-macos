# 🛠️ Open Video Downloader

> **Kısa Açıklama:** yt-dlp üzerine kurulu, komut satırı gerektirmeyen; YouTube dahil yüzlerce sitedeki video, ses, altyazı ve üst veriyi indirmeni sağlayan açık kaynaklı masaüstü uygulaması.

v3.2.1 · macOS 10.13+ (Apple Silicon / Intel) · AGPL-3.0 / açık kaynak · Video indirme

---

## 📌 Genel Bakış

Open Video Downloader (OVD, eski adıyla youtube-dl-gui), [yt-dlp](https://github.com/yt-dlp/yt-dlp) için yazılmış basit bir arayüzdür: bağlantıyı yapıştırırsın, kalite ve biçimi seçersin, indirme kuyruğa girer. Proje README'sine göre arayüz Vue 3, arka uç Rust ve Tauri ile yazılmıştır; uygulama videoyla ilgili bilgiyi ve indirmeyi yt-dlp ile yürütür. Hem uygulamanın hem de yt-dlp'nin otomatik güncellendiği belirtilir; böylece site değişikliklerinde sık sık gereken yt-dlp güncellemelerini elle yapmazsın.

> ⚠️ **Yasal kullanım notu:** İndirdiğin içeriğin telif hakkı ve sitelerin kullanım şartları (ToS) sana aittir. Proje, yazılımın yerel yasaları veya platform kullanım şartlarını (DMCA dahil) ihlal etmek için kullanılmasını onaylamadığını; kullanıcıların yazılımı adil ve yasal sınırlar içinde kullanmaktan bizzat sorumlu olduğunu belirtir. Yalnızca indirmeye hakkın olan içeriği (kendi içeriğin, lisansı izin verenler, indirmeye açıkça izin verilenler) indir; bir sitenin şartları indirmeyi yasaklıyorsa indirme. Hukuki konularda uzman görüşü al.

![Open Video Downloader ana penceresi: kuyruğa eklenmiş videolar](assets/open-video-downloader/arayuz.png)

*Kaynak: [jely2002/youtube-dl-gui](https://github.com/jely2002/youtube-dl-gui) README/docs görseli · Lisans: AGPL-3.0*

---

## ✨ Öne Çıkan Özellikler

- **Video veya yalnızca ses** - Tam video ya da sadece ses kanalı
- **Altyazı ve üst veri** - Mevcut altyazıları ve video bilgilerini otomatik kaydeder
- **Kalite denetimi** - Çözünürlük, kare hızı ve MP4 / MKV gibi çıktı biçimi seçimi
- **Oynatma listeleri** - Listenin tamamını tek seferde indir; listeden belirli öğe veya aralık seçilebilir (v3.2.1)
- **Özel çıktı** - İndirme klasörü, ön ayarlar veya özel şablonlarla dosya adı
- **Akıllı kuyruk** - Birden fazla indirmeyi bilgisayarı yavaşlatmadan dengeler
- **Kimlik doğrulama** - Tarayıcı çerez dosyası, temel kimlik doğrulama ve video parolası
- **Toplu ekleme** - `.txt` / `.csv` dosyasından URL içe aktarma, çoklu URL yapıştırma, panoyu izleyip kopyalanan bağlantıları otomatik ekleme (v3.2.1)
- **Filtreler** - Tarih, boyut veya özel yt-dlp eşleşme filtreleri (v3.2.1)
- **Otomatik güncelleme** - Uygulama ve yt-dlp otomatik güncellenir
- **Açık / koyu mod** - Sistem temasına uyar; ilerleme ve hata gösterimi net
- **Kısayollar ve bildirimler** - Kısayollarla kuyruğa ekleme, ilerleme için bildirimler

---

## 📥 İndirme ve Kurulum

### Yöntem 1: Homebrew (Önerilen)

```bash
brew install --cask open-video-downloader
```

> Homebrew yüklü değilse: [brew.sh](https://brew.sh) adresindeki komutu Terminal'de çalıştır.

### Yöntem 2: Resmi İndirme

1. [GitHub Releases](https://github.com/jely2002/youtube-dl-gui/releases) sayfasını aç (proje sitesi: [jely2002.github.io/youtube-dl-gui](https://jely2002.github.io/youtube-dl-gui/))
2. Mac'inin işlemcisine uygun `.dmg` dosyasını indir: **Apple Silicon** (M1 ve sonrası) için `Open.Video.Downloader_x.x.x_aarch64.dmg`, **Intel** için `Open.Video.Downloader_x.x.x_x64.dmg`
3. Uygulamayı **Applications** klasörüne sürükle

### İmza ve notarization durumu

Projenin resmi sürüm iş akışı (GitHub Actions `publish.yml`) macOS derlemelerini bir Apple Developer sertifikasıyla imzalar ve notarization için Apple API anahtarı kullanır; `tauri.conf.json` içinde imza kimliği "Developer ID Application" olarak ayarlıdır. Yani resmi `.dmg` normalde Gatekeeper uyarısı vermemelidir. Bu Mac'te kurulu 3.2.1 sürümünde `codesign` ve `spctl` kontrolü de "Notarized Developer ID" (geliştirici: Jelle Glebbeek) sonucunu verdi. Uyarı çıkarsa dosyayı yalnızca resmi kaynaktan indirdiğinden emin ol; sonra Sistem Ayarları → Gizlilik ve Güvenlik → Yine de Aç.

---

## ⚙️ İlk Kurulum ve Önerilen Ayarlar

1. **İndirme klasörünü seç:** Ayarlar'dan çıktı klasörünü ve dosya adı şablonunu belirle (ön ayar veya özel şablon)
2. **Kalite ve biçim:** Varsayılan çözünürlük, kare hızı ve MP4 / MKV tercihlerini ayarla
3. **Güncellemeleri açık bırak:** README'ye göre uygulama ve yt-dlp otomatik güncellenir; site değişince çalışmayan indirmelerin çoğu yt-dlp güncellemesiyle düzelir
4. **Giriş gerektiren videolar:** Tarayıcı çerez dosyası, temel kimlik doğrulama veya video parolası desteklenir; ayrıntı için [Cookie extraction](https://github.com/jely2002/youtube-dl-gui/wiki/Cookie-extraction:-supported-browsers) wiki sayfası (2021'den kalma olabilir; sürüm 3 ile farklı olabilir)
5. **Bildirimler:** İlerleme bildirimleri için macOS'ta Bildirimler iznini ver

> 💡 **İpucu:** Birçok kaynaktan çok sayıda bağlantıyı tek seferde eklemek için `.txt` / `.csv` içe aktarmayı veya panoyu izleme özelliğini kullan (v3.2.1).

---

## 🚀 Temel Kullanım

### Tek video indirme

1. Videonun bağlantısını kopyala
2. Uygulamada bağlantıyı yapıştır (ya da pano izlemesi açıksa otomatik eklenir)
3. Video / yalnızca ses, kalite ve çıktı biçimini seç
4. İndirmeyi başlat; ilerleme ve hatalar uygulamada görünür

### Oynatma listesi

Liste bağlantısını ekle; tüm listeyi indir ya da belirli öğeleri/aralığı seç.

### Desteklenen siteler

Desteklenen siteler yt-dlp'ye bağlıdır: [yt-dlp desteklenen siteler listesi](https://github.com/yt-dlp/yt-dlp/blob/master/supportedsites.md).

---

## ⚠️ Bilinen Sorunlar ve Çözümleri

| Sorun | Neden Olur | Çözüm |
| ----- | ---------- | ----- |
| Bir sitede indirme birden çalışmaz oldu | Site değişmiş olabilir; yt-dlp güncel olmayabilir | Uygulamanın ve yt-dlp'nin güncel olduğundan emin ol; sürüyorsa [yt-dlp issue](https://github.com/yt-dlp/yt-dlp/issues) sayfasında bilinen sorunlara bak |
| Giriş / üyelik gerektiren video indirilmiyor | Kimlik doğrulama yok | Çerez dosyası, temel kimlik doğrulama veya video parolası ekle; erişimin olmayan içerik indirilemez |
| Gatekeeper uyarısı | Dosya resmî kaynaktan değil veya bozuk | Yalnızca [GitHub Releases](https://github.com/jely2002/youtube-dl-gui/releases)'tan indir; ardından Gizlilik ve Güvenlik → Yine de Aç |
| Yanlış `.dmg` indirildi | Apple Silicon ve Intel için ayrı dosya var | İşlemcine uygun dosyayı seç (Sistem Ayarları → Genel → Hakkında) |
| Hata mesajının anlamı belirsiz | yt-dlp / site kaynaklı çeşitli hatalar | Projenin [Errors](https://github.com/jely2002/youtube-dl-gui/wiki/Errors) ve [FAQ](https://github.com/jely2002/youtube-dl-gui/wiki/FAQ) wiki sayfalarına bak (eski olabilir) |

---

## 🔗 Faydalı Bağlantılar

- 🌐 [Resmi Web Sitesi](https://jely2002.github.io/youtube-dl-gui/)
- 💾 [GitHub Sayfası](https://github.com/jely2002/youtube-dl-gui)
- 📥 [GitHub Releases](https://github.com/jely2002/youtube-dl-gui/releases)
- 📖 [Wiki](https://github.com/jely2002/youtube-dl-gui/wiki)
- 🎞️ [yt-dlp](https://github.com/yt-dlp/yt-dlp)
- 📄 [AGPL-3.0 Lisansı](https://github.com/jely2002/youtube-dl-gui/blob/main/LICENSE)
- 📦 [Homebrew Cask](https://formulae.brew.sh/cask/open-video-downloader)

---

## 📝 Notlar

> OVD, yt-dlp'nin sunduğu yetenekleri sade bir arayüze taşır; ileri düzey denetim isteyenler yt-dlp'yi doğrudan komut satırından kullanabilir. Resmi sitedeki "Dependencies" bölümü (macOS için Python) eski görünüyor; güncel proje, Tauri/Rust ile yazıldığı için bu rehberde güncel kabul edilmedi. Her indirmeden önce içeriğin telif ve kullanım şartlarını kontrol et.

---

## ⚠️ Sorumluluk Reddi

Bu repository yalnızca bilgilendirme amaçlıdır. Burada önerilen uygulamalar ve eklentiler:

- **Kendi sorumluluğunuzda kullanın**: Uygulamaların sisteminizde neden olabileceği herhangi bir sorun, veri kaybı veya sistem hasarından sorumlu değiliz
- **Resmi kaynaklardan indirin**: Mutlaka uygulamaları resmi web sitelerinden veya güvenilir kaynaklardan indirin
- **Güncellik garantisi yoktur**: Uygulama bilgileri zaman içinde güncelliğini yitirebilir
- **Virüs/malware kontrolü yapın**: İndirdiğiniz dosyaları güvenlik yazılımınızla tarayın
- **Sistem yedeklemesi alın**: Önemli verilerinizi yedeklemeden yeni yazılım kurmayın
- **Lisans koşullarına dikkat edin**: Her uygulamanın kendi lisans koşulları vardır
- **Kişisel veri güvenliği**: Uygulamaların gizlilik politikalarını inceleyin

**Kullanım öncesi mutlaka araştırma yapın ve bu uygulamaları kendi riskinizle kullanın.**

---

*Son güncelleme: 2026-11-30*
