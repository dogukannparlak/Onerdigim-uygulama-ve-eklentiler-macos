# 🛠️ Mail Sender Extractor

> **Kısa Açıklama:** Gmail gelen kutunu göndericiye göre tarayıp toplu çöpe atmanı ve tek tıkla abonelikten çıkmanı sağlayan, yalnız kendi bilgisayarında çalışan uygulama.

v0.5.0 · macOS (sürüm mimarisi doğrulanamadı) · MIT / açık kaynak · E-posta temizliği

> 🤖 **Öneri:** Google Cloud kurulumunu bir yapay zeka ajanına (ör. Claude Code, Codex) yaptırabilirsin. Google girişini ve izin onaylarını kendin yap; `client_secret_….json` içeriğini sohbette paylaşma.

---

## 📌 Genel Bakış

Mail Sender Extractor, Gmail'ini (gelen kutusu, spam ve arşiv) tarar, mailleri gönderene göre gruplar ve seçtiğin göndericilerden gelen mailleri toplu olarak Çöp Kutusu'na taşıyıp abonelikten çıkmana yardım eder. Son silmeyi geri alabilirsin. Bütün bültenleri abonelik bağlantılarıyla listeler, abonelikten çıktıktan sonra mail atmaya devam eden göndericiyi uyarır ve yaptıklarının kaydını tutar. Arayüz yerel olarak çalışır ve posta kutusu işlemleri Gmail API üzerinden yapılır. Tek tıkla abonelikten çıkmayı onayladığında uygulama, göndericinin iletide belirttiği HTTPS adresine bir istek gönderebilir. macOS'ta kendi penceresinde açılan `.app` olarak da gelir.

> Bu uygulamayı Doğukan geliştiriyor.

![Mail Sender Extractor demo hesabında göndericiler, filtreler ve tarama eylemleri](assets/mail-sender-extractor/gonderici-listesi.jpg)

