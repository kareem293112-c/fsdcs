# Sada Al-Arab Android Wrapper

هذا المشروع عبارة عن غلاف Android Native (Wrapper) لتطبيق الويب "Sada Al-Arab".

## الخطوات المطلوبة للتشغيل:

1. اذهب إلى **Firebase Console** وقم بإنشاء تطبيق Android جديد باستخدام الـ Package Name التالي:
   `com.sadaalarab.app`

2. قم بتفعيل **Google Sign-In** من قسم Authentication في Firebase.

3. قم بتحميل ملف `google-services.json` من إعدادات مشروع Firebase.

4. ضع ملف `google-services.json` داخل مجلد `app` في هذا المشروع (`SadaAlArabAndroid/app/google-services.json`).

5. قم بفتح هذا المجلد `SadaAlArabAndroid` باستخدام **Android Studio**.

6. قم بعمل Sync Gradle وتأكد من بناء التطبيق بنجاح.

7. يمكنك الآن تصدير APK أو نشره على متجر Google Play.

## المميزات المدمجة:
- **Splash Screen**: شاشة انتظار تفتح عند بدء التطبيق.
- **Firebase Google Auth**: واجهة تسجيل الدخول الرسمية من جوجل باستخدام Firebase (لا تطلب تسجيل الدخول إن كانت الجلسة موجودة مسبقاً).
- **WebView Mapped**: عرض مباشر لموقع `https://sada-alarab.onrender.com/` مع تفعيل كامل لـ (JavaScript, DOM Storage, Cookies).
- **Agora Audio Ready**: تم إدراج الصلاحيات الخاصة بالإنترنت والمايكروفون (Internet, Record Audio) بالإضافة إلى تمرير صلاحيات `WebChromeClient` تلقائياً ليتمكن الموقع من تشغيل المايكروفون.
