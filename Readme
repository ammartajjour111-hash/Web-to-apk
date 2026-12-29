# مصنع التطبيقات

## الإعداد (مرة واحدة)
1. أنشئ مستودعاً خاصاً باسم app-factory وارفع هذه الملفات على فرع main (تأكد من رفع مجلد .github).
2. على جهازك:
       keytool -genkeypair -keystore release.jks -alias app -keyalg RSA -keysize 2048 -validity 10000
       base64 -w0 release.jks > key.txt      (على macOS: base64 -i release.jks > key.txt)
3. في Settings > Secrets and variables > Actions أضف:
   KEYSTORE_BASE64 (محتوى key.txt) و KEYSTORE_PASSWORD
   ولبناء مشاريع خاصة: SOURCE_TOKEN (صلاحية Contents: Read لتلك المستودعات).
4. احتفظ بنسخة من release.jks وكلمة المرور. ضياعهما يمنع تحديث التطبيقات المثبتة.

## التشغيل
- من GitHub مباشرة: Actions > build-apk > Run workflow، ثم نزّل APK من Releases.
- أو من الواجهة index.html: افتحها في المتصفح أو استضفها.
  الرمز المطلوب: Fine-grained token على مستودع المصنع فقط، Actions: Read and write و Contents: Read.

## الحدود
- يدعم مواقع HTML و React و Vue وما يُبنى إلى ملفات ثابتة. لا يدعم مشاريع الخادم (PHP, Python) أو Android الأصلية.
- Vite: اضبط base على './'. Next.js: فعّل التصدير الثابت (output: 'export').
- الملفات مضمنة داخل APK، لذا تحديث المشروع يتطلب إعادة بناء.
