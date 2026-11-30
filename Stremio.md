# 🛠️ Stremio

> **Kısa Açıklama:** Film, dizi ve canlı yayın içeriklerini eklentilerle tek arayüzde toplayan modern medya merkezi.

5.1.26 (Stremio 5) · macOS (Apple Silicon / Intel) · Ücretsiz · Medya / Streaming

---

## 📌 Genel Bakış

Stremio, Netflix, YouTube, Twitch gibi farklı kaynaklardaki içerikleri tek uygulamada birleştiren bir medya toplayıcısıdır. Eklenti tabanlı çalışır; ücretsiz hesapla kütüphanen, izleme geçmişin ve eklenti ayarların tüm cihazlarda senkronize olur. iOS sürümünde eklenti desteği sınırlıdır.

![Stremio 5 · macOS (çizim)](assets/stremio/gezinti-cizim.png)

*Çizim: Codex ile üretildi · Katalogdan kayıtlı içeriklere ve eklenti ayarına geçiş.*

---

## ✨ Öne Çıkan Özellikler

- **Eklenti sistemi** - İçerik kaynaklarını tek tıkla ekle
- **Cihazlar arası senkron** - Kütüphane ve izleme geçmişi bulutta
- **Kaldığın yerden devam** - Bölüm ve film ilerlemesi otomatik kaydedilir
- **Keşfet ve Pano** - Popüler içerikler ve yeni bölüm bildirimleri
- **Altyazı desteği** - OpenSubtitles gibi resmi eklentilerle
- **macOS uyumlu** - Apple Silicon ve Intel Mac; ayrıca Android, Android TV, web

---

## 📥 İndirme ve Kurulum

### Yöntem 1: Homebrew (Önerilen)

```bash
brew install --cask stremio
```

