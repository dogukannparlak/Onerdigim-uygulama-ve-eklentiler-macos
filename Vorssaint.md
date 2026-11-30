# 🛠️ Vorssaint

> **Kısa Açıklama:** Tek bir menü çubuğu simgesinde uygulama bazlı ses mikserini, sistem monitörünü, uygulama/pencere değiştiriciyi, pano geçmişini, ekran görüntüsü ve kaydını, uygulama kaldırıcıyı ve daha fazlasını toplayan ücretsiz, açık kaynaklı araç seti.

v3.4.5 · macOS 14+ (yalnızca Apple Silicon) · GPL-3.0 veya üstü / açık kaynak · Menü çubuğu araç seti

---

## 📌 Genel Bakış

Vorssaint, Mac kullanıcılarının genelde tek tek satın aldığı yardımcı araçları (uygulama bazlı ses, sistem monitörü, pencere yönetimi, pano geçmişi, uygulama kaldırıcı vb.) tek bir menü çubuğu uygulamasında toplar. Projeye göre hesap, telemetri ve abonelik yoktur. Özelliklerin hepsini kullanmak zorunda değilsin: kullanmadığın özellikleri kurmayabilir, sonradan kaldırabilirsin; kaldırılan özellik yüklenmez ve arayüzden kaybolur. Kapsamı tek amaçlı araçlara (ör. Rectangle, Maccy) kıyasla çok geniştir; hangi özelliklerin gerekli olduğuna karar vermek sana kalır.

![Vorssaint özellik merkezi ekranı](assets/vorssaint/features-hub.png)

