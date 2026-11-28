## TEN MINUTES — v1.0.0

نسخهٔ اول قابل‌بازی: تأسیسات پرتاب پنج‌طبقه، زنجیرهٔ مأموریت/آبجکتیو/تایمر، HUD دسکتاپ و HUD لمسی موبایل.

### دانلودها

| پلتفرم | فایل | حجم |
| --- | --- | --- |
| Windows x64 | `TEN_MINUTES_v1.0.0_Windows.zip` | ~183 MB |
| Android arm64 | `TEN_MINUTES_v1.0.0_Android_arm64.apk` | ~160 MB |

**ویندوز:** فایل ZIP را استخراج کنید و `FirstPersonMovementTempl.exe` را اجرا کنید (نیازی به نصب Unreal Engine نیست).
**اندروید:** APK را روی دستگاه arm64 (اندروید ۸+) نصب کنید؛ اجرای اول ممکن است چند ثانیه طول بکشد.

### کنترل‌ها
- دسکتاپ: `WASD` حرکت، ماوس نگاه، `E` تعامل.
- موبایل: نیمهٔ چپ صفحه شاسی حرکت، نیمهٔ راست نگاه، دکمه‌های تعامل/استپ روی HUD.

### بررسی صحت فایل‌ها
`SHA256SUMS.txt` را دانلود کنید و با `sha256sum -c SHA256SUMS.txt` بررسی کنید.

### نکات این نسخه
- بیلد ویندوز از ۲۰۲۶-۱۱-۲۳ و بیلد اندروید از ۲۰۲۶-۱۱-۲۶ است؛ هر دو Shipping.
- طرح جدید HUD لمسی (نیمهٔ چپ/راست) کامپایل و در PIE تست شده، اما **تست لمس روی گوشی واقعی انجام نشده**؛ اگر گزارش مشکل دادید در نسخهٔ بعدی رفع می‌شود.
- بازی به‌صورت Blueprint ساخته شده و سورس کامل در همین مخزن است.

---

### English

First playable build: five-floor launch facility, mission/objective/timer chain, desktop HUD and mobile touch HUD.

- **Windows:** unzip and run `FirstPersonMovementTempl.exe` (no UE install needed).
- **Android:** install the arm64 APK (Android 8+).
- Verify downloads with `SHA256SUMS.txt`.
- Known limitation: the new touch HUD was verified in editor (PIE) only, not yet on a physical phone.