> Homebrew yüklü değilse: [brew.sh](https://brew.sh) adresindeki komutu Terminal'de çalıştır.

### Yöntem 2: Resmi İndirme

1. [stremio.com/downloads](https://www.stremio.com/downloads) adresine git
2. macOS için **Stremio 5 ARM** (Apple Silicon) veya **Stremio 5 Intel** (.dmg) sürümünü indir; eski macOS sürümleri için sayfadaki **Stremio 4.4** seçeneği duruyor
3. Uygulamayı **Applications** klasörüne sürükle
4. Gatekeeper uyarısı çıkarsa: Sistem Ayarları → Gizlilik ve Güvenlik → Yine de Aç

---

## ⚙️ İlk Kurulum ve Önerilen Ayarlar

1. **Hesap oluştur:** Uygulamayı aç → ücretsiz hesap oluştur veya giriş yap
2. **Senkron:** Ayarlardan bulut senkronizasyonunun açık olduğunu doğrula
3. **Resmi eklentiler:** Sol dikey menüdeki puzzle simgesi (**Addons / Eklentiler**) → YouTube, OpenSubtitles, WatchHub kur
4. **Trakt (isteğe bağlı):** Trakt.tv hesabın varsa Trakt eklentisini bağla

> 💡 Eklenti kurduğunda ayarlar hesabına kaydedilir; başka cihazda giriş yapınca otomatik gelir.

---

## 🚀 Temel Kullanım

### İlk gezinme

**Keşfet** bölümünden bir içerik sayfası aç. Daha sonra bulabilmek için **Kütüphane**ye ekle ve kayıtlı olduğunu kontrol et. Katalog kaynağını anlamak için **Eklentiler** bölümündeki resmî eklentilere bak. Topluluk eklentileri ve Trakt bağımsız ileri adımlardır.

### Keşfet ve izleme

1. **Keşfet** sekmesinden film/dizi ara veya kategorilere göz at
2. İçeriğe tıkla → **Kütüphaneye ekle**
3. **Kütüphane** sekmesinden seç → oynat

### Ana ekranlar

| Sekme | İşlev |
| ----- | ----- |
| **Pano** | Devam eden diziler, yeni bölümler, öneriler |
| **Keşfet** | Arama, tür filtreleri, popüler içerikler |
| **Kütüphane** | Eklediğin film/diziler, izleme durumu |
| **Takvim** (Calendar) | Dizi bölümlerinin yayın takvimi |
| **Eklentiler** (Addons) | Kurulu ve resmi/topluluk eklentileri |
| **Ayarlar** | Genel, Oynatıcı, Yayın Akışı (Streaming), Kısayollar |

---

## 🔌 Eklenti Ekosistemi <!-- toc-modules -->

Stremio'nun asıl gücü eklentilerdedir. Eklentiler sunucu tarafında çalışır; tek tıkla kurulur ve hesabına senkron olur. Kurulum kolaydır; ancak üçüncü taraf sunucuların çalışır durumda olmasına bağımlısın.

### Resmi ve topluluk eklentileri

| Eklenti | İşlev | Not |
| ------- | ----- | --- |
| **YouTube**<!-- toc-module -->, **Twitch**<!-- toc-module -->, **WatchHub**<!-- toc-module -->, **OpenSubtitles**<!-- toc-module -->, **FilmOn**<!-- toc-module --> | Yasal kaynaklar | Güvenli temel |
| Torrentio, **Cyberflix Catalog**<!-- toc-module -->, **USA TV**<!-- toc-module --> | Topluluk kaynakları | Gri alan; kullanıcı sorumluluğu |

### Eklenti kurma

1. Sol dikey menüdeki **puzzle** simgesine (**Addons / Eklentiler**) tıkla
2. Listeden **Install** ile kur
3. Veya yapılandırma linkini yapıştır (Torrentio gibi)

<details markdown="1">
<summary>Topluluk eklentisi ve Trakt ayrıntıları</summary>

### Torrentio yapılandırma <!-- toc-module: Torrentio -->

1. [torrentio.strem.fun/configure](https://torrentio.strem.fun/configure) adresine git
2. **Sağlayıcı seç:**
   - **YTS** - Filmler, düşük boyut
   - **1337x** - Geniş içerik yelpazesi
   - **EZTV** - TV dizileri
   - Sayfada başka sağlayıcılar da listelenir; bazıları artık aktif olmayabilir (ör. RARBG 2023'te kapandı)
3. **Kalite filtreleri:** 1080p / 4K tercih et; CAM ve Screener gibi düşük kaliteyi hariç tut
4. **Real-Debrid API** (isteğe bağlı) - Daha hızlı ve kararlı akış
5. Oluşan linki kopyala → Stremio **Addons** sayfası → yapıştır → Install

### Trakt entegrasyonu <!-- toc-module: Trakt -->

Trakt eklentisi kurulduğunda izlediğin bölümler otomatik senkron olur (scrobbling). İzleme istatistikleri, takvim ve kişisel notlar için [Trakt.tv](https://trakt.tv) hesabı gerekir.

</details>

---

## ⚠️ Bilinen Sorunlar ve Çözümleri

| Sorun | Neden Olur | Çözüm |
| ----- | ---------- | ----- |
| Akış açılmıyor | Eklenti sunucusu kapalı | Farklı eklenti dene; Torrentio linkini yeniden oluştur |
| iOS'ta eklenti yok | Platform kısıtı | Android/PC kullan veya Chromecast ile yayın yap |
| Altyazı gelmiyor | OpenSubtitles kapalı | OpenSubtitles eklentisini kur ve etkinleştir |
| Senkron çalışmıyor | Hesap / ağ sorunu | Çıkış yap → tekrar giriş; internet bağlantısını kontrol et |

---

## 🔗 Faydalı Bağlantılar

- 🌐 [Resmi Web Sitesi](https://www.stremio.com/)
- 📥 [İndirme Sayfası](https://www.stremio.com/downloads)
- 💾 [GitHub (Web sürümü)](https://github.com/Stremio/stremio-web)
- 🔌 [Torrentio Yapılandırma](https://torrentio.strem.fun/configure)
- 📦 [Homebrew Cask](https://formulae.brew.sh/cask/stremio)
- 📺 [Trakt.tv](https://trakt.tv/)

---

## 📝 Notlar

> Stremio uygulaması ve resmi eklentiler yasal kaynaklara erişim sağlar. Topluluk eklentileri ve izlenen içeriğin kaynağı tamamen kullanıcı sorumluluğundadır; telif hakkı ihlali yasal risk doğurabilir. VPN kullanımı isteğe bağlıdır - yalnızca yasal içerik tüketmekten sorumlusun.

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

*Son güncelleme: 2026-11-29*
