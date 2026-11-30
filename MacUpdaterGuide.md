# 🛠️ MacUpdaterGuide

> **Kısa Açıklama:** Homebrew, App Store ve kendini güncelleyen uygulamaları tek yerden izleyip güncelleyen menü çubuğu uygulaması ve güncelleme motoru (Mac Software Manager).

v1.7.1 · macOS 14+ (Apple Silicon / Intel, universal) · MIT / açık kaynak · Sistem / güncelleme yönetimi

---

## 📌 Genel Bakış

Mac Software Manager iki katmandan oluşur: işi yapan bir zsh güncelleme motoru ve onu yöneten SwiftUI menü çubuğu uygulaması (MacUpdaterGuide). Mac'indeki her uygulamanın ve komut satırı aracının nereden geldiğini, güncelleme bekleyip beklemediğini ve Homebrew'in onu yönetip yönetemeyeceğini gösterir. Elle kurduğun uygulamaları ayarlarını kaybetmeden Homebrew'e devredebilir. Menü anında açılır çünkü gösterilen her şey arka planda yenilenen önbellekten okunur. Motor uygulamanın içinde gelir; ayrıca kurulum adımı yoktur.

> Bu uygulamayı Doğukan geliştiriyor.

---

## ✨ Öne Çıkan Özellikler

- **Tek yerden güncelleme** - Homebrew formula ve cask'leri, `mas` ile App Store uygulamaları, Sparkle appcast ya da GitHub sürüm akışıyla güncellenen uygulamalar
- **Anlık menü** - Gösterilen her şey önbellekten gelir; Homebrew ya da ağ beklenmez
- **Canlı ilerleme** - Menü çubuğu ve Güncellemeler sayfası şu an ne yapıldığını gösterir
- **Dürüst geçmiş** - Güncellemeden sonra her paket yeniden denetlenir; başarısız olan başarısız diye kaydedilir
- **Kaynağıyla birlikte envanter** - Her uygulama simgesi, sürümü ve kaynağıyla (Homebrew, App Store, Setapp, Apple, elle kurulmuş)
- **CLI Tools sayfası** - Homebrew formülleri kategorilere ayrılır; npm, pipx, uv, Cargo, Go kurulumları ve `.pkg` makbuzları da listelenir
- **Homebrew'e Taşı** - Elle kurulu uygulamalar için uygun cask'i bulur, eşleşmenin ne kadar güvenilir olduğunu söyler ve yerinde devreder; tarama hiçbir şeyi değiştirmez
- **Doğrulanmış kendini güncelleme** - Terminalden kurulu motor, yalnız indirilen dosya yayımlanan `SHA256SUMS` ile eşleşirse kendini değiştirir
- **İsteğe bağlı uygulama değiştirme** - Varsayılan olarak kapalı; açılırsa Team ID, kod imzası, Gatekeeper ve (varsa) Sparkle EdDSA imzası geçmeden hiçbir şey yazılmaz; `.pkg` hiç kabul edilmez
- **Ayrıntılı denetim** - Uygulamayı yok say, takip yöntemini düzelt, cask eşlemesi yap, web sitesi / GitHub bağlantısını düzelt
- **Yerel bildirimler** ve **Türkçe / İngilizce arayüz** (yeniden başlatmadan değişir)

---

## 📥 İndirme ve Kurulum

> Repoda Homebrew cask'i yoktur; uygulama GitHub sürüm dosyalarından kurulur.

### Yöntem 1: GitHub Releases (Önerilen)

