# حزمة مشروع أملاك (Capacitor APK)

المحتويات:
- `www/index.html`: واجهة تطبيق أملاك (مع حماية `amlak_app_state_v3` وبيانات سنابل الخير وتبعية العقار والمداخل والوحدات المطوية).
- `package.json`: حزم Capacitor 6.
- `capacitor.config.json`: إعداد التطبيق باسم **أملاك** (`com.amlak.app`).
- `android_patches/`: ملف `strings.xml` وملاحظات `AndroidManifest.xml`.

خطوات البناء:
1. فك ضغط الملف على جهازك.
2. افتح الطرفية داخل المجلد ونفّذ:
   npm install
   npx cap add android
   npx cap sync android
3. انسخ `android_patches/app/src/main/res/values/strings.xml` إلى `android/app/src/main/res/values/strings.xml`.
4. افتح `android` في Android Studio ثم Build -> Build APK(s).