*Kaynak: [vorssaint/vorssaint-utils](https://github.com/vorssaint/vorssaint-utils) README/docs görseli · Lisans: GPL-3.0*

![Vorssaint menü çubuğu paneli: uygulama bazlı ses mikseri](assets/vorssaint/panel-mixer.png)

*Kaynak: [vorssaint/vorssaint-utils](https://github.com/vorssaint/vorssaint-utils) README/docs görseli · Lisans: GPL-3.0*

![Vorssaint menü çubuğu paneli: sistem monitörü](assets/vorssaint/panel-system.png)

*Kaynak: [vorssaint/vorssaint-utils](https://github.com/vorssaint/vorssaint-utils) README/docs görseli · Lisans: GPL-3.0*

---

## ✨ Öne Çıkan Özellikler <!-- toc-modules -->

- **Ses mikseri**<!-- toc-module --> - Uygulama başına ses seviyesi, %100 üstüne yükseltme, uygulama bazlı çıkış cihazı; ses sürücüsü gerekmez
- **Sistem monitörü**<!-- toc-module --> - CPU, GPU, bellek, sıcaklık, pil sağlığı, ağ trafiği, uyarılar; menü çubuğunda canlı değerler
- **Fan kontrolü (beta)**<!-- toc-module --> - Manuel fan hızı veya sıcaklık eğrisi
- **Uygulama / pencere değiştirici**<!-- toc-module --> - Canlı önizleme ve arama; Dock önizlemesi, pencere yerleşimi (snap), Dock tıklama davranışları
- **Pano ve metin**<!-- toc-module --> - Pano geçmişi (metin, görsel, dosya), düz metin yapıştırma, metin kısayolları (snippets), Shelf
- **Ekran yakalama**<!-- toc-module --> - Ekran görüntüsü, ekran kaydı, ekrandan metin kopyalama (OCR), renk seçici
- **Uygulama yönetimi**<!-- toc-module --> - Güncelleme denetimi, temizleyici, kaldırıcı, Homebrew yöneticisi, port yöneticisi
- **Enerji ve ekran**<!-- toc-module --> - Keep awake (uyanık tut), harici ekran parlaklığı, MacBook Pro XDR için ekstra parlaklık
- **Fare ve klavye**<!-- toc-module --> - Pürüzsüz kaydırma, kaydırma yönü, orta tık, yan tuşlar, fare ivmesini kapatma
- **Dynamic Island / notch**<!-- toc-module --> - Müzik, bildirim, takvim, zamanlayıcı ve indirmeleri notch çevresinde gösterir
- **Gizlilik** - Ağ yalnızca görebildiğin işlemlerde kullanılır (güncelleme kontrolü, hız testi, Homebrew, isteğe bağlı şarkı sözü araması, geçici paylaşım bağlantıları)
- **Çok dilli** - Uygulama bir düzineden fazla dili destekler

---

## 📥 İndirme ve Kurulum

### Yöntem 1: Homebrew (Önerilen)

```bash
brew install --cask vorssaint
```

> Homebrew yüklü değilse: [brew.sh](https://brew.sh) adresindeki komutu Terminal'de çalıştır.

### Yöntem 2: Resmi İndirme

1. [GitHub Releases](https://github.com/vorssaint/vorssaint-utils/releases) sayfasından `.dmg` dosyasını indir (bilgi için [vorssaint.com](https://vorssaint.com))
2. `Vorssaint.app` dosyasını **Applications** klasörüne sürükle
3. Resmi sürümler Apple Developer ID ile imzalı ve notarize edilmiştir; Gatekeeper uyarısı beklenmez. Kendin derlediysen veya gayriresmî bir kopya kullanıyorsan: Applications'ta sağ tıkla → Aç ya da Sistem Ayarları → Gizlilik ve Güvenlik → Yine de Aç

> Homebrew cask'ine göre uygulama kendi kendini günceller (`auto_updates`).

---

## ⚙️ İlk Kurulum ve Önerilen Ayarlar

Vorssaint bir menü çubuğu uygulamasıdır; açıldıktan sonra Dock'ta değil menü çubuğunda simgesini ara.

1. **Önce özellikleri seç:** Ayarlar'daki Features (özellik) merkezinden yalnızca kullanacaklarını kur veya hazır bir ön ayarla başla; kurulum yalnızca seçtiklerinin gerektirdiği izinleri ister
2. **Erişilebilirlik:** Sistem Ayarları → Gizlilik ve Güvenlik → Erişilebilirlik → Vorssaint. Kaydırma yönü, pencere yerleşimi, uygulama değiştirici, Dock önizleme, orta tık, düz metin yapıştırma gibi özellikler için gerekir
3. **Ekran Kaydı:** Pencere önizlemeleri, ekran görüntüsü, ekrandan metin kopyalama ve ekran kaydı için gerekir (vermezsen değiştirici uygulama simgelerine döner)
4. **Sistem Sesi Kaydı (System Audio Recording):** Ses mikseri, isteğe bağlı equalizer ve kayıtlarda sistem sesi için
5. **Diğer izinler (hepsi isteğe bağlı):** Mikrofon (ekran kaydında sesin), Kamera (kamera aynası), Takvim, Bluetooth, Dosyalar ve Klasörler (indirme izleme), Bildirimler, Tam Disk Erişimi (daha derin uninstaller taraması), Otomasyon (Finder işlemleri), Uygulama Yönetimi
6. **Kısayollar:** README'ye göre özelliklerin kısayolları tek bir yerden yönetilir (Ayarlar'daki kısayol bölümü)

> 💡 **İpucu:** Vorssaint hangi iznin hangi özellik tarafından kullanıldığını gösterir ve artık hiçbir özelliğin kullanmadığı bir izin verdiysen bunu söyleyip kaldırma kısayolu sunar. İzinler: [izin rehberi](https://github.com/vorssaint/vorssaint-utils/blob/main/docs/PERMISSIONS.md).

---

## 🚀 Temel Kullanım

### Uygulama bazlı ses

Menü çubuğu panelindeki mikserden uygulamaların sesini ayrı ayrı ayarla; sessiz bir uygulamayı %100 üstüne yükselt. Müziği hoparlörden, aramayı kulaklıktan vermek için uygulama bazlı çıkış seç. (Sistem Sesi Kaydı izni gerekir.)

**İlk iş:** Ses çalan bir uygulama açıkken menü çubuğundan ses panelini aç. Yalnız o uygulamanın kaydırıcısını değiştir ve diğer seslerin etkilenmediğini kontrol et. İsmi listede yoksa uygulamanın ses üretip üretmediğine bak.

### Uygulama kaldırma ve temizlik

Uninstaller ile bir uygulamayı sil: önbellek, tercih ve yardımcı dosyaları Çöp Kutusu'na taşımadan önce gözden geçirebilirsin. Cleaner önbellek ve günlükleri elle ya da zamanlanmış temizler.

### Ekran görüntüsü ve kayıt

Ekran yakalama seçicisinden ekran görüntüsü, ekran kaydı, metin tanıma veya renk seçiciyi seç; çıktı yalnızca sen isteyince oluşur, paylaşım bağlantısı da yalnızca açıkça seçersen üretilir.

### Hızlı panel

Sık kullanılan araçların yüzen paletini `Ctrl + Cmd + V` ile aç (README'deki varsayılan kısayol).

---

## ⚠️ Bilinen Sorunlar ve Çözümleri

| Sorun | Neden Olur | Çözüm |
| ----- | ---------- | ----- |
| Uygulama açılmıyor / Dock'ta yok | Menü çubuğu uygulaması olduğu için Dock'ta görünmez; gayriresmî/kendi derlemende Gatekeeper engelleyebilir | Menü çubuğundaki simgeye bak; derleme ise sağ tık → Aç veya Gizlilik ve Güvenlik → Yine de Aç |
| Bir özellik hiçbir şey yapmıyor | Gerekli macOS izni verilmemiş veya takılmış | Sistem Ayarları → Gizlilik ve Güvenlik'te Vorssaint'in açık olduğunu kontrol et; açıksa kapatıp tekrar aç |
| Pencere önizlemeleri yerine uygulama simgeleri görünüyor | Ekran Kaydı izni yok | Ekran Kaydı'nı aç; macOS uygulamayı kapatıp açmanı isteyebilir |
| Ses mikseri uygulamaları ayarlayamıyor | Sistem Sesi Kaydı izni yok | Sistem Ayarları → Gizlilik ve Güvenlik → Ekran ve Sistem Sesi Kaydı → Vorssaint |
| Finder'da taşıma işlemi hiçbir şey yapmıyor | Finder için Otomasyon izni reddedilmiş | Gizlilik ve Güvenlik → Otomasyon → Vorssaint için Finder'a izin ver |
| İzin verilmiş görünüyor ama uygulama "yok" diyor | Eski, ad-hoc imzalı bir derlemeye verilmiş izin eşleşmiyor | `tccutil reset All com.vorssaint.utils` ile izinleri sıfırla (yalnızca Vorssaint için) ve yeniden ver |
| Kurulamıyor | Yalnızca Apple Silicon ve macOS 14+ destekleniyor | Intel Mac veya macOS 13 ve altında kullanılamaz |
| Tam kaldırma | Tercihler, giriş öğesi ve izinler de kalır | `brew uninstall --cask vorssaint`; tam temizlik için depodaki `Tools/uninstall.sh` betiği |

---

## 🔗 Faydalı Bağlantılar

- 🌐 [Resmi Web Sitesi](https://vorssaint.com)
- 💾 [GitHub Sayfası](https://github.com/vorssaint/vorssaint-utils)
- 📥 [GitHub Releases](https://github.com/vorssaint/vorssaint-utils/releases)
- 🔐 [İzin Rehberi](https://github.com/vorssaint/vorssaint-utils/blob/main/docs/PERMISSIONS.md)
- 🛠️ [Sorun Giderme](https://github.com/vorssaint/vorssaint-utils/blob/main/docs/TROUBLESHOOTING.md)
- 🔒 [Gizlilik](https://github.com/vorssaint/vorssaint-utils/blob/main/docs/PRIVACY.md)
- 📝 [Değişiklik Günlüğü](https://github.com/vorssaint/vorssaint-utils/blob/main/CHANGELOG.md)
- 🆘 [Destek](https://github.com/vorssaint/vorssaint-utils/blob/main/SUPPORT.md)
- 📦 [Homebrew Cask](https://formulae.brew.sh/cask/vorssaint)

---

## 📝 Notlar

> Vorssaint tek uygulamada Rectangle, Maccy, AltTab, DockDoor, MonitorControl, Mos, MiddleClick, AppCleaner gibi bu rehberdeki birçok aracın işlevlerine denk özellikler barındırır. Aynı işi yapan araçları birlikte çalıştırmak gereksiz olabilir; bir özelliği Vorssaint'ten kullanacaksan ilgili ayrı aracı kapatmayı düşün. Kaynak kod GPL kapsamındadır; ad, logo ve görünüm ise ayrıca TRADEMARKS.md ile korunur, resmî sürümler yalnızca geliştiriciden gelir.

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
