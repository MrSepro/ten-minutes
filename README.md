# TEN MINUTES — ده دقیقه

بازی اول‌شخص کوتاه در **Unreal Engine 5.8**: شما تکنسین یک تأسیسات پرتاب موشک هستید و باید پیش از پایان شمارش معکوس، پنج طبقهٔ ساختمان را راه‌اندازی کنید.

A short first-person game in **Unreal Engine 5.8**: you are the technician of a rocket launch facility and must bring a five-floor building online before the countdown ends.

## دانلود بازی / Downloads

نسخه‌های قابل‌اجرا در بخش [Releases](../../releases) قرار می‌گیرند:

| پلتفرم | فایل |
| --- | --- |
| Windows (x64) | `TEN_MINUTES_v1.0.0_Windows.zip` — پس از استخراج، `RocketLaunchFacility.exe` را اجرا کنید |
| Android (arm64) | `TEN_MINUTES_v1.0.0_Android_arm64.apk` — نصب روی گوشی/تبلت اندروید ۸ به بالا |

مجموع چک‌سام فایل‌ها در `SHA256SUMS.txt` (هم در همین مخزن و هم پیوست ریلیز) موجود است.

## گیم‌پلی

- ساختمان پنج‌طبقه با آسانسور؛ هر طبقه یک مأموریت:
  - **F1** — برق‌رسانی
  - **F2** — سوخت
  - **F3** — تعمیر
  - **F4** — کنترل
  - **F5** — پرتاب
- زنجیرهٔ مأموریت/آبجکتیو/تایمر با `BP_TimerManager` و Objectiveهای هر طبقه مدیریت می‌شود.
- شکست در هر مرحله یا اتمام زمان = پایان بازی.

## کنترل‌ها

- **دسکتاپ:** `WASD` حرکت، ماوس نگاه، `E` تعامل، `Shift` دویدن (بسته به تنظیمات ورودی پروژه).
- **موبایل:** `WB_TouchHUD` — نیمهٔ چپ صفحه شاسی حرکت، نیمهٔ راست نگاه، دکمه‌های تعامل/استپ روی HUD.

## ساختار مخزن

```
README.md              # همین فایل
SHA256SUMS.txt         # چک‌سام فایل‌های ریلیز
docs/00_INDEX.md       # فهرست مستندات تولید
 docs/Core/            # معماری، GameMode، لایه‌ها
docs/PHASE */          # مستندات مرحله‌به‌مرحلهٔ تولید
docs/README_WALKTHROUGH_FA.md   # راهنمای گام‌به‌گام بازی
docs/ANSWERS_FA.md     # پاسخ معماها و مسیر مأموریت‌ها (اسپویل)
docs/RELEASE_NOTES_v1.0.0.md    # یادداشت انتشار
```

این مخزن **فقط مستندات و خروجی‌های منتشرشده** را نگه می‌دارد. سورس پروژهٔ آنریل و پوشه‌های بیلد (`Build/`, `Binaries/`, `Content/`, `Intermediate/`, `Saved/`) به‌دلیل حجم، در گیت نگه‌داری نمی‌شوند و فایل‌های اجرایی فقط به‌صورت پیوست Releases منتشر می‌شوند.

## ساخت / Build

- ویندوز: بیلد Shipping با UE 5.8 و پکیج‌کردن پروژه؛ خروجی زیپ‌شده در Releases.
- اندروید: بیلد Shipping arm64 (ASTC) و امضا؛ خروجی APK در Releases.
- جزئیات کامل مراحل بیلد در `docs/PHASE 10 - FINAL BUILD/01_Build_and_Release.md`.

## مستندات

- `docs/00_INDEX.md` — فهرست کامل مستندات تولید.
- `docs/README_WALKTHROUGH_FA.md` — راهنمای بازی.
- `docs/ANSWERS_FA.md` — پاسخ معماها (اسپویل).