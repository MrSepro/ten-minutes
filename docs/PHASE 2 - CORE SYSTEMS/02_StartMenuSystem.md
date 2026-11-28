# Start Menu System

## هدف
منوی شروع در نقشه‌ی MainMenu: شروع بازی، تنظیمات، خروج.

## فایل‌ها (مسیر assetها)
- `/Game/UI/Menus/WB_StartMenu`
- `BP_GameMode_Menu` (Override GameMode نقشه‌ی MainMenu)
- `/Game/Core/Player/BP_Player` → `HandleStartMenu`، `SetMainMenuMode(bool)`، `ApplyGameplayInputMode`

## API / Functionها
| نام | محل | کار |
|---|---|---|
| `HandleStartMenu()` | BP_Player | ساخت WB_StartMenu + InputMode UI |
| `SetMainMenuMode(bool)` | BP_Player | ست `bIsMainMenu` → HUD و Interaction ساخته نمی‌شوند |
| `ApplyGameplayInputMode()` | BP_Player | در MainLevel: GameOnly + Cursor off |
| `OnClicked(BTN_Start)` | WB_StartMenu | `OpenLevel(TargetLevelName = MainLevel)` |
| `OnClicked(BTN_Setting)` | WB_StartMenu | Switcher_Menu → 1 + `OpenSettings` |
| `OnClicked(BTN_Exit)` | WB_StartMenu | `QuitGame` |
| `OnClicked(BTN_DevTestNotif)` | WB_StartMenu | DEV: هر ۴ نوع نوتیف با Delay 0.3 |
| `OnClicked(BTN_DevWin / DevLose / DevTimeout)` | WB_StartMenu | DEV: `Cast BP_Player → ShowFinalResult` با ResultType = Win / Lose / Timeout |

## نحوه استفاده (مثال کوتاه)
Level Blueprint نقشه‌ی MainMenu: `Cast BP_Player → SetMainMenuMode(true) → HandleStartMenu`.

## منطق / Flow
Construct → Switcher_Menu=0 → Bind `OnSettingsClosed` → `HandleSettingsClosed` (Switcher=0).

## وابستگی‌ها
- WB_Settings، BP_Player، نقشه‌های MainMenu و MainLevel.

## مشکلات شناخته‌شده
- دکمه‌های `BTN_DevTestNotif / BTN_DevWin / BTN_DevLose / BTN_DevTimeout` (پایین‌راست) **قبل از release حذف شوند**.

## رفع باگ / بهبود
- Accessed None در Tick هنگام MainMenu → Branch(bIsMainMenu) قبل از IsTabletOpen.

## یادداشت‌های توسعه
- Switcher_Menu: 0 = BoX_MainMenu، 1 = Settings.
