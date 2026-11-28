# Start Menu UI

## هدف
ظاهر منوی شروع در نقشه‌ی MainMenu.

## فایل‌ها (مسیر assetها)
- `/Game/UI/Menus/WB_StartMenu`

## ساختار درخت (تأییدشده با read_tree)
```
Panel_Main
├── Background (Image)
├── Icon (Image)
├── Switcher_Menu
│   ├── [0] BoX_MainMenu > BTN_Start, BTN_Setting, BTN_Exit
│   └── [1] Settings (WB_Settings_C)
├── BTN_DevTestNotif > TXT_DevTestNotif   (DEV ONLY)
├── BTN_DevWin       > TXT_DevWin         (DEV ONLY)
├── BTN_DevLose      > TXT_DevLose        (DEV ONLY)
└── BTN_DevTimeout   > TXT_DevTimeout     (DEV ONLY)
```

## API / Functionها
منطق: `PHASE 2 - CORE SYSTEMS/02_StartMenuSystem.md`.

## نحوه استفاده (مثال کوتاه)
نقشه‌ی MainMenu را Play کن؛ منو خودکار ظاهر می‌شود.

## منطق / Flow
Construct → Switcher_Menu = 0؛ Setting → 1؛ Back در Settings → 0.

## وابستگی‌ها
- WB_Settings، فونت Vazirmatn، `BP_Player` (برای دکمه‌های Dev).

## مشکلات شناخته‌شده
- **دکمه‌های Dev قبل از release حذف شوند:** پایین‌راست؛ `BTN_DevTestNotif` (Offsets −24, −24, 220, 44)، و سه دکمه‌ی `BTN_DevWin/DevLose/DevTimeout` بالای آن (Top −80 / −136 / −192).
- هنوز به تم جدید (navy-teal / cyan) منتقل نشده.

## رفع باگ / بهبود
- دکمه‌های Dev برای تست `ShowFinalResult` (Win/Lose/Timeout) اضافه شدند.

## یادداشت‌های توسعه
- Polish بصری با همان استایل دکمه‌های Pause (`.ai/SKILLS/06_Widget_Theme_Style.md`).
- تغییر EventGraph این ویجت را با write کامل انجام نده (نودهای Bind تکراری می‌شود).


---
## به‌روزرسانی ۱۴۰۵-۱۰-۱۷ (T-UI1) — منوی اصلی جدید
- ویجت جدید `/Game/UI/Menus/WB_MainMenu` با تم WB_PauseMenu: پس‌زمینه HighresScreenshot00000 + دیم ۰٫۵۵، پنل راست-وسط عرض ۴۶۰، لوگو (ارتفاع ۱۳۰)، زیرعنوان «تأسیسات پرتاب راکت»، سه دکمه «▶ شروع بازی»، «⚙ تنظیمات»، «⏻ خروج»، فوتر «نسخه‌ی آزمایشی».
- شروع -> OpenLevel(TargetLevelName=/Game/Maps/L_LaunchFacility)؛ تنظیمات -> WB_Settings داخل Switcher؛ خروج -> QuitGame. دکمه‌های Dev ندارد.
- BP_Player.HandleStartMenu حالا WB_MainMenu_C می‌سازد. ویجت قدیمی در `/Game/_Legacy/UI/WB_StartMenu`.
- تست PIE: منو دیده شد، تنظیمات باز/بسته شد، دکمه‌ی شروع -> L_LaunchFacility با 68 INT / 5 LOGIC. جزئیات: `.ai/SYSTEMS/ui_menus.md`.
