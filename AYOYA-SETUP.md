# آيويا | Ayoya

مشروع قارئ الروايات Android/Kotlin محفوظ هنا كمستودع فرعي (Git submodule) من المشروع المفتوح NovelLibrary.

- المصدر الأصلي: https://github.com/gmathi/NovelLibrary
- الالتزام المثبت: 396e219c0bed072886f8fcea1d4a0cf506b0f893
- الترخيص الأصلي للمصدر: Apache-2.0؛ أبقِ ملف LICENSE والإشعارات الأصلية كما هي.

## تهيئة المشروع

من جذر هذا المستودع وعلى فرع `ayoya-library`:

```bash
git submodule update --init --recursive
cd Ayoya
git apply ../ayoya-branding.patch
```

بعدها افتح مجلد `Ayoya` في Android Studio.

## بناء نسخة Debug

يتطلب المشروع JDK 17 وAndroid SDK المناسبين. بحسب تعليمات المصدر، أمر البناء هو:

```bash
./gradlew assembleNormalDebug
```

قد تتطلب عملية البناء إعداد Firebase الخاص بالمشروع. لا تضع مفاتيح أو ملفات أسرار في Git؛ أضف إعداداتك محليًا فقط.

## ملاحظات

- هذا الفرع منفصل عن `master`؛ لم يتم تغيير مشروع AiVideoGenerator الأصلي.
- مجلد `Ayoya` يُحمّل عبر Git submodule، ولذلك يجب تنفيذ أمر التهيئة أعلاه بعد الاستنساخ.
- ملف `ayoya-branding.patch` يطبق تغييرات الاسم والعلامة التجارية الأولية: اسم التطبيق «آيويا»، واسم مشروع Gradle، وREADME.
