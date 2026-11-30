# بناء تطبيق الأندرويد (APK) لنظام خزانات العلف عبر Mosquitto MQTT

## الطريقة 1 (الأسرع والأسهل — بدون تثبيت Android Studio، خلال 3 دقائق)
1. أنشئ مستودعاً مجانياً جديداً على **GitHub** وارفع محتويات هذا المجلد إليه (شاملاً مجلد `.github` و`www` و`package.json` و`capacitor.config.json`).
2. افتح تبويب **Actions** في المستودع؛ سيعمل مسار **Build FeedHopper Android APK** تلقائياً خلال 2–3 دقائق.
3. بعد ظهور علامة الصح الخضراء، نزّل الملف من قسم **Artifacts → FeedHopper-APK**، فك الضغط وثبّت `app-debug.apk` على هاتفك الأندرويد.

## الطريقة 2 (بدون GitHub — عبر برنامج تحويل محلي)
1. خذ الملف `www/index.html` فقط.
2. افتحه في أداة **Website 2 APK Builder** (خيار Local HTML) أو **WebIntoApp**، فعّل صلاحية **Internet** و**Cleartext (HTTP/WS)**، واضغط **Build APK**.

## إعداد Mosquitto (مطلوب للاتصال من التطبيق)
أضف إلى `mosquitto.conf` وأعد تشغيل Mosquitto:
```conf
listener 1883 0.0.0.0
protocol mqtt

listener 9001 0.0.0.0
protocol websockets

allow_anonymous true
```