*Kaynak: [Mail Sender Extractor demo görseli, Doğukan Parlak](https://github.com/dogukannparlak/mail-sender-extractor/blob/main/doc-tr/screenshots/main.png), JPEG’e dönüştürüldü · Lisans: [MIT](https://github.com/dogukannparlak/mail-sender-extractor/blob/main/LICENSE)*

---

## ✨ Öne Çıkan Özellikler

- **Hızlı yeniden tarama** - Başlıklar önbelleğe alınır; sonraki taramalar yalnız yeni mailleri okur. Birkaç hesap aynı anda taranabilir
- **Gönderen başına tek satır** - Alan adı görünümü, arama, filtre, sıralama; modelsiz kategoriler (bülten, promosyon, bildirim, kişisel, spam)
- **Güvenli silme** - Mailler kalıcı silinmez, Gmail Çöp Kutusu'na taşınır; onay penceresi gerçek sayıyı gösterir, son işlem **geri alınabilir**
- **Korunan gönderenler** - Bir adresi ya da alan adını (`@banka.com`) kilitle; sunucu kilitli gönderenin silinmesini ve abonelikten çıkılmasını reddeder
- **Abonelikten çıkma** - Yalnız okunabilir bir çıkış bağlantısı (`List-Unsubscribe`) varsa görünür; tek tıkla çıkış (RFC 8058) göndericiyi onayladıktan sonra gönderilir
- **Abonelikler, Bildirimler, İşlem günlüğü** - Çıktığın halde mail atmaya devam eden göndericiler için uyarı; her hesap için ayrı kayıt
- **Çoklu hesap** - Her Gmail hesabı kendi Google Cloud istemcisiyle bağlanır; ortak proje ya da test kullanıcı listesi gerekmez
- **Demo modu** - Gmail hesabı olmadan sahte verilerle dene
- **İngilizce ve Türkçe arayüz**, yerleşik yardım sayfaları
- **Açık kaynak** - MIT lisanslı

---

## 📥 İndirme ve Kurulum

> Repoda Homebrew cask'i yoktur; kurulum GitHub `.dmg` dosyası ya da kaynaktan çalıştırmayla yapılır.

### Yöntem 1: macOS uygulaması (.dmg)

1. [Releases](https://github.com/dogukannparlak/mail-sender-extractor/releases/latest) sayfasından `Mail-Sender-Extractor-0.5.0.dmg` dosyasını indir
2. Uygulamayı **Applications** klasörüne sürükle
3. Sürümün imza durumunu yayın sayfasından kontrol et. macOS bir uyarı gösterirse [Apple’ın uyarı açıklamasına](https://support.apple.com/tr-tr/102445) göre ilerle.
4. Google Cloud istemcisini ve hesap eklemeyi uygulamadaki **Help** bölümü ya da [kurulum belgesi](https://github.com/dogukannparlak/mail-sender-extractor/blob/main/doc-tr/setup.md) anlatır

Veriler `~/Library/Application Support/Mail Sender Extractor/` altında tutulur.

### Yöntem 2: Kaynaktan çalıştırma

```bash
git clone https://github.com/dogukannparlak/mail-sender-extractor.git
cd mail-sender-extractor
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
DEMO=1 python app.py      # Gmail'siz demo; gerçek hesap için DEMO=1 olmadan: python app.py
```

`http://localhost:5050` adresini aç. Uygulamayı kullanırken terminal açık kalmalı; `Ctrl+C` durdurur.

---

## ⚙️ İlk Kurulum ve Önerilen Ayarlar

Önce **demo modunda** dene. Gerçek Gmail için her hesap kendi Google Cloud OAuth istemcisini kullanır (hesap başına yaklaşık 10 dakika):

1. **Proje oluştur:** [Google Cloud Console](https://console.cloud.google.com/)'a eklemek istediğin Gmail hesabıyla gir → yeni proje
2. **Gmail API'yi aç:** APIs & Services → Library → Gmail API → **Enable**
3. **Giriş ekranını kur:** Google Auth Platform → **Get started**; Audience: **External**
4. **Kendini test kullanıcısı yap:** Audience → Test users → hesabının adresini ekle. Yapmazsan giriş `Hata 403: access_denied` verir
5. **Gmail iznini ekle:** Data access → `https://www.googleapis.com/auth/gmail.modify` (mailleri Çöp Kutusu'na taşıyabilmek için)
6. **İstemci oluştur:** Clients → Create client → **Desktop app** → **Download JSON** (`client_secret_….json`). Dosyayı kimseyle paylaşma
7. **Uygulamada:** **+ Hesap ekle** → JSON dosyasını seç → Google penceresinde aynı hesabı seç. "Google bu uygulamayı doğrulamadı" uyarısında proje senin ve test modunda olduğu için **Devam** de → Gmail erişimine izin ver
8. **Gelen Kutusunu Tara**'ya bas


> 💡 **İpucu:** Proje "Testing" durumundaysa Google girişi yaklaşık 7 günde düşürür. O zaman **Hesabı çıkar**, aynı dosyayla yeniden ekle. Repodaki sürüm notu, bunu önlemek için yayın durumunu "In production" yapmayı öneriyor; bu durumda "doğrulanmamış uygulama" uyarısı çıkar. Google'ın güncel kuralları repoda doğrulanmamış.

Ayarlar uygulama içinde **Ayarlar (`⌘,`)** sayfasındadır: dil, varsayılan silme kapsamı (gelen kutusu / tüm mailler), Gmail kotası. Kaynaktan çalıştırırken `.env` kullanılır (`cp .env.example .env`).

---

## 🚀 Temel Kullanım

### Tarama ve temizlik

1. **Gelen Kutusunu Tara**'ya bas (birden fazla hesapta **Tüm hesapları tara**)
2. Göndericileri ara, filtrele ya da alan adı görünümünde aç; **Önizle** ile son konulara bak
3. Silmek istediklerini seç; kapsam olarak *yalnız gelen kutusu* ya da *tüm mailler*'i seç
4. Onay penceresindeki sayıyı kontrol edip onayla - mailler Çöp Kutusu'na gider
5. Yanlış olduysa **Geri al**; Gmail Çöp Kutusu'nu 30 gün sonra boşaltır

### Abonelikten çıkma

**İşleme başlamadan önce:** Tek tıkla çıkış, göndericinin belirttiği adrese bir HTTPS isteği gönderebilir. Bağlantı aboneliğe özel bir belirteç içerebilir. Maili Çöp Kutusu’na taşıma ve abonelikten çıkma ayrı işlemlerdir.

1. Satırdaki **Abonelikten çık** düğmesine bas (yalnız bağlantı varsa görünür)
2. Tek tıkla çıkış, göndericiyi onayladıktan sonra gönderilir; aksi halde sana açılacak bir bağlantı ya da `mailto:` adresi verilir
3. **Abonelikler** sayfasından durumu izle (çıkılmadı / çıkıldı / çıkıldı ama hâlâ mail atıyor); kendin çıktıysan **Çıktım** ile işaretle

### Hesap değiştirme

Üstteki hesap seçiciden geçiş yap; tarama, taşıma, geri alma ve abonelikten çıkma yalnız seçili hesapta yapılır.

### Yalnız CSV (komut satırı)

```bash
python extract_senders.py                   # tek hesap varsa onu
python extract_senders.py biri@gmail.com    # belirli bir hesap
```

---

## ⚠️ Bilinen Sorunlar ve Çözümleri

| Sorun | Neden Olur | Çözüm |
| ----- | ---------- | ----- |
| İlk açılışta macOS engelliyor | `.dmg` içindeki uygulama imzasız | Sağ tık → **Aç** |
| Giriş `Hata 403: access_denied` veriyor | Hesap, Google Cloud projesinde test kullanıcısı olarak eklenmemiş | Audience → Test users → hesabı ekle |
| Birkaç günde oturum düşüyor | Test modundaki Google projesinde giriş yaklaşık 7 günde sona eriyor | **Hesabı çıkar** → aynı dosyayla yeniden ekle; ya da yayın durumunu "In production" yap |
| İlk tarama uzun sürüyor | Gmail dakikada yaklaşık 300 mail okumaya izin veriyor (10.000 mail ≈ 35 dakika) | Bekle; sonraki taramalar yalnız yeni mailleri okur. Birkaç hesabı aynı anda tara |
| "Abonelikten çık" düğmesi yok | Göndericide okunabilir çıkış bağlantısı yok | Bağlantı olmayan göndericide düğme gösterilmez; mailleri silebilirsin |
| Google "uygulama doğrulanmadı" diyor | Proje test modunda ve kişisel | **Devam** de |

---

## 🔗 Faydalı Bağlantılar

- 💾 [GitHub Sayfası](https://github.com/dogukannparlak/mail-sender-extractor)
- 📦 [Releases](https://github.com/dogukannparlak/mail-sender-extractor/releases)
- 📖 [Türkçe Belgeler](https://github.com/dogukannparlak/mail-sender-extractor/blob/main/doc-tr/README.md)
- 🛠️ [Kurulum (Google Cloud istemcisi)](https://github.com/dogukannparlak/mail-sender-extractor/blob/main/doc-tr/setup.md)
- 🔑 [İzinleri Yönet (Google Hesabı)](https://myaccount.google.com/permissions)

---

## 📝 Notlar

> Uygulama maillerini silmez, Çöp Kutusu'na taşır; yine de önemli göndericileri **Korunan gönderenler**'e eklemek iyi bir alışkanlıktır. Hesap bilgileri (`client_secret_….json`, giriş anahtarı) yalnız bilgisayarında kalır; bu dosyaları kimseyle paylaşma. Uygulamanın Google'daki iznini kaldırmak için Google Hesabı → İzinleri Yönet sayfasını kullan.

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
