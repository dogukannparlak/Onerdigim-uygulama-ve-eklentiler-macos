# 🛠️ DigUp

> **Kısa Açıklama:** Mac'indeki fotoğrafları, PDF'leri, belgeleri, ses/video kayıtlarını ve kodu dosya adına değil, içeriğine göre (anlamla) arayan; tamamen cihaz üzerinde çalışan, açık kaynaklı arama aracı.

v0.6.2 · macOS 14+ (yalnızca Apple Silicon) · MIT / açık kaynak · Arama ve dosya bulma

---

## 📌 Genel Bakış

DigUp, seçtiğin klasörlerdeki dosyaları okuyup indeksler; sonra "kiralama sözleşmesindeki evcil hayvan maddesi" ya da "plajdaki köpek" gibi kendi cümlelerinle arama yapmanı sağlar. Sonuç, dosyanın kendisine değil doğrudan ilgili sayfaya veya ses/video anına açılır. Proje README'sine göre Google DeepMind'ın EmbeddingGemma 2 modelini kullanır ve indekslenen hiçbir şey bilgisayarından çıkmaz; hesap ve telemetri yoktur. Spotlight dosya adı, metin ve üst veriye göre arar; DigUp ise dosyanın ne gösterdiğine veya ne anlattığına göre de arar. README'ye göre ikisi yan yana sorunsuz çalışır.

![DigUp anlamsal arama penceresi: ses kaydında içerik araması](assets/digup/arama.png)

