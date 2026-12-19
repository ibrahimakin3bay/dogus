# Kaptan Şafak – Doğuş Basketbol Kural Okulu (Android)

Bu klasör, Kaptan Şafak uygulamasının Android (APK) projesidir.
Uygulama internetsiz çalışır, Kaptan Şafak telefonun kendi Türkçe sesiyle konuşur.

- Uygulama adı: **Kaptan Şafak**
- Paket adı: `com.dogusbasketbol.kaptansafak`
- Web dosyaları: `www/index.html` (uygulamanın tamamı bu dosyada)

---

## Yol 1 – GitHub ile APK (bilgisayara hiçbir şey kurmadan) ⭐ Önerilen

1. github.com'da yeni bir **boş depo** oluşturun (ör. `kaptan-safak`, Private olabilir).
2. Depo sayfasında **"uploading an existing file"** bağlantısına tıklayın.
3. Bu zip'in içindeki **tüm dosya ve klasörleri** sürükleyip bırakın
   (`.github` klasörü de dahil olmalı; görünmüyorsa gizli dosyaları gösterin) → **Commit changes**.
4. Üstteki **Actions** sekmesine gidin. "APK oluştur" işi kendiliğinden başlar (5–8 dakika).
   Başlamazsa: **APK oluştur → Run workflow**.
5. İş yeşil ✅ olunca içine tıklayın, en altta **Artifacts → Kaptan-Safak-APK**'yı indirin.
6. İnen zip'in içindeki **Kaptan-Safak.apk** dosyasını telefona atın ve açın.
   Telefon "bilinmeyen kaynak" uyarısı verirse o uygulama için izin verin.

Uygulamayı güncellemek için `www/index.html` dosyasını değiştirip yeniden yüklemeniz yeterli,
yeni APK otomatik oluşur.

## Yol 2 – Android Studio ile

Gerekenler: Node.js 20+, Android Studio (JDK 21 içinde gelir).

```bash
npm install
npx cap sync android
npx cap open android
```

Android Studio açılınca: **Build → Build App Bundle(s) / APK(s) → Build APK(s)**.
APK: `android/app/build/outputs/apk/debug/app-debug.apk`

Telefon USB ile bağlıysa doğrudan ▶ Run ile de kurabilirsiniz.

---

## Bilinmesi gerekenler

- **Ses:** Uygulama telefonun "Metin okuma" motorunu kullanır. Ses gelmezse:
  Ayarlar → Erişilebilirlik → Metin okuma çıkışı → Google motoru → Türkçe ses verisini indir.
- **Veriler:** Oyuncular, yıldızlar ve rozetler yalnızca o telefonda saklanır.
  Uygulama silinirse veya "verileri temizle" yapılırsa sıfırlanır.
- **Geri tuşu:** Herhangi bir ekranda ana sayfaya döner, ana sayfada uygulamayı kapatır.
- **Debug APK:** Bu yöntemle çıkan APK, aile ve takım içinde paylaşmak için uygundur.
  Google Play'e yüklemek için imzalı "release" sürüm gerekir (istendiğinde ayrıca hazırlanabilir).
