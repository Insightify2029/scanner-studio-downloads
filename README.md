# Scanner Studio — التحميلات الرسمية

تطبيق سطح مكتب لويندوز لمسح المستندات من أي ماسح ضوئي (WIA) وتحويلها إلى **PDF قابل للبحث** — OCR عربي/إنجليزي، وضع الدفعة من المغذي، ومحرّر صفحات.

## ⬇️ تحميل آخر إصدار

**[افتح أحدث إصدار من Scanner Studio](https://github.com/Insightify2029/scanner-studio-downloads/releases/latest)**

أو تصفّح جميع الإصدارات: https://github.com/Insightify2029/scanner-studio-downloads/releases

> الرابط أعلاه يوجّهك دائمًا لآخر إصدار منشور — لا تحتاج تبحث عن رقم النسخة.

## التحديث التلقائي

هذا الريبو **خاص (Private)**. التطبيق المثبّت يتحقق من آخر إصدار عبر GitHub API (PrivateGitHubProvider) عند التشغيل وكل 4 ساعات باستخدام مفتاح قراءة محلي على جهاز المالك (<userData>/update-token.txt أو SCANNER_STUDIO_UPDATE_TOKEN)، ثم ينزّل التحديث في الخلفية ويعرض زر «تثبيت التحديث وإعادة التشغيل». لا يُشحَن أي رمز سرّي داخل المثبّت.

## متطلبات التشغيل

- Windows 10/11 (64-bit)
- أي ماسح ضوئي أو طابعة متعددة الوظائف مدعومة عبر WIA (Brother، Epson، Canon، HP، وغيرها)
- لا حاجة لتثبيت Python أو Tesseract — المحرك مضمّن في المثبّت

## ملفات الإصدار

كل إصدار منشور هنا يحتوي:

| الملف | الوصف |
|---|---|
| Scanner-Studio-Setup-<version>.exe | المثبّت الكامل (NSIS) |
| Scanner-Studio-Setup-<version>.exe.blockmap | ملف التحديث التفاضلي (ينزّل الفروق فقط) |
| latest.yml | ملف قناة التحديث الذي يقرأه التطبيق |

---

**ملحوظة:** هذا الريبو مخصص للتنزيلات والتحديثات فقط. كود المصدر يُحفظ في Insightify2029/scanner-studio.