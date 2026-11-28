# Settings System

## هدف
پنل تنظیمات مشترک بین Start Menu و Pause Menu، با سه تب: گرافیک، صدا، کنترل.

## فایل‌ها (مسیر assetها)
- `/Game/UI/Settings/WB_Settings`
- `/Game/UI/Settings/WP_Settings_Graphics` (ComboBox_Resolution، ComboBox_Quality)
- `/Game/UI/Settings/WP_Settings_Sound` (Slider_Music، Slider_SFX)
- `/Game/UI/Settings/WP_Settings_Controls` (فقط Text_Placeholder)

## API / Functionها
| نام | کار |
|---|---|
| `OpenSettings(Caller)` | آماده‌سازی پنل هنگام باز شدن |
| `CloseSettings()` | بستن و Call `OnSettingsClosed` |
| `OnSettingsClosed` (dispatcher) | والد (Pause/StartMenu) به Index 0 برمی‌گردد |
| `OnClicked(Btn_Graphics/Sound/Controls)` | `Switcher_Tabs` → 0 / 1 / 2 |
| `OnClicked(Btn_Back)` | `CloseSettings` |

## نحوه استفاده (مثال کوتاه)
```
(Switcher|SetActiveWidgetIndex Switcher_Pause 1)
(Class|WBSettings|OpenSettings Settings self)
(Default|BindEventtoOnSettingsClosed Settings (AddEvent|Custom|HandleSettingsClosed))
```

## منطق / Flow
والد → OpenSettings → کاربر تب عوض می‌کند → Back → CloseSettings → OnSettingsClosed → والد Switcher=0.

## وابستگی‌ها
- والدها: WB_PauseMenu و WB_StartMenu.

## مشکلات شناخته‌شده
- Sliderها و ComboBoxها به هیچ تنظیم واقعی (Audio/Scalability) وصل نیستند.
- Slider_Master وجود ندارد.
- تب Controls فقط Placeholder است.

## رفع باگ / بهبود
- ساختار OpenSettings/CloseSettings + dispatcher به جای دسترسی مستقیم والد.

## یادداشت‌های توسعه
- ظاهر و ساختار هدف: `PHASE 5 - UI-UX/03_Settings_UI.md`.
