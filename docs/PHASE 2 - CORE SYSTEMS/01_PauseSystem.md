# Pause System

## هدف
توقف بازی با ESC و نمایش منوی Pause با سه گزینه: ادامه، تنظیمات، خروج.

## فایل‌ها (مسیر assetها)
- `/Game/UI/Menus/WB_PauseMenu`
- `/Game/UI/Settings/WB_Settings` (داخل Switcher_Pause، Index 1)
- `/Game/Core/Player/BP_Player` → تابع `HandlePause`

## API / Functionها
| نام | محل | کار |
|---|---|---|
| `HandlePause()` | BP_Player | toggle: ساخت/حذف WB_PauseMenu، SetGamePaused، InputMode و Cursor |
| `OnClicked(Btn_Resume)` | WB_PauseMenu | `BP_Player.HandlePause` |
| `OnClicked(Btn_Settings)` | WB_PauseMenu | Switcher → 1 + `WB_Settings.OpenSettings(self)` |
| `OnClicked(Btn_Quit)` | WB_PauseMenu | `QuitGame` |
| `HandleSettingsClosed` | WB_PauseMenu | Switcher → 0 (bind به `OnSettingsClosed`) |

## نحوه استفاده (مثال کوتاه)
```
(bind p (Utilities|Casting|CastToBP_Player (Player|GetOwningPlayerPawn)))
(Class|BPPlayer|HandlePause p)
```

## منطق / Flow
ESC → BP_Player.HandlePause → WB_PauseMenu.Construct (Switcher=0، Bind OnSettingsClosed)
→ Settings: Switcher=1 → Back در WB_Settings → CloseSettings → OnSettingsClosed → Switcher=0.

## وابستگی‌ها
- WB_Settings و dispatcher `OnSettingsClosed`.
- BP_Player (Pawn) — Cast از `GetOwningPlayerPawn`، نه PlayerController.

## مشکلات شناخته‌شده
- Back در Settings → Index 0 فقط از روی گراف تأیید شده، تست PIE نشده.

## رفع باگ / بهبود
- منو به سه دکمه کاهش یافت (Resume/Settings/Quit).

## یادداشت‌های توسعه
- ظاهر: `PHASE 5 - UI-UX/01_PauseMenu_UI.md`.
