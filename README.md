# Neo Calculator — Android APK loyihasi

Bu loyiha HTML/CSS/JavaScript kalkulyatorini Android ilovasiga aylantirish uchun tayyorlangan.

## 1. Kerakli dasturlar
- Node.js LTS
- Android Studio
- Android SDK

## 2. Kompyuterda Android loyihasini yaratish
ZIP faylni oching. Loyiha papkasida terminal/CMD ochib quyidagilarni ketma-ket bajaring:

```bash
npm install
npx cap add android
npx cap sync android
npx cap open android
```

Android Studio ochilgach, Gradle sinxronizatsiyasi tugashini kuting.

## 3. APK yig‘ish
Android Studio menyusidan:
**Build → Build Bundle(s) / APK(s) → Build APK(s)**

Tayyor APK odatda shu papkada bo‘ladi:
`android/app/build/outputs/apk/debug/app-debug.apk`

## 4. GitHub orqali APK olish
1. GitHub’da yangi repository yarating.
2. ZIP ichidagi barcha fayllarni repository’ga yuklang.
3. `Actions` bo‘limiga kiring.
4. `Build Android APK` workflow ishga tushadi.
5. Ish tugagach, workflow sahifasidagi **Artifacts** qismidan `neo-calculator-debug-apk` faylini yuklab oling.

Eslatma: GitHub Actions birinchi marta Android loyihasini yaratib, APK yig‘adi. APK — test/debug varianti. Play Store uchun alohida release signing talab qilinadi.
