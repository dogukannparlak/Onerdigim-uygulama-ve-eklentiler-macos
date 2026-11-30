# 🛠️ WheelClick

> **Kısa Açıklama:** Trackpad ve Magic Mouse'a orta tık ekleyen menü çubuğu uygulaması; MiddleClick'in aynı geliştiriciden gelen resmi halefi.

v1.1.21 · macOS 12+ (Apple Silicon / Intel) · Ücretsiz temel + tek seferlik $4.99 · Pencere ve Masaüstü

---

## 📌 Genel Bakış

Mac'in trackpad'inde ve Magic Mouse'unda orta tuş yoktur; tarayıcıda bağlantıyı yeni sekmede açmak, sekmeyi kapatmak ya da CAD/3D uygulamalarında kaydırmak için orta tık gerekir. **WheelClick**, [MiddleClick](MiddleClick.md)'in geliştiricisi Arthur Ginzburg'un sıfırdan yeniden yazdığı resmi halefidir. MiddleClick'in sunduğu üç parmakla tık ve üç parmakla dokunma WheelClick'te kalıcı olarak ücretsizdir; Magic Mouse desteği, ek hareketler ve eklentiler tek seferlik ücretle açılır.

Uygulamanın penceresi ve Dock simgesi yoktur; her şey menü çubuğundaki tek menüden yönetilir. Her hareketin yanında ölçülmüş enerji tüketimi gösterilir.

