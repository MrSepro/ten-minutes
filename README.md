# TEN MINUTES — ده دقیقه

بازی اول‌شخص کوتاه در **Unreal Engine 5.8**: شما تکنسین یک تأسیسات پرتاب موشک هستید و باید پیش از پایان شمارش معکوس، پنج طبقهٔ ساختمان را راه‌اندازی کنید.

A short first-person game in **Unreal Engine 5.8**: you are the technician of a rocket launch facility and must bring a five-floor building online before the countdown ends.

## دانلود بازی / Downloads

نسخه‌های قابل‌اجرا در بخش [Releases](../../releases) قرار می‌گیرند:

| پلتفرم | فایل |
| --- | --- |
| Windows (x64) | `TEN_MINUTES_v*_Windows.zip` — پس از استخراج، `FirstPersonMovementTempl.exe` را اجرا کنید |
| Android (arm64) | `TEN_MINUTES_v*.apk` — نصب روی گوشی/تبلت اندروید ۸ به بالا |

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

## ساختار پروژه

```
Content/            # مپ‌ها، Blueprintها، UI، صدا، متریال (تمام دارایی بازی)
Config/             # تنظیمات پروژه و ورودی
Documents/          # مستندات تولید: طراحی مرحله‌ها، روایت، QA، راهنمای بیلد
.ai/                # نقشهٔ پروژه و قواعد کاری برای دستیار هوش مصنوعی
Source_Audio/       # فایل‌های صوتی خام (VO/SFX)
Plugins/            # پلاگین‌های متنی پروژه
FirstPersonMovementTempl.uproject
```

خروجی‌های بیلد (`Build/`, `Binaries/`, `Intermediate/`, `Saved/`) در مخزن نگه‌داری نمی‌شوند؛ نسخه‌های نهایی فقط در Releases منتشر می‌شوند.

## اجرا در ادیتور

1. Unreal Engine **5.8** را نصب کنید.
2. `FirstPersonMovementTempl.uproject` را باز کنید (در صورت نیاز Build Modules را بزنید).
3. مپ اصلی: `Content/Maps/L_LaunchFacility`.

## مستندات

- `README_WALKTHROUGH_FA.md` — راهنمای گام‌به‌گام بازی.
- `ANSWERS_FA.md` — پاسخ معماها/مسیر مأموریت‌ها (اسپویل).
- `Documents/00_INDEX.md` — فهرست کامل مستندات تولید.