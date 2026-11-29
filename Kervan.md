# 🛠️ Kervan

> **Kısa Açıklama:** yt-dlp ve aria2 üzerine kurulu, IDM tarzı yerel macOS indirme yöneticisi; menü çubuğu uygulaması, komut satırı aracı ve Chromium tarayıcı eklentisiyle gelir.

v0.5.0 · macOS 15+ (sürüm dosyaları yalnız Apple Silicon) · MIT / açık kaynak · İndirme yöneticisi

---

## 📌 Genel Bakış

Kervan, indirme işini kendisi yeniden yazmaz; var olan en iyi araçları (yt-dlp, aria2) sıraya koyar, izler ve düzgün bir arayüzle sunar. Tek sahibi arka plandaki `kervand` servisidir; uygulama, komut satırı ve tarayıcı eklentisi bu servisle yerel bir Unix soketi üzerinden konuşur. Bu yüzden kuyruk, uygulamayı ya da terminali kapatsan da yaşar. Arayüzün ve belgelerin büyük kısmı Türkçedir.

> Bu uygulamayı Doğukan geliştiriyor.

---

## ✨ Öne Çıkan Özellikler

- **Videonun üstünde "İndir" düğmesi** - Tarayıcı eklentisi videonun köşesine düğme koyar; kalite listesi çözünürlük ve yaklaşık boyutla gelir
- **Kalıcı kuyruk** - Durdur / devam / iptal / yeniden dene; uygulama ve terminal yeniden başlasa da kuyruk korunur
- **Menü çubuğu uygulaması** - IDM tarzı pencere (ad, durum, ilerleme, boyut, hız, kalan), filtreler, sağ tık menüsü, `⌘N` ile ekleme penceresi
- **Komut satırı** - `kervan add`, `list`, `watch`, `formats`, `doctor`, `update`, `config` vb.
- **Pano izleme ve sürükle-bırak** - Video ya da dosya bağlantısı kopyalanınca "Kervan'a ekle" önerisi; bağlantıyı pencereye bırakıp ekleyebilirsin
- **Tür klasörleri, altyazı, MP3 çıkarma** - İndirme klasörü varsayılan olarak `~/Downloads/Kervan`
- **yt-dlp otomatik güncelleme** - Günde bir kez kendiliğinden; `gpg` kuruluysa imza da doğrulanır
- **Karantina etiketi** - İnen dosyalara tarayıcılar gibi macOS karantina etiketi konur; indirilen `.app` / `.pkg` Gatekeeper'dan geçer
- **macOS bildirimleri** - İndirme bitince ya da hata verince bildirim gelir
- **Açık kaynak** - [MIT](https://github.com/dogukannparlak/Kervan/blob/main/LICENSE) lisanslı

---

## 📥 İndirme ve Kurulum

> Repoda Homebrew cask'i yoktur; kurulum GitHub sürüm dosyaları ya da kaynaktan derlemeyle yapılır.

### Yöntem 1: GitHub Releases (hazır paket)

1. [Releases](https://github.com/dogukannparlak/Kervan/releases/latest) sayfasından iki dosyayı indir:
   - `Kervan-0.5.0-macos.zip` - `Kervan.app` (menü çubuğu uygulaması + pencere)
   - `kervan-cli-0.5.0-macos-arm64.zip` - `kervan` komutu, `kervand` servisi ve `kervan-native-host` (Apple Silicon)
2. Gerekli araçları kur (yt-dlp, ffmpeg, aria2, deno): repoyu klonlayıp `scripts/install-deps.sh` çalıştır (Homebrew kullanır)
3. CLI paketini aç ve servisi kur:

```bash
unzip kervan-cli-0.5.0-macos-arm64.zip && cd kervan-0.5.0
./kervan service install      # kervand'ı LaunchAgent olarak kurar ve başlatır
```

4. `Kervan.app` dosyasını **Applications** klasörüne taşı (ya da `./kervan app install`)
5. Sürümler **ad-hoc imzalıdır, Apple tarafından notarize edilmemiştir**; ilk açılışta macOS engeller. Bir kez karantina etiketini kaldır:

```bash
xattr -dr com.apple.quarantine Kervan.app kervan kervand kervan-native-host
```

veya `Kervan.app`'e sağ tık → **Aç**. Her sürümle birlikte `SHA256SUMS.txt` de yayımlanır.

### Yöntem 2: Kaynaktan derleme

Swift 6 araç zinciri (Xcode 16+) gerekir.

```bash
git clone https://github.com/dogukannparlak/Kervan.git
cd Kervan
scripts/install-deps.sh                 # yt-dlp, ffmpeg, aria2, deno
swift build -c release
.build/release/kervan service install   # kervand'ı LaunchAgent olarak kurar
.build/release/kervan app install       # ~/Applications/Kervan.app
.build/release/kervan extension install # Brave/Chrome/Edge köprüsü
```

### Tarayıcı eklentisi (Brave / Chrome / Edge)

Eklenti mağazada değil, repoda gelir ve "paketlenmemiş" yüklenir:

1. `kervan extension install` ile yerel köprüyü (Native Messaging) kur
2. `brave://extensions` (ya da `chrome://extensions`) → **Geliştirici modu**'nu aç
3. **Paketlenmemiş öğe yükle** → repodaki `extension/` klasörünü seç
4. Eklenti kimliği manifest'teki `key` ile sabittir; ek ayar gerekmez

---

## ⚙️ İlk Kurulum ve Önerilen Ayarlar

1. **Sağlık kontrolü:** `kervan doctor` - araçları, servisi ve güncelleme durumunu gösterir
2. **Ayarlar (`⌘,`):** indirme klasörü, tür klasörleri, varsayılan kalite, altyazı, eşzamanlı indirme sayısı, yt-dlp otomatik güncelleme, pano izleme, oturum açılınca başlatma
3. **Görünüm:** Kervan menü çubuğu uygulaması olarak başlar; Ayarlar'da "Menü çubuğunda göster" ve "Dock'ta göster" ayrı ayrı açılıp kapanır. İkisi de kapalıysa arka planda çalışır, pencere için Kervan.app'i yeniden aç
4. **İmza doğrulaması (isteğe bağlı):** `brew install gnupg` - yt-dlp güncellemelerinin imzası da denetlenir
5. **Giriş isteyen siteler:** `--cookies auto|none|brave|firefox…` seçeneği; eklentiden gelen isteklerde tarayıcı çerezi kendiliğinden kullanılmaz, site giriş isterse "Tarayıcı çerezleriyle dene" düğmesi çıkar

> 💡 **İpucu:** Eklentiden indirilemeyen yerel ağ adreslerini (`localhost`, `192.168.x`, `.local`) uygulamadan ya da `kervan add` ile ekleyebilirsin.

---

## 🚀 Temel Kullanım

### Tarayıcıdan indirme

1. Videonun sağ üst köşesindeki **"Bu videoyu indir"** düğmesine tıkla
2. Videonun dosyası, yakalanan akışlar (HLS/DASH) ya da **Sayfadan indir (yt-dlp)** seçeneğini seç
3. Kalite listesinden seç (ör. "1080p60 · ~268 MB", "Yalnız ses")
4. Sağ tık → **Kervan ile indir** bağlantı, video ve sayfa için de çalışır; araç çubuğundaki **K** simgesi yakalanan medya sayısını rozetle gösterir

### Komut satırından indirme

```bash
kervan add <url> -w        # kuyruğa ekle ve bitene kadar izle
kervan add <sayfa> --all   # sayfadaki bütün videolar (--items 1,3)
kervan formats <url>       # kalite seçenekleri ve yaklaşık boyutlar
kervan list                # kuyruk (--all bitmişleri de gösterir)
kervan pause 3 · resume 3 · cancel 3 · retry 3 · rm 3
kervan reveal 3            # bitmiş dosyayı Finder'da göster
kervan get <url>           # servissiz, ön planda tek indirme
```

`add` / `get` seçenekleri: `-p best|1080p|720p|audio` (ya da `480p`, `1440p`, `2160p`), `-d <klasör>`, `--cookies`, `--referer`, `--name`.

### Menü çubuğu ve pano

- Menü çubuğundaki **↓** simgesi etkin indirmeleri gösterir; bağlantı yapıştırıp ekleyebilirsin
- Bağlantıyı kopyalayınca çıkan "Kervan'a ekle" önerisindeki **⃠** düğmesi o siteyi bir daha önermez (Ayarlar'dan geri alınır)

### Klavye kısayolları

| Kısayol | İşlev |
| ------- | ----- |
| `⌘N` | Ekleme penceresi (kalite listesi, klasör, altyazı) |
| `⌘,` | Ayarlar |

---

## ⚠️ Bilinen Sorunlar ve Çözümleri

| Sorun | Neden Olur | Çözüm |
| ----- | ---------- | ----- |
| İlk açılışta macOS uygulamayı engelliyor | Sürüm dosyaları notarize edilmemiş (ad-hoc imzalı) | `xattr -dr com.apple.quarantine Kervan.app kervan kervand kervan-native-host` ya da sağ tık → Aç |
| Menü çubuğunda simge görünmüyor | Thaw gibi menü çubuğu düzenleyicileri öğeyi gizli bölgeye park edebilir (repodaki notta bu şekilde teşhis edilmiş) | Thaw → Menu Bar Layout'ta Kervan'ı görünür bölüme sürükle |
| "Oturum açılınca başlat" çalışmıyor | Repo notuna göre ad-hoc imzalı uygulamada `SMAppService` çalışmayabilir | Hata Ayarlar'da gösterilir; kuyruk yine çalışır, uygulamayı elle aç |
| Site giriş istiyor | Eklenti istekleri çerezsiz gider | "Tarayıcı çerezleriyle dene" ya da `--cookies brave` |
| Yerel ağ adresi eklentiden inmiyor | Eklenti localhost, 192.168.x, `.local` adreslerini reddeder | Uygulamadan ya da `kervan add` ile ekle |
| DRM korumalı içerik inmiyor | Kapsam dışı | Desteklenmiyor |

---

## 🔗 Faydalı Bağlantılar

- 💾 [GitHub Sayfası](https://github.com/dogukannparlak/Kervan)
- 📦 [Releases](https://github.com/dogukannparlak/Kervan/releases)
- 📖 [Türkçe Kılavuz (README.tr)](https://github.com/dogukannparlak/Kervan/blob/main/README.tr.md)
- 🏗️ [Mimari Belgesi](https://github.com/dogukannparlak/Kervan/blob/main/docs/ARCHITECTURE.md)
- 🧰 [yt-dlp](https://github.com/yt-dlp/yt-dlp) · [aria2](https://aria2.github.io/)

---

## 📝 Notlar

> Kervan v0.5 aşamasındadır; imzasız dağıtım ve Apple Silicon ile sınırlı sürüm dosyaları nedeniyle şimdilik meraklı kullanıcılara yöneliktir. Telif hakkı olan içeriği indirme hakkına sahip olmak kullanıcının sorumluluğundadır; yt-dlp, ffmpeg, aria2 ve deno ayrı projelerdir ve kendi lisansları geçerlidir.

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


*Son güncelleme: 2026-11-30*
