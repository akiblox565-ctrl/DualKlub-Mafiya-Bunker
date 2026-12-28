# Dual Klub: Mafiya & Bunker — GitHub + Avtomatik APK

Ushbu loyiha ichida **tayyor o'yin (`index.html`)** hamda uni hech qanday dastur (Android Studio) o'rnatmasdan GitHub serverida avtomatik **Android `.apk`** faylga aylantiradigan **GitHub Actions** skripti mavjud.

## 1-qadam: GitHub'ga yuklash
1. Shu ZIP arxivni papkaga oching (unzip qiling).
2. GitHub'da yangi repository oching (masalan: `dual-klub-game`).
3. Papka ichidagi **barcha fayl va papkalarni** — shu jumladan yashirin **`.github`** papkasini ham — repository'ga yuklang (`git push`, GitHub Desktop yoki `Upload files` orqali).
   - *Eslatma:* Agar brauzerda `.github` papkasi ko'rinmasa, kompyuterda "Hidden files" (Yashirin fayllar)ni yoqing yoki GitHub'da `Add file -> Create new file` bosib `.github/workflows/build-apk.yml` nomli fayl yarating va shu fayl matnini joylashtiring.

## 2-qadam: Tayyor APK ni yuklab olish
1. Fayllar `main` branch'ga yuklangach, repository'da **Actions** bo'limini oching.
2. **Build Android APK** jarayoni avtomatik boshlanadi (~1–2 daqiqa).
3. Yashil belgi chiqqach, bosib kiring va pastdagi **Artifacts** bo'limidan **`DualKlub-Mafiya-Bunker-APK`** ni yuklab oling.
4. ZIP ichidagi `DualKlub-Mafiya-Bunker.apk` ni telefoningizga o'rnating.

## 3-qadam (ixtiyoriy): Canvas'dagi eski versiyani qo'yish
Agar ushbu chatning o'ng tomonidagi Preview (Canvas) oynasidan saqlangan `index.html` faylingizni APK qilishni istasangiz, uni GitHub repository'ning asosiy (root) papkasidagi `index.html` o'rniga almashtirib qo'ying — GitHub Actions APK ni avtomatik qayta yig'ib beradi!

## GitHub Pages (Brauzerda ochish uchun)
Repository -> **Settings** -> **Pages** -> **Branch: `main` / `/ (root)`** -> **Save**.

## APK ichidagi imkoniyatlar
- **2 xil dunyo dizayni**: `Mafiya` (Midnight Noir Gold) va `Bunker` (Retro-Industrial Amber & CRT Green)
- **Aqlli AI botlar** + **Bitta telefonda (Pass & Play)** maxfiylik pardasi bilan
- **Haqiqiy skanerlanadigan offline QR-kod** (Hotspot / xona havolasi uchun)
- **Kam trafik (2G/3G) rejimi** — tashqi CDN/shrift/API yo'q, 100% oflayn ishlaydi
- **Ovozli chat paneli va mikrofon sinovi**: Android WebView ichida `https://appassets.androidplatform.net/` xavfsiz origin orqali `RECORD_AUDIO` ruxsati bilan ishlaydi
