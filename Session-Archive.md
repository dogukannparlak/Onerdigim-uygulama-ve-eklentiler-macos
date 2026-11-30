# 🛠️ Session Archive

> **Kısa Açıklama:** Claude Code oturum geçmişin için yerel, salt okunur ve aranabilir web arayüzü; makinende zaten duran kayıtları sohbet görünümünde gösterir.

v0.7.0 · macOS (sürüm dosyası yalnız Apple Silicon; Python ile her yerde) · MIT / açık kaynak · Geliştirici aracı

---

## 📌 Genel Bakış

`claude --resume` bir oturuma devam etmek için iyidir ama eski bir konuşmada bir şey bulmak için değildir. Session Archive, Claude Code'un makinede sakladığı kayıtları (`~/.claude/projects`) okur ve tarayıcıda ya da kendi penceresinde, tam metin aramalı bir arşiv olarak gösterir. Bağımlılık, hesap ya da bulut yoktur; hiçbir veri bilgisayardan çıkmaz ve API salt okunurdur. Claude Code'un eski kayıtları saklama süresi sonunda silmesine karşı yedekleme komutu da içerir.

> Bu uygulamayı Doğukan geliştiriyor.

![Session Archive örnek verilerle oturum araması ve konuşma görünümü](assets/session-archive/oturum-arama.jpg)