> MiddleClick kaldırılmadı: GPL-3.0 olarak ücretsiz kalıyor ve `brew install --cask middleclick` çalışmaya devam ediyor, ama yeni özellik gelmeyecek (geliştiricinin SSS'si).

![WheelClick orta tık hareketleri ve ücretsiz/ücretli ayrımı](assets/wheelclick/hareketler-cizim.png)

*Çizim: Claude ile üretildi*

---

## ✨ Öne Çıkan Özellikler

- **Dört trackpad hareketi** - Üç parmakla tık (varsayılan açık), üç parmakla dokunma, `fn` + tık ve Force Click (daha derine basma)
- **Magic Mouse desteği** - Üç parmakla tık (varsayılan), ortada tek parmakla tık, iki parmakla tık, üç parmakla dokunma; trackpad ayarlarından bağımsız
- **Eklentiler (varsayılan kapalı)** - Middle-Drag (Blender, Fusion, FreeCAD'de kaydırma/döndürme; `⌥` + sürükleme Blender'ın "Emulate 3 Button Mouse" düzeniyle aynı), üç parmakla kaydırarak ses/parlaklık, Windows tarzı otomatik kaydırma (Autoscroll)
- **Uygulama bazlı kontrol** - Öndeki uygulamayı tek tıkla yok say ya da yalnız izin verilen uygulamalarda çalıştır
- **Three Finger Drag ile uyumlu** - Sistemin üç parmakla sürükleme özelliği açıkken de iki özellik birlikte çalışır (Middle-Drag eklentisi hariç)
- **Kendini onarma** - macOS olay dinleyicisini kapattığında yeniden etkinleştirir ("bir anda çalışmayı bıraktı" sorununa karşı)
- **Tek izin** - Yalnız Erişilebilirlik izni; Girdi İzleme ya da çekirdek uzantısı gerekmez

---

## 📥 İndirme ve Kurulum

### Yöntem 1: Resmi indirme (Önerilen)

1. [wheelclick.app](https://wheelclick.app/) adresine git → **Download for macOS**
2. İndirilen, Apple tarafından onaylanmış (notarize) `WheelClick.dmg` dosyasını aç
3. Uygulamayı **Applications** klasörüne sürükle ve çalıştır

Doğrudan bağlantı: [WheelClick.dmg (GitHub Releases)](https://github.com/artginzburg/WheelClick-Community/releases/latest/download/WheelClick.dmg)

### Yöntem 2: Homebrew (geliştiricinin tap'i)

```bash
brew install artginzburg/tap/wheelclick
```

> WheelClick resmi Homebrew Cask deposunda değil; komut geliştiricinin kendi tap'ini kullanır.

### Yöntem 3: Mac App Store

[WheelClick: Middle Click - App Store](https://apps.apple.com/app/wheelclick-middle-click/id6793554096)

> App Store sürümü yalnız trackpad'i destekler; **Magic Mouse desteği için doğrudan indirilen sürümü** kullan. App Store'dan satın aldıysan [wheelclick.app/upgrade](https://wheelclick.app/upgrade) ile ücretsiz olarak doğrudan sürüme geçebilirsin.

---

## ⚙️ İlk Kurulum ve Önerilen Ayarlar

1. **Erişilebilirlik izni (zorunlu):** Sistem Ayarları → Gizlilik ve Güvenlik → **Erişilebilirlik** → WheelClick'i aç
2. **MiddleClick'i kapat:** İkisi aynı anda çalışırsa orta tık iki kez gönderilebilir; MiddleClick'i çıkar ve giriş öğelerinden kaldır. MiddleClick ayarları WheelClick'e taşınmaz (geliştiricinin bilinçli tercihi)
3. **Girişte başlat:** Menü çubuğu simgesi → **Launch at Login**
4. **Hareketleri seç:** Menüde her hareket bir satır; açıp kapatmak için tıkla. Varsayılan ayarlar çoğu kullanıcıya yeter
5. **Kullanım verisi:** Uygulama günde bir kez rastgele bir kurulum kimliğiyle anonim hareket sayıları gönderir; kapatmak için **About WheelClick** içindeki anahtarı kullan

---

## 🚀 Temel Kullanım

| Hareket | Ne yapar | Sürüm |
| ------- | -------- | ----- |
| Üç parmakla tık | Orta tık | Ücretsiz |
| Üç parmakla dokunma | Orta tık (Dokunarak Tıkla ayarını izler) | Ücretsiz |
| `fn` + tık | Her cihazda orta tık | Ücretli |
| Force Click | Daha derine basınca orta tık | Ücretli |
| Magic Mouse hareketleri | Fare üzerinde orta tık | Ücretli |
| Eklentiler | Middle-Drag, üç parmakla kaydırma, Autoscroll | Ücretli |

- **Tarayıcıda:** Bağlantıya orta tık → yeni sekmede açılır; sekmeye orta tık → sekme kapanır
- **Bir uygulamada kapatmak:** O uygulama öndeyken menüden **Ignore App**
- **Geçici olarak durdurmak:** Menüden **Pause**

### Fiyatlandırma

| Plan | Fiyat | İçerik |
| ---- | ----- | ------ |
| Free | $0 | Üç parmakla tık ve dokunma, tüm güncellemeler; hesap gerekmez |
| WheelClick | $4.99 tek seferlik (euro bölgesinde €4.99) | `fn` + tık, Force Click, Magic Mouse, tüm eklentiler, uygulama bazlı kontrol; 2 Mac |
| Patron | $9.99 | Hepsi + 5 Mac + destekçi duvarında ad |

> Ücretli özellikler için 14 günlük deneme var; deneme bitince yalnız ücretsiz iki hareket çalışmaya devam eder. Lisans anahtarını kaybedersen [müşteri portalından](https://polar.sh/wheelclick/portal) satın aldığın e-postayla geri alabilirsin.

---

## ⚠️ Bilinen Sorunlar ve Çözümleri

| Sorun | Olası neden | Çözüm |
| ----- | ----------- | ----- |
| Orta tık iki kez açılıyor | MiddleClick de çalışıyor | MiddleClick'i kapat ve giriş öğelerinden çıkar |
| Hiç orta tık yok | Erişilebilirlik izni verilmemiş | Sistem Ayarları → Erişilebilirlik → WheelClick'i aç; gerekirse kaldırıp yeniden ekle |
| Middle-Drag çalışmıyor | Sistemin Three Finger Drag özelliği açık | İkisi aynı hareketi kullanır; menüdeki uyarıdaki bağlantıdan ayarı değiştir |
| Magic Mouse hareketleri yok | App Store sürümü | Doğrudan indirilen sürüme geç ([wheelclick.app/upgrade](https://wheelclick.app/upgrade)) |
| Bazı uygulamalarda istemeden orta tık | O uygulamada hareket çakışıyor | **Ignore App** ya da izin listesi modu |

---

## 🔗 Faydalı Bağlantılar

- 🌐 [Resmi Web Sitesi](https://wheelclick.app/)
- 💾 [GitHub (sürümler ve sorun bildirimi)](https://github.com/artginzburg/WheelClick-Community)
- 🏪 [Mac App Store](https://apps.apple.com/app/wheelclick-middle-click/id6793554096)
- 🔒 [Gizlilik](https://wheelclick.app/privacy)
- 🖱️ [MiddleClick (önceki uygulama)](https://github.com/artginzburg/MiddleClick)

---

## 📝 Notlar

> MiddleClick'ten geçiş için en sade yol: ücretsiz sürümü kur, üç parmakla tıkın aynı çalıştığını gör, Magic Mouse ya da CAD uygulaması kullanıyorsan 14 günlük denemeyle ücretli özellikleri dene. WheelClick'in kaynak kodu açık değil; GitHub deposu sürüm dosyaları, çeviriler ve sorun bildirimi içindir.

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
