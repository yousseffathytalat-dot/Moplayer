# 🎵 MoPlayer (MoKnight)

مشغّل موسيقى أندرويد هادي وسريع، مكتوب بـ **Kotlin** و **XML Views** ومبني على **Media3 ExoPlayer**.

![Android](https://img.shields.io/badge/Android-7.0%2B-3DDC84) ![Kotlin](https://img.shields.io/badge/Kotlin-native-7F52FF) ![Media3](https://img.shields.io/badge/Media3-1.5.1-2F6BFF)

## ✨ المميزات

- **مكتبة تلقائية:** بيجيب الأغاني من جهازك، ومعاها قسم للتسجيلات.
- **قوائم تشغيل ومفضلة** مع حفظها واسترجاعها من ملف.
- **بحث ذكي:** بيتجاهل التشكيل وفروق الهمزات وبيسامح في الغلطات الإملائية.
- **تشغيل:** متتالي، عشوائي، تكرار، من غير فجوة بين الأغاني.
- **تحكم في الصوت:** معادل صوتي وباس، رفع الصوت حتى x3، السرعة، ومؤقّت النوم.
- **خمس أنيميشنات لفتح المشغّل:** انزلاق، فقاعة، شلّال، تمدّد وعمق ونبض، قطرات ونافذة.
- **تعديل** اسم الأغنية ووصفها وصورتها، وتحميل الأغلفة من النت (اختياري).
- **تحكم من برّه التطبيق:** الإشعارات وشاشة القفل والسماعة والبلوتوث.
- **عربي و English** مع ٦ خطوط.

## 📥 التحميل

من تبويب **Actions** في الريبو، افتح آخر Build ناجح ونزّل `MoPlayer-debug-apk` أو `MoPlayer-release-apk` من **Artifacts**.

## 🛠️ البناء

المطلوب: JDK 17 و Android SDK 35.

```bash
git clone <رابط الريبو>
cd MoPlayer
./gradlew assembleDebug
```

على ويندوز استخدم `gradlew.bat assembleDebug`، أو افتح المشروع في Android Studio واضغط Run.

### مفتاح التوقيع (للنسخة الرسمية)

```bash
bash scripts/make_keystore.sh
```

السكريبت بيطبع أربع قيم تتضاف في **Secrets** بتاعة الريبو: `MO_KEYSTORE_B64` و `MO_STORE_PASSWORD` و `MO_KEY_ALIAS` و `MO_KEY_PASSWORD`.

> ⚠️ ماترفعش `moplayer.jks` ولا `keystore.properties` على الريبو، واحتفظ بنسخة منهم في مكان آمن.

## 📂 أهم الملفات

| الملف | وظيفته |
|---|---|
| `MainActivity.kt` | الشاشات والإعدادات |
| `Engine.kt` | التشغيل والمعادل والعشوائي |
| `PlaybackService.kt` | التشغيل في الخلفية والإشعارات |
| `Store.kt` و `Db.kt` | فحص الجهاز وقاعدة البيانات |
| `OpenAnim.kt` و `OpenFx.kt` | أنيميشنات فتح المشغّل |
| `Search.kt` | البحث |

## 🤝 المساهمة

قبل أي تعديل اقرأ [`AGENTS.md`](AGENTS.md): كل تغيير لازم يزوّد الرقم في `README_VERSION.md` ويتسجّل في `README_CHANGELOG.md`.

## 👤 المطوّر

إنشاء وتصميم: **يوسف فتحي طلعت** — MoKnight

صلِّ على محمد ﷺ