*Kaynak: [Session Archive ekran görüntüsü, Doğukan Parlak](https://github.com/dogukannparlak/claude-session-archive/blob/main/docs/screenshots/session-light.png), boyutlandırıldı ve JPEG’e dönüştürüldü · Lisans: [MIT](https://github.com/dogukannparlak/claude-session-archive/blob/main/LICENSE)*

---

## ✨ Öne Çıkan Özellikler

- **`claude --resume` ile aynı başlıklar** - Başlık kayıtlarını okur; yoksa ilk mesajı kullanır
- **Sohbet görünümü** - Markdown, kopyalama düğmeli kod blokları, sonuçlarıyla eşleşmiş kapanabilir araç kartları
- **"Bunu ben mi yazdım?"** - Skill içerikleri, IDE bağlamı, alt ajan raporları gibi kullanıcı sayılan ama sana ait olmayan kayıtlar kapalı gelir
- **Kaynak ikonları** - Oturumun masaüstü uygulamasından, terminalden, VS Code'dan, SDK'dan ya da (tahmini) Obsidian'dan başladığını gösterir; kaynak filtresi vardır
- **Tüm oturumlarda tam metin arama** - Vurgulu alıntılar ve klasör filtresiyle
- **Gerçek zaman çizgisi** - İlk/son mesaj, toplam süre ve 15 dakikadan uzun boşlukları saymayan *aktif süre*
- **Yedekleme** - `session-archive backup` yalnız ekler/yeniler, hiçbir şey silmez
- **Yerel ve güvenli** - Yalnız loopback'e bağlanır, Host başlığını denetler, sıkı CSP uygular
- **Türkçe / İngilizce arayüz**, açık / koyu tema, oturum başına JSON dışa aktarma, `claude --resume <id>` komutunu tek tıkla kopyalama
- **Açık kaynak** - [MIT](https://github.com/dogukannparlak/claude-session-archive/blob/main/LICENSE) lisanslı; ürün logoları sahiplerinin ticari markasıdır

---

## 📥 İndirme ve Kurulum

> Repoda Homebrew cask'i yoktur.

### Yöntem 1: macOS uygulaması (.dmg)

1. [Releases](https://github.com/dogukannparlak/claude-session-archive/releases/latest) sayfasından `Session-Archive-0.7.0.dmg` dosyasını indir (Apple Silicon)
2. `Session Archive` uygulamasını **Applications** klasörüne sürükle
3. Bu paket için imza ve notarization durumunu sürüm sayfasından kontrol et.

**Doğrulanamayan geliştirici:** Önce paketin resmî sürüm sayfasından geldiğini ve yayıncı varsa sağlama toplamını doğrula. **Hasarlı, değiştirilmiş veya zararlı yazılım bildirimi:** Paketi çalıştırma. Resmî kaynaktan yeniden indirip doğrula. Uyarı sürerse sürümün yayıncısına bildir. [Apple’ın açılış uyarıları açıklaması](https://support.apple.com/tr-tr/102445).

### Yöntem 2: Python ile (Python 3.9+)

Paket bağımlılığı yoktur.

```bash
git clone https://github.com/dogukannparlak/claude-session-archive.git
cd claude-session-archive
PYTHONPATH=src python3 -m session_archive      # ya da: make run
```

`http://127.0.0.1:8765/` açılır; `Ctrl+C` durdurur. Kurmak istersen: `pip install .` sonra `session-archive`. Kendi pencerende açmak için: `pip install ".[desktop]"` sonra `session-archive app`.

---

## ⚙️ İlk Kurulum ve Önerilen Ayarlar

Hiçbir ayar zorunlu değildir. Uygulama `~/.claude/projects` klasörünü okur (`$CLAUDE_CONFIG_DIR` tanımlıysa onun `projects` klasörünü).

1. **Ayarlar sayfası:** kenar çubuğundaki **⚙** ya da uygulama menüsünde **Settings… (`⌘,`)** - klasörler, kaynak ikonları ve boşta kalma süresi anında uygulanır; port ve "tarayıcıyı aç" bir sonraki açılışta. Uygulamada ayarlar `~/Library/Application Support/Session Archive/.env` dosyasına yazılır
2. **Yedek klasörü ekle:** `CLAUDE_FOLDERS=~/.claude/projects, ~/Documents/claude-yedek/projects` ya da `--projects-dir` bayrağını tekrarlayarak canlı ve yedek kayıtları birlikte gör
3. **Otomatik yenileme:** açık konuşma varsayılan olarak 5 saniyede bir yenilenir (`REFRESH_SECONDS`, `0` = kapalı)
4. **Komutla pencere:** `START_IN=app` ayarı `session-archive` komutunu tarayıcı yerine pencerede açar

> 💡 **İpucu:** Claude Code eski kayıtları `cleanupPeriodDays` süresi sonunda siler. `session-archive backup --dry-run` ile neyin kopyalanacağına bak, sonra `session-archive backup` çalıştır; yedek klasörü aynı özel konuşmaları içerir, bu yüzden paylaşılan ya da git'e giren yerlerden uzak tut.

---

## 🚀 Temel Kullanım

### Arama ve gezinme

1. Arşivi aç; kenar çubuğunda oturumlar `claude --resume` başlıklarıyla listelenir
2. `/` ile aramaya odaklan, yazdıkça tüm oturumlarda tam metin arama yapılır
3. `↑` / `↓` ile oturumlar arasında gez, bir oturuma tıkla
4. Kaynak ikonuna ya da klasöre göre süz

### Bir oturuma devam etme

Arşiv uygulamasında oturumu bulup kimliğini doğrula. Oturuma devam etme işlemi aşağıdaki akışta terminalden gerçekleşir.

Oturumdaki kopyalama düğmesi `cd … && claude --resume <id>` komutunu panoya alır; terminale yapıştır.

### Yedekleme

```bash
session-archive backup --dry-run          # neyin kopyalanacağını göster
session-archive backup                    # ~/Documents/claude-session-backup/projects içine kopyala
session-archive backup --dest ~/guvenli   # klasörü seç
session-archive backup --all              # terminal oturumları da
```

### Klavye kısayolları

| Kısayol | İşlev |
| ------- | ----- |
| `/` | Aramaya odaklan |
| `↑` / `↓` (arama kutusunda) | Oturumlar arasında gez |
| `Esc` | Arama kutusundan çık |
| `Ctrl / ⌘ + B` | Kenar çubuğunu gizle / göster |
| `⌘ + ,` | Ayarlar (uygulama menüsü) |

---

## ⚠️ Bilinen Sorunlar ve Çözümleri

| Sorun | Neden Olur | Çözüm |
| ----- | ---------- | ----- |
| macOS ilk açılışta uyarı gösteriyor | Uyarı türüne göre değişir | Kurulumdaki paket doğrulama adımına dön |
| `.dmg` Intel Mac'te çalışmıyor | Release notuna göre uygulama arm64 Mac'te üretilmiş | Python ile çalıştır (Yöntem 2) |
| Bir şey yanlış ya da boş görünüyor | `.jsonl` biçimi kararlı bir API değil; Claude Code güncellemesi değiştirebilir | Ayrıştırıcı savunmacı yazılmıştır; sorunu repoda issue olarak bildir |
| Obsidian ikonu yanlış oturumda çıkıyor | Obsidian tahmindir: terminal oturumundan ayırt edilemez | Ayarlardan ikonu kapat ya da klasöre özel ikon ver |
| Eski oturumlar kayboldu | Claude Code saklama süresi sonunda kayıtları siler | `session-archive backup` düzenli çalıştır ya da `~/.claude/settings.json` içinde `cleanupPeriodDays` değerini yükselt (disk alanı bedeli var) |
| "82 sa" süre gösteriyor | Toplam süre boşlukları da sayar | *Aktif süre* 15 dakikadan uzun boşlukları saymaz |

---

## 🔗 Faydalı Bağlantılar

- 💾 [GitHub Sayfası](https://github.com/dogukannparlak/claude-session-archive)
- 📦 [Releases](https://github.com/dogukannparlak/claude-session-archive/releases)
- 📖 [Türkçe README](https://github.com/dogukannparlak/claude-session-archive/blob/main/README.tr.md)
- 🖥️ [Masaüstü Uygulaması Belgesi](https://github.com/dogukannparlak/claude-session-archive/blob/main/docs/DESKTOP.md)
- ⚙️ [Yapılandırma (TR)](https://github.com/dogukannparlak/claude-session-archive/blob/main/docs/CONFIGURATION.tr.md)
- 🔒 [Güvenlik Politikası](https://github.com/dogukannparlak/claude-session-archive/blob/main/SECURITY.md)

---

## 📝 Notlar

> Kayıtlar kod, gizli anahtar ve kişisel veri içerebilir; araç bunları yerelde tutmak için tasarlanmıştır. Dinleme seçeneğini başka ağ arayüzlerine açmak bilerek yoktur. Kayıtları ya da ekran görüntülerini asla bir depoya ekleme. Anthropic, Microsoft ya da Obsidian ile bağlantılı değildir.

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
