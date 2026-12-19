# شبكة توب نت (TOP NET) — مستودع التحديثات الهوائية (OTA)

مستودع إصدارات وتحديثات تطبيق **شبكة توب نت** لأندرويد.

## هيكل المستودع
``text
.
├── version.properties         # ملف الإصدار الحالي للتطبيق
└── ota/
    ├── version.json           # ملف الإصدار الرسمي الذي يقرأه التطبيق
    ├── CHANGELOG.md           # السجل الكامل للتغييرات
    └── changelog/
        └── v1.0.0.txt         # ملاحظات كل إصدار
``

## طريقة إصدار تحديث جديد
1. عدّل قيم الإصدار في `version.properties`.
2. أضف ملاحظات الإصدار في `ota/changelog/v{VERSION_NAME}.txt`.
3. ابنِ نسخة `Release` (يتم تحديث `ota/version.json` تلقائياً عبر مهمة `updateOtaManifest`).
4. ارفع ملف الـ APK إلى **GitHub Releases** تحت الوسم `v{VERSION_NAME}` باسم `topnet-v{VERSION_NAME}.apk`.
5. ارفع التغييرات إلى الفرع `main`.
