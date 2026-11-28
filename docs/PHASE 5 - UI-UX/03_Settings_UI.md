# Settings UI

## هدف
ظاهر پنل تنظیمات (مشترک بین Pause و Start Menu).

## فایل‌ها (مسیر assetها)
- `/Game/UI/Settings/WB_Settings`
- `/Game/UI/Settings/WP_Settings_Graphics`
- `/Game/UI/Settings/WP_Settings_Sound`
- `/Game/UI/Settings/WP_Settings_Controls`

## ساختار درخت (فعلی)
```
VBox_Root
├── HBox_Tabs > Btn_Graphics, Btn_Sound, Btn_Controls
├── Switcher_Tabs > Panel_Graphics, Panel_Sound, Panel_Controls
└── Btn_Back > Text_Back
```
- Graphics: ComboBox_Resolution، ComboBox_Quality
- Sound: Slider_Music، Slider_SFX
- Controls: Text_Placeholder

## API / Functionها
منطق: `PHASE 2 - CORE SYSTEMS/03_SettingsSystem.md`.

## نحوه استفاده (مثال کوتاه)
از Pause یا Start Menu روی «تنظیمات» کلیک کن.

## منطق / Flow
Tab → `Switcher_Tabs` (0 گرافیک، 1 صدا، 2 کنترل)؛ Back → `CloseSettings`.

## مشخصات هدف (تسک E — انجام نشده)
| بخش | مقدار |
|---|---|
| ساختار | هدر (عنوان + X) / Tabs (کنترل، صدا، گرافیک) / Content / فوتر |
| Tab فعال | bg cyan، متن تیره |
| Tab غیرفعال | شفاف، متن سفید 60% |
| Dropdown | Label بالا (راست‌چین، سفید 14)، بدنه‌ی تیره با border cyan |
| Back | فوتر پایین-وسط، width 160، آیکن ← راست |
| Content | حداقل 200px، padding 16 |
| صدا | 3 Slider: Master / Music / SFX |
| کنترل | لیست کلیدها: WASD، Shift، E، Tab، ESC |

## وابستگی‌ها
- فونت Vazirmatn.

## مشکلات شناخته‌شده
- Slider_Master نیست؛ تب Controls خالی است.
- ترتیب تب‌ها فعلاً گرافیک/صدا/کنترل است (هدف: کنترل/صدا/گرافیک).
- Sliderها و ComboBoxها به تنظیم واقعی وصل نیستند.

## رفع باگ / بهبود
- —

## یادداشت‌های توسعه
- در تغییر ترتیب تب‌ها، Indexهای `SetActiveWidgetIndex` در EventGraph را هم اصلاح کن.


---
## به‌روزرسانی ۱۴۰۵-۱۰-۱۷ (T-UI1) — تنظیمات هم‌تم
- WB_Settings با تم منو: عنوان Bold 32 + خط جداکننده، تب‌ها به ترتیب کنترل‌ها | صدا | گرافیک (تب فعال = پر cyan با متن تیره؛ تابع RefreshTabs)، پنل محتوا با حاشیه‌ی cyan، دکمه‌ی «← بازگشت».
- کنترل‌ها: ۱۱ ردیف از IMC_Default واقعی (حرکت، نگاه، پرش، دویدن، خم شدن، زوم، تعامل، بررسی، چراغ قوه، تبلت، مکث) — متن ثابت.
- گرافیک: کیفیت -> GameUserSettings (تست‌شده)، رزولوشن -> SetScreenResolution (تست‌شده). صدا: اسلایدر موسیقی/افکت روی Master_SoundMix (مقدار اولیه ۱٫۰).
- انجام نشد: انتخاب رزولوشن فعلی هنگام باز شدن، Fullscreen/Windowed، Master volume، تست شنیداری. منوی مکث هنوز کار می‌کند (Settings باز/بسته شد).

---
## به‌روزرسانی ۱۴۰۵-۱۰-۰۵ — پیش‌فرض کیفیت/رزولوشن و نوار اسلایدرها
- **کیفیت:** در `WP_Settings_Graphics` اگر مقدار ذخیره‌شده بیرون بازهٔ ۰..۳ باشد (حالت خالی قبلی)، سطح کیفیت روی **متوسط (۱)** ست، Apply/Save می‌شود و کمبوباکس «متوسط» را نشان می‌دهد؛ انتخاب معتبر کاربر دست‌نخورده می‌ماند.
- **رزولوشن:** آیتم صفر لیست همان رزولوشن دستگاه است (`GetDesktopResolution`) و در Construct به‌عنوان انتخاب پیش‌فرض ست می‌شود (قبلاً `GetScreenResolution` بود و روی موبایل خالی می‌ماند).
- **نوارها:** پشت هر اسلایدر (صدا: Music/SFX، کنترل‌ها: حساسیت) یک `ProgressBar` در `Overlay` گذاشته شد؛ بخش پر = فیروزه‌ای، بخش خالی = سرمه‌ای تیره، نوار خود اسلایدر شفاف شد تا فقط دستگیره دیده شود. مقدار در Tick از `Slider.GetValue()` به `ProgressBar.Percent` منتقل می‌شود.
- تست: Compile هر سه ویجت ۰ خطا؛ ظاهر در PIE/گوشی هنوز بررسی نشده.
