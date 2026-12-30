# قالب تحويل مشاريع GitHub Pages إلى تطبيق Android

قالب جاهز لبوابة عربية تجمع مشاريع الويب المنشورة على GitHub Pages داخل تطبيق Android من نوع **Trusted Web Activity (TWA)**. يفتح التطبيق صفحات الويب مباشرة، لذلك تحديث الموقع أو قائمة المشاريع لا يحتاج إعادة بناء APK.

## الموجود في القالب

- `app-hub/`: بوابة عربية متجاوبة، RTL، تتحمل شاشات الهاتف واللوحي، وتدعم البحث.
- `app-hub/projects.json`: قائمة المشاريع وإعدادات الاسم والألوان والنصوص والمسافات. تُقرأ من GitHub عند فتح البوابة.
- `app-hub/manifest.json` و`app-hub/sw.js`: وضع تطبيق مستقل وملفات أساسية قابلة للعمل دون اتصال.
- `android/`: مشروع Android Studio مرتبط بمكتبة Android Browser Helper، ومضبوط على معرّف التطبيق المنشور حالياً.
- `docs/b3d-viewport.patch`: تعديل سطر viewport لموقع «البعد الخامس» حتى يحتفظ بـ `viewport-fit=cover` ويمنع التكبير باللمس.
- `tools/validate_project.py`: فحص تلقائي للـ JSON وXML وروابط المشاريع وإعدادات العرض.
- `docs/qa-checklist.md`: قائمة اختبار عملي للمقاسات والتحديثات والتحقق من TWA.

## طريقة التركيب

1. انسخ مجلد `app-hub` إلى جذر مستودع `B3d-khamis` بحيث يصبح المسار المنشور:
   `https://ammartajjour111-hash.github.io/B3d-khamis/app-hub/`
2. ارفع التغييرات إلى فرع `main` وانتظر نشر GitHub Pages، ثم افتح الرابط أعلاه وتأكد أن قائمة المشاريع تظهر.
3. افتح مجلد `android/` في Android Studio، ثم نفّذ Gradle Sync.
4. أنشئ APK موقّعاً باستخدام **نفس مفتاح الإصدار السابق** إذا أردت الاستفادة من ملف التحقق المنشور حالياً. لا تضع ملف المفتاح أو كلمات مروره داخل GitHub.
5. ثبّت APK على هاتف Android واختبره وفق `docs/qa-checklist.md`.

## بناء APK عبر GitHub Actions

الملف `.github/workflows/android-apk.yml` يبني APK تجريبياً موقّعاً بمفتاح Android debug ويرفعه كـartifact باسم `android-debug-apk`. هذا مناسب للتثبيت والاختبار، لكنه ليس تحديثاً متوافقاً مع نسخة إصدار سابقة موقّعة بمفتاح آخر، ولا يطابق بصمة TWA المنشورة.

يرفع الـworkflow أيضاً artifact باسم `android-release-apk` **فقط** عندما تتوفر أسرار مفتاح الإصدار الحالي الأربعة في إعدادات Actions للمستودع: `ANDROID_KEYSTORE_BASE64` (محتوى ملف المفتاح بصيغة Base64)، و`ANDROID_KEYSTORE_PASSWORD`، و`ANDROID_KEY_ALIAS`، و`ANDROID_KEY_PASSWORD`. قبل رفعه، يتحقق من أن بصمة الشهادة تطابق إحدى البصمات في `docs/assetlinks-reference.json`. لا ينشئ مفتاحاً جديداً؛ وإذا لم تتوفر الأسرار فلن يظهر artifact إصدار.

ملف مثل `app-release-unsigned.apk` لا يحتوي توقيعاً رقمياً، ولذلك يرفض Android تثبيته برسالة أن الحزمة غير صالحة. شغّل الـworkflow من تبويب Actions، ثم نزّل الـartifact المطلوب من نتيجة التشغيل؛ لا يرفع الـworkflow ملفاً إلى GitHub Releases أو إلى موقع خارجي.

## إضافة المشاريع وتعديل الخيارات

عدّل `app-hub/projects.json` فقط. أضف كائناً داخل `projects` مثلاً:

```json
{
  "id": "my-project",
  "name": "اسم المشروع",
  "description": "وصف قصير",
  "category": "تصنيف",
  "icon": "✦",
  "url": "https://ammartajjour111-hash.github.io/اسم-المستودع/",
  "enabled": true
}
```

يمكن أيضاً تعديل `app.name`, `subtitle`, `introTitle`, `introText`, `footer`, `showSearch`, `allowedHosts` وألوان `theme` (`bg`, `surface`, `accent`, `ink`, `muted`, `good`, `border`) وحجم البطاقات (`radius`, `contentWidth`, `cardGap`). بعد نشر `projects.json`، زر التحديث أو فتح التطبيق من جديد يجلب القائمة الجديدة؛ لا يلزم APK جديد لتغييرات محتوى المواقع أو هذه القائمة.

للحفاظ على ملء الشاشة، اجعل المشاريع على النطاق نفسه `ammartajjour111-hash.github.io` (أي مستودعات GitHub Pages التابعة للحساب نفسه). أي نطاق خارجي يحتاج إثبات ربط مستقل، وإلا يفتحه Chrome كصفحة خارج نطاق TWA.

## شريط Chrome والتحقق

راجعت الملف المنشور حالياً على:
`https://ammartajjour111-hash.github.io/.well-known/assetlinks.json`

وهو يعرض حالياً:

- package name: `io.github.ammartajjour111_hash.twa`
- SHA-256: `8B:BB:13:C6:E9:CC:3F:95:B4:CD:8C:07:7D:8C:93:A1:4F:D9:E5:A8:0C:45:8F:65:1A:9F:9E:76:B5:85:07:9F`

وجود الملف عند جذر النطاق صحيح؛ الأهم أن شهادة توقيع APK تطابق هذه البصمة حرفياً. استخدم مفتاح الإصدار السابق إن كان متاحاً. إذا وقّعت بمفتاح جديد، أضف بصمته إلى ملف `assetlinks.json` المنشور عند جذر النطاق، مع الإبقاء على اسم الحزمة الصحيح. وضع الملف داخل `B3d-khamis/.well-known/` لا يكفي؛ المسار المطلوب يبقى `https://ammartajjour111-hash.github.io/.well-known/assetlinks.json`.

إذا كانت البصمة مطابقة وما زال الشريط يظهر، افحص أن الهاتف يستخدم Chrome محدّثاً، وأن APK المثبت هو النسخة الموقّعة بالمفتاح نفسه، ثم أعد التحقق من صفحة `assetlinks.json` المنشورة. عند فشل إثبات الملكية، TWA يعود تلقائياً إلى Custom Tab ويظهر شريط المتصفح.

## تعطيل التكبير باللمس في «البعد الخامس»

الصفحة المنشورة حالياً فيها `viewport-fit=cover`، لكن سطر viewport لا يتضمن تعطيل التكبير. طبّق `docs/b3d-viewport.patch` على `index.html` أو استبدل سطر viewport بهذا السطر:

```html
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no,viewport-fit=cover">
```

هذا يطلب من المتصفح تعطيل pinch-to-zoom ويحافظ على safe areas. بعض إعدادات إمكانية الوصول قد تسمح بالتكبير رغم ذلك.

## الفحص

من جذر مجلد التسليم شغّل:

```bash
python3 tools/validate_project.py
```

ولفحص ملف Digital Asset Links المنشور أيضاً:

```bash
python3 tools/validate_project.py --online
```

قائمة التحقق اليدوية للمقاسات والأجهزة موجودة في `docs/qa-checklist.md`.
