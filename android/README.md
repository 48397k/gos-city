# ساختن APK بازی gos city

داخل پوشه‌ی `www` یک نسخه‌ی کاملاً آفلاین بازی هست (کتابخانه‌ی سه‌بعدی داخل خود فایل است). فقط فونت‌ها از اینترنت میان و اگه نباشن، فونت پیش‌فرض گوشی استفاده می‌شه.

## راه اول: بدون برنامه‌نویسی (PWABuilder)
1. پوشه‌ی `www` رو جایی آنلاین بذار که لینک https بده. ساده‌ترین‌ها: netlify.com/drop (پوشه رو بکش و رها کن) یا GitHub Pages.
2. برو pwabuilder.com، لینک رو بزن و Start بزن.
3. Package for stores > Android > Generate. فایل zip می‌گیری که داخلش APK هست.
4. APK رو به گوشی بفرست و نصب کن (اجازه‌ی «نصب از منبع ناشناس» رو بده).

## راه دوم: با Capacitor و Android Studio (آفلاین، کنترل کامل)
چیزهایی که باید نصب باشه: Node.js 18 یا بالاتر، Android Studio (با JDK 17).

داخل همین پوشه، تو ترمینال:

    npm install
    npx cap add android
    npx cap sync android
    npx cap open android

تو Android Studio صبر کن Gradle تموم بشه، بعد:
Build > Build Bundle(s) / APK(s) > Build APK(s).
فایل APK اینجا ساخته می‌شه:
`android/app/build/outputs/apk/debug/app-debug.apk`

### تنظیمات پیشنهادی
- حالت افقی: فایل `android/app/src/main/AndroidManifest.xml` رو باز کن و به تگ `<activity ...>` این رو اضافه کن:

      android:screenOrientation="sensorLandscape"

- تمام‌صفحه: تو `android/app/src/main/java/.../MainActivity.java` بعد از `super.onCreate(...)` این دو خط:

      getWindow().getDecorView().setSystemUiVisibility(
          android.view.View.SYSTEM_UI_FLAG_FULLSCREEN | android.view.View.SYSTEM_UI_FLAG_HIDE_NAVIGATION
          | android.view.View.SYSTEM_UI_FLAG_IMMERSIVE_STICKY | android.view.View.SYSTEM_UI_FLAG_LAYOUT_FULLSCREEN);

- اسم و آیکون: اسم اپ تو `capacitor.config.json` (appName)، شناسه‌ی بسته همونجا (appId) هست. آیکون رو تو Android Studio با Image Asset بساز (فایل `www/icon-512.png` رو بده بهش).

## نکته‌ها
- دسته‌ی PS5 و Xbox روی اندروید با بلوتوث کار می‌کنه.
- صدای خواندن فحش‌ها (گفتار مرورگر) تو بعضی گوشی‌ها داخل WebView نیست. اون‌جا صدای ساختگی پخش می‌شه.
- بازی ۱۸+ ه. گوگل‌پلی محتوای خشن و جنسی رو معمولاً قبول نمی‌کنه. برای استفاده‌ی شخصی APK رو مستقیم نصب کن.
- برای نسخه‌ی نهایی با امضای خودت: Build > Generate Signed Bundle / APK.

## راه سوم: ساختن APK روی GitHub (بدون نصب هیچ برنامه‌ای)
1. تو github.com حساب بساز و یک مخزن (repository) جدید بساز.
2. محتوای همین پوشه (www، package.json، capacitor.config.json) رو با Add file > Upload files آپلود کن.
3. فایل `.github/workflows/build-apk.yml` رو هم بساز: Add file > Create new file، تو کادر اسم دقیقاً `.github/workflows/build-apk.yml` رو تایپ کن و محتوای فایل رو داخلش بچسبون.
4. برو تب Actions، گزینه‌ی Build APK، بعد Run workflow.
5. حدود ۵ تا ۱۰ دقیقه صبر کن. وقتی تموم شد روی اجرا کلیک کن، پایین صفحه تو Artifacts فایل gos-city-apk رو دانلود کن. داخلش app-debug.apk هست.
