# Pause Menu UI

## هدف
ظاهر منوی Pause طبق تم پروژه (تسک E) — ✅ تکمیل.

## فایل‌ها (مسیر assetها)
- `/Game/UI/Menus/WB_PauseMenu`

## ساختار درخت (فعلی، تأییدشده با read_tree)
```
CanvasPanel_19
├── BackgroundOverlay (Border)
└── CenterBox (SizeBox)
    └── MainBorder (Border, RoundedBox r=12)
        └── Switcher_Pause
            ├── [0] MainVBox
            │   ├── HeaderHBox > TitleText («بازی متوقف شد»)
            │   ├── Img_TitleDivider
            │   ├── SB_Resume   > Btn_Resume   > Text_Resume   («▶   ادامه»)
            │   ├── SB_Settings > Btn_Settings > Text_Resume_1 («⚙   تنظیمات»)
            │   ├── SB_Quit     > Btn_Quit     > Text_Resume_2 («⏻   خروج»)
            │   └── TXT_Footer («ESC برای بستن»)
            └── [1] Settings (WB_Settings_C)
```

## API / Functionها
منطق: `PHASE 2 - CORE SYSTEMS/01_PauseSystem.md`.

## نحوه استفاده (مثال کوتاه)
ESC در بازی → `BP_Player.HandlePause`.

## منطق / Flow
Switcher_Pause: 0 = منوی اصلی، 1 = Settings.

## مشخصات استایل (مقادیر واقعی)
| بخش | مقدار |
|---|---|
| MainBorder | پس‌زمینه `(0.00303, 0.02732, 0.03955, A0.95)`، outline cyan `(0.0423, 0.5841, 0.7454)`، گوشه 12، padding 32/24 |
| Title | Vazirmatn-Bold 32، وسط‌چین، سفید |
| Img_TitleDivider | RoundedBox، ارتفاع 2، cyan با A=0.6 |
| SizeBox دکمه‌ها | ارتفاع 56، Padding پایین 8 |
| دکمه‌ها | Normal `(0.0103, 0.0482, 0.0685)` · Hovered `(0.0232, 0.1119, 0.162)` · Pressed `(0.0423, 0.25, 0.32)`؛ RoundedBox r=8، outline cyan 1.5 (Hover/Press: 2)، Padding 16/4 |
| متن دکمه | Vazirmatn-Bold 20، سفید، آیکن سمت چپ متن |
| Footer | Vazirmatn-Regular 14، سفید A=0.5، وسط‌چین، Padding بالا 24، **آخرین فرزند MainVBox** |

الگوی کامل تم: `.ai/SKILLS/06_Widget_Theme_Style.md`.

## وابستگی‌ها
- فونت Vazirmatn-Bold / Regular.

## مشکلات شناخته‌شده
- تست PIE بصری (اسکرین‌شات) انجام نشده؛ تأیید چشمی کاربر باقی است.
- نام TextBlockهای دکمه‌ها (`Text_Resume_1/2`) گمراه‌کننده است.

## رفع باگ / بهبود
- ۳ دکمه‌ی نهایی (Resume / Settings / Quit).
- تسک E: استایل divider، دکمه‌ها، آیکن‌ها و فوتر اعمال و ترتیب فوتر اصلاح شد.

## یادداشت‌های توسعه
- در صورت rename متن دکمه‌ها، گراف را چک کن.
- همین استایل در `WB_FinalResult` و (در آینده) `WB_StartMenu` استفاده می‌شود.
