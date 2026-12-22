میانبر تاریخ و ساعت برای Android TV

ساخت APK بدون نصب Android Studio (از طریق GitHub Actions)

۱) این ZIP را روی ویندوز Extract کنید.
۲) در GitHub یک Repository جدید بسازید و نامی مثل DateTimeTVShortcut بگذارید.
   بهتر است Public یا Private بودن را مطابق سلیقه خود انتخاب کنید؛ هر دو برای Actions کار می‌کنند.
۳) وارد Repository شوید و Add file > Upload files را بزنید.
۴) تمام محتویات پوشه استخراج‌شده را (از جمله پوشه .github) به صفحه آپلود بکشید و Commit changes را بزنید.
۵) از زبانه Actions، اجرای workflow با نام Build Android TV APK را باز کنید.
۶) پس از پایان موفق، به صفحه همان اجرای workflow برگردید و از بخش Artifacts فایل DateTimeTVShortcut-APK را دانلود کنید.
۷) ZIP خروجی را Extract کنید؛ app-debug.apk داخل آن است.

نکته‌ها:
- اولین بار ممکن است GitHub برای فعال‌کردن Actions تأیید بخواهد.
- برای اجرای workflow باید فایل .github/workflows/build-apk.yml در ریشه Repository و با همین مسیر قرار گرفته باشد.
- برنامه هیچ مجوزی نمی‌خواهد. با لمس آیکون، ACTION_DATE_SETTINGS را اجرا می‌کند؛ اگر سازنده تلویزیون این صفحه را ارائه نکند، تنظیمات اصلی را باز می‌کند.