*Kaynak: [ARahim3/DigUp](https://github.com/ARahim3/DigUp) README/docs görseli · Lisans: MIT*

---

## ✨ Öne Çıkan Özellikler

- **Anlama göre arama** - Fotoğraf, PDF, belge, ses, video ve (açarsan) kod tek bir aramada taranır
- **Tam isabet** - Fatura numarası, hata kodu, isim gibi kesin ifadeler yazıldığı gibi eşleşir; Mac'te ekran görüntülerinin içindeki metin de okunur
- **Sayfaya / ana atlama** - PDF'i ilgili sayfada, ses ve videoyu ilgili anda açar
- **100'den fazla dil** - İngilizce bir sorgu başka dildeki bir notu bulabilir; tersi de geçerli (model her dilde eşit güçlü olmayabilir)
- **Gizlilik** - Model bir kez indirilir, güncelleme kontrolü günde bir kez yapılır (kapatılabilir); dosyalarınla ilgili hiçbir şey gönderilmez
- **Sadece okur** - Dosyalarını değiştirmez, taşımaz, yüklemez
- **Kod araması** - Varsayılan olarak kapalıdır; açınca sorguyu `code:` ile başlatıp kodun ne yaptığını anlatırsın, sonuç editöründe ilgili satırda açılır
- **Hassas içerik atlanır** - Anahtar, sertifika, parola dosyaları, `.ssh` gibi gizli klasörler, uygulamalar ve önbellekler okunmaz; yalnızca iCloud'da duran (indirilmemiş) dosyalar indirilmez
- **Otomatik güncelleme** - Mac uygulaması tek tıkla güncellenir (Sparkle)

---

## 📥 İndirme ve Kurulum

### Yöntem 1: Homebrew (Önerilen)

```bash
brew install --cask arahim3/tap/digup
```

> DigUp resmi Homebrew deposunda değil, geliştiricinin kendi tap'indedir; bu yüzden komutta `arahim3/tap/` öneki gerekir. Homebrew yüklü değilse: [brew.sh](https://brew.sh) adresindeki komutu Terminal'de çalıştır.

### Yöntem 2: Resmi İndirme

1. [GitHub Releases](https://github.com/ARahim3/DigUp/releases/latest) sayfasından Mac için `.dmg` dosyasını indir
2. `DigUp.app` dosyasını **Applications** klasörüne sürükle
3. İlk açılışta Gatekeeper uyarısı çıkarsa: Sistem Ayarları → Gizlilik ve Güvenlik → Yine de Aç

> ⚠️ README'ye göre DigUp yalnızca GitHub Releases sayfasında ve [digup.arahim.dev](https://digup.arahim.dev) adresinde yayımlanır; DigUp sunan başka siteler projeye ait değildir, oralardan indirme.

---

## ⚙️ İlk Kurulum ve Önerilen Ayarlar

1. **Modeli indir:** İlk açılışta model bir kez indirilir (865 MB; boş disk alanına dikkat)
2. **Klasörleri seç:** Aranacak klasörleri (tamamını ya da yalnızca bazı alt klasörlerini) işaretle; DigUp her klasör için ilk taramanın bu bilgisayarda ne kadar süreceğini gösterir
3. **İlk tarama bir kez yapılır:** README'ye göre birkaç yüz dosya için birkaç dakika, büyük bir İndirilenler klasörü için bir saate kadar sürebilir; sonrasında yeni dosya birkaç saniye içinde aranabilir olur
4. **Kısayolu dene:** Herhangi bir uygulamada `Shift + Cmd + Space` (değiştirilebilir)
5. **Kod araması (isteğe bağlı):** Ayarlar → Code bölümünden aç ve klasörleri seç
6. **QuickTime izni:** Video bir anda QuickTime Player'da açılırken macOS, DigUp'un QuickTime'ı kontrol etmesine izin verip vermediğini bir kez sorar (README'ye göre IINA da desteklenir)
7. **Gereksiz klasörleri hariç tut:** Ayarlar'dan atlanacak klasör veya dosya türleri eklenebilir

> 💡 **İpucu:** DigUp menü çubuğunda yaşar; oradan indekslemenin durumunu görebilir, duraklatabilir veya Ayarlar'ı açabilirsin.

---

## 🚀 Temel Kullanım

### Dosya arama

1. `Shift + Cmd + Space` ile arama panelini aç
2. Ne aradığını kendi cümlenle yaz (ör. "plajdaki köpek", "uyku hakkında konuşulan yer")
3. `↓` / `↑` ile sonuçlarda gez, `Enter` ile aç (PDF sayfada, ses/video anında)
4. `Space` ile büyük önizleme göster

**Örnek sorgu:** İndekslenen bir klasörde, içinde “toplantı gündemi” geçen bir belge ara. Sonuçtan dosya yolunu aç. Dosya hiç görünmüyorsa önce klasörün seçilen indeks kapsamına girip girmediğine bak.

### Kod arama

`code:` ile başla ve kodun ne yaptığını anlat (ör. `code: retry a failed call with backoff`) ya da bir ad yaz (ör. `code: refreshAccessToken`). Önce Ayarlar'dan kod aramasını açmış olmalısın.

**Örnek sorgu:** İndekse eklenmiş örnek projede bir işlev adı veya kod satırında geçen kısa bir ifade ara. Sonucu açıp eşleşen dosyanın doğru projede olduğunu doğrula.

### Klavye kısayolları (Mac)

| Kısayol | İşlev |
| ------- | ----- |
| `Shift + Cmd + Space` | Arama panelini aç (değiştirilebilir) |
| `↓` `↑` | Sonuçlarda gez |
| `Enter` | Sonucu aç (PDF sayfada, kayıt/video anında, kod satırda) |
| `Space` | Büyük önizleme (bir sonuca gelince) |
| `Cmd + Enter` | Finder'da göster |
| `Cmd + C` | Dosyayı kopyala |
| `Cmd + O` | Aynı aramayı resim ızgarası ve filtrelerle büyük pencerede aç |

---

## ⚠️ Bilinen Sorunlar ve Çözümleri

| Sorun | Neden Olur | Çözüm |
| ----- | ---------- | ----- |
| Kurulum başarısız / uygulama açılmıyor | DigUp yalnızca Apple Silicon ve macOS 14+ destekler | Intel Mac veya macOS 13 ve altında kullanılamaz; sistem gereksinimini kontrol et |
| `brew install --cask digup` "Cask not found" der | Cask resmi depoda değil, geliştiricinin tap'inde | `brew install --cask arahim3/tap/digup` komutunu kullan |
| İlk açılış uzun sürüyor | Model (865 MB) indiriliyor ve ilk tarama yapılıyor | Bu bir kereliktir; DigUp klasör başına tahmini süreyi gösterir. Büyük klasörleri başta hariç tutabilirsin |
| Video QuickTime'da ilgili ana açılmıyor | QuickTime'ı kontrol izni verilmemiş olabilir | macOS'un sorduğu izni onayla; sonradan Sistem Ayarları → Gizlilik ve Güvenlik → Otomasyon bölümünden de kontrol edebilirsin |
| Kod aramasında sonuç çıkmıyor | Kod araması varsayılan olarak kapalı; ayrıca git/`package.json` içeren proje klasörlerinde yalnızca ekran görüntüleri okunur | Ayarlar → Code'dan aç ve ilgili klasörleri seç |
| Çince, Japonca, Tayca gibi dillerde tam kelime araması zayıf | README'ye göre boşluksuz yazılan diller kelimelere bölünmüyor; ekran görüntüsü metni ise yaklaşık 25 dilde tanınıyor | Anlam bazlı arama bu diller için de çalışır; tam kelime eşleşmesine güvenme |

---

## 🔗 Faydalı Bağlantılar

- 🌐 [Resmi Web Sitesi](https://digup.arahim.dev)
- 💾 [GitHub Sayfası](https://github.com/ARahim3/DigUp)
- 📥 [GitHub Releases](https://github.com/ARahim3/DigUp/releases/latest)
- 🍺 [Homebrew Tap](https://github.com/arahim3/homebrew-tap)
- 🧠 [EmbeddingGemma 2 (Hugging Face)](https://huggingface.co/google/embeddinggemma-2)
- 📄 [MIT Lisansı](https://github.com/ARahim3/DigUp/blob/main/LICENSE)

Kaldırma (README'ye göre): `brew uninstall --cask --zap digup` uygulamayı, modeli ve indeksleri kaldırır. Elle yapmak istersen `DigUp.app` ile `~/Library/Application Support/DigUp` klasörünü sil.

---

## 📝 Notlar

> DigUp, Spotlight'ın yerini almaz; "dosya adını hatırlamıyorum ama ne anlattığını biliyorum" durumları için tamamlayıcıdır. Model ve indeks diskte yer kaplar (model 865 MB). Bu rehber Mac sürümünü anlatır; proje Windows ve Linux için beta sürümler de sunar. Rehberde yazan sürüm (0.6.2) Homebrew cask'indeki ve kurulu olan sürümdür.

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