1. [Releases](https://github.com/dogukannparlak/mac_software_manager/releases/latest) sayfasından indir:
   - `MacUpdaterGuide-1.7.1-macOS-universal.dmg` (sürükle-bırak kurulum) ya da
   - `MacUpdaterGuide-1.7.1-macOS-universal.zip` (daha küçük)
2. İstersen `SHA256SUMS.txt` ile doğrula: `shasum -a 256 MacUpdaterGuide-1.7.1-macOS-universal.dmg`
3. `MacUpdaterGuide.app` dosyasını **Applications** klasörüne sürükle
4. Rehberdeki paket ad-hoc imzalı olarak belgelenmiş. İndirdiğin sürümün bilgilerini yayın sayfasından kontrol et.

**Doğrulanamayan geliştirici:** Önce paketin resmî sürüm sayfasından geldiğini ve yayıncı varsa sağlama toplamını doğrula. **Hasarlı, değiştirilmiş veya zararlı yazılım bildirimi:** Paketi çalıştırma. Resmî kaynaktan yeniden indirip doğrula. Uyarı sürerse sürümün yayıncısına bildir. [Apple’ın açılış uyarıları açıklaması](https://support.apple.com/tr-tr/102445).

### Yöntem 2: Terminalden motor kurulumu (isteğe bağlı)

Uygulama motoru zaten içinde taşır. Yalnız terminalden kullanmak ya da taşıma sihirbazını çalıştırmak istersen:

```bash
git clone https://github.com/dogukannparlak/mac_software_manager.git
cd mac_software_manager
./setup_mac.sh
```

Betik motoru `~/Library/Application Support/MacSoftwareUpdater/` altına kurar; indirdiği her dosyayı yayımlanan `SHA256SUMS` ile doğrular. Tüm bayraklar için `./setup_mac.sh --help`.

> Motor `brew` olmadan çalışmayı reddeder; Homebrew yüklü değilse: [brew.sh](https://brew.sh) adresindeki komutu Terminal'de çalıştır. App Store güncellemeleri için `mas` isteğe bağlıdır (`brew install mas`).

---

## ⚙️ İlk Kurulum ve Önerilen Ayarlar

1. **Kurulum sayfası:** Homebrew ya da `mas` eksikse uygulama bunları önerir. Homebrew'in resmi kurulumu Terminal'de açılır (yönetici parolası orada istenir; uygulama parola sormaz). İkisi de varsa sayfa hiç çıkmaz
2. **Açılışta başlat:** Ayarlar → Genel → Open at login (macOS'un Giriş Öğeleri üzerinden kaydolur)
3. **Yalnız menü çubuğu:** Ayarlar → Genel → *Menu bar only* Dock simgesini kaldırır
4. **Arka planda ya da Terminal'de güncelleme:** Güncellemeler varsayılan olarak arka planda çalışır; Terminal penceresi Ayarlar → Genel'de isteğe bağlıdır (Terminal, iTerm2, Warp, Alacritty, Ghostty)
5. **Eş zamanlı güncelleme sayısı:** Ayarlar → Genel → *Simultaneous Updates*
6. **Diğer kaynaklar:** Ayarlar → Updates → *Also look beyond Homebrew* - npm, pipx, uv, Cargo, Go vb. listelemeyi açar / kapatır
7. **Uygulama değiştirme (isteğe bağlı):** Ayarlar → Updates'ten açılır; varsayılan kapalıdır

> 💡 **İpucu:** Taşıma taramasında "Ready to move" grubundaki uygulamaları toplu devredebilirsin (`brew install --cask --adopt`); başarısız bir deneme yüklü uygulamaya dokunmaz. "Unverified" etiketli eşleşmeleri taşımadan önce cask sayfasından kontrol et.

---

## 🚀 Temel Kullanım

### Tek güncellemenin sonucunu izleme

1. Menü çubuğundaki sayı bekleyenleri gösterir. İşlemi yapmak için MacUpdaterGuide penceresini aç.
2. **Updates** bölümünde bir uygulama seç. Kaynağını, kurulu sürümünü ve hedef sürümünü kontrol edip yalnız o satırın güncelleme eylemini çalıştır.
3. İşlem bittiğinde **History** aç. Aynı uygulama ve kaynağa ait en yeni satırı bul.
4. İşlem başarısız görünürse satırdaki nedeni incele. Örneğin kaynak yalnız manuel güncelleme sunuyorsa yayıncıya yönlendiren bağlantıyı kullan.

### Kenar çubuğu sayfaları

| Sayfa | Ne yapar |
| ----- | -------- |
| **Updates** | Bekleyen güncellemeler kaynağa göre gruplanır; tek tek ya da hepsini güncelle, istemediğini gizle. *Check Homebrew* Homebrew ve tap bilgisini yeniler |
| **Installed Apps** | Tüm uygulamalar; kaynağa göre filtre ve arama. Satırdaki "…" menüsü: web sitesi, takip yöntemi, cask eşleme, yok sayma |
| **CLI Tools** | Homebrew formülleri kategorilere ayrılır, altında diğer kaynaklar |
| **History** | Son 7 ya da 30 gün; başarısızlıklar da görünür |
| **Guide** | Uygulama içi rehber (EN / TR) |
| **Settings** | General, Updates, Tracked Apps, Name Mapping, Move to Homebrew, Ignored Apps, Advanced, About |

![MacUpdaterGuide · Güncellemeler (çizim)](assets/macupdaterguide/guncelleme-cizim.png)

*Çizim: Codex ile üretildi · Menü çubuğundaki gösterge ile uygulama penceresinin görevi.*

### Menü çubuğu simgesi

| Durum | Anlamı |
| ----- | ------ |
| Onay işareti | Bekleyen güncelleme yok |
| Ok işareti + sayı | Bekleyen güncelleme sayısı |
| Dönen ok | Önbellek yenileniyor |

Menü yalnız bakmak içindir; denetim uygulama penceresindedir.

### Terminalden

```bash
~/Library/Application\ Support/MacSoftwareUpdater/update_system.1h.sh run all
```

### Kaldırma

Ayarlar → Uninstall, neyin silineceğini yoluyla birlikte listeler; önce **Dry run** yapılabilir. Terminalden: `~/Library/Application Support/MacSoftwareUpdater/uninstall.sh --list` / `--all --dry-run`.

---

## ⚠️ Bilinen Sorunlar ve Çözümleri

| Sorun | Neden Olur | Çözüm |
| ----- | ---------- | ----- |
| İlk açılışta macOS uyarısı | Uyarı türüne göre değişir | Kurulumdaki paket doğrulama adımına dön |
| Apple'ın kendi uygulamaları (iMovie, GarageBand…) güncellenmiyor | `mas` bunları çoğu zaman göremez | İzlenir ama güncellemeyi App Store'dan yap |
| iPhone / iPad uygulamaları listede yok | `mas` sınırlaması | Çözüm yok; App Store'dan güncelle |
| Setapp uygulamaları atlanıyor | `/Applications/Setapp/` kasıtlı olarak atlanır, Setapp kendi güncelleyicisini kullanır | Setapp'ten güncelle |
| `.pkg` indirmesi kurulmuyor | Yalnız `.dmg` ve `.zip` kabul edilir; `.pkg` yayıncı sayfasını açar | Yayıncının sayfasından elle kur |
| Bazı uygulamalar otomatik değiştirilemiyor | Düz "Apple Development" sertifikasıyla imzalı uygulamalar Gatekeeper'dan geçmez | Elle kur (bilinçli davranıştır) |
| Taşıma sırasında bazı cask'ler taşınamıyor | pkg / yönetici gerektiren cask'ler ya da hedef yolu uyuşmayan uygulamalar (ör. `~/Applications`) | Satır nedenini yazar; yönetici gerektirenlerde gösterilen `brew install --cask <token>` komutunu kendin çalıştır |
| Beta (Develop) kanalı çalışmıyor | README'ye göre `develop` dalı yayımlanmamış | Stable (Main) kanalında kal |

---

## 🔗 Faydalı Bağlantılar

- 💾 [GitHub Sayfası](https://github.com/dogukannparlak/mac_software_manager)
- 📦 [Releases](https://github.com/dogukannparlak/mac_software_manager/releases)
- 📖 [Türkçe README](https://github.com/dogukannparlak/mac_software_manager/blob/main/README.tr.md)
- 📝 [CHANGELOG](https://github.com/dogukannparlak/mac_software_manager/blob/main/CHANGELOG.md)
- 🔒 [Güvenlik Politikası](https://github.com/dogukannparlak/mac_software_manager/blob/main/SECURITY.md)
- 🧱 [Önbellek Biçimi](https://github.com/dogukannparlak/mac_software_manager/blob/main/CACHE_FORMAT.md)

---

## 📝 Notlar

> Motor kendi durumunu yalnız `~/Library/Application Support/MacSoftwareUpdater/` altına yazar. Uygulama içi motor, uygulamayla birlikte güncellenir; yalnız terminalden kurulu motor kendini günceller. Güvenlik açığı bildirimleri için herkese açık issue değil, SECURITY.md'deki yol izlenmelidir.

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
