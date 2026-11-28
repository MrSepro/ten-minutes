# Game Reset System

## هدف
ریست کامل state بازی برای Restart از Final Result، بدون پاک‌کردن تنظیمات persistent.

## فایل‌ها (مسیر assetها)
- `/Game/Core/Player/BP_Player` — توابع `ResetAllGameData()` و `ShowFinalResult(ResultType, StatsText)`
- `/Game/UI/Menus/WB_FinalResult` — دکمه‌ی Restart
- `/Game/UI/Menus/E_FinalResult` — Win / Lose / Timeout

## API / Functionها
| نام | محل | کار |
|---|---|---|
| `ShowFinalResult(ResultType, StatsText)` | BP_Player | CreateWidget → ست ResultType/StatsText → AddToViewport(Z=200) → GameAndUI(focus=widget) → Cursor on → SetGamePaused(true) |
| `ResetAllGameData()` | BP_Player | ریست state بازیکن/UI (لیست پایین) |
| `OnClicked(Btn_Restart)` | WB_FinalResult | `Cast(GetOwningPlayerPawn)` → `ResetAllGameData` → `OpenLevel("MainLevel")` |
| `OnClicked(Btn_Exit)` | WB_FinalResult | `QuitGame(GetPlayerController 0)` |

## نحوه استفاده (مثال کوتاه)
```
(bind p (Utilities|Casting|CastToBP_Player (Game|GetPlayerPawn 0)))
(Class|BPPlayer|ShowFinalResult p)   ; ResultType را بعد با set_node_property ست کن
```

## منطق / Flow
Restart → `ResetAllGameData()` → `OpenLevel("MainLevel")`.

`ResetAllGameData`:
1. `SetGamePaused(false)`، `SetInputModeGameOnly`، Cursor off
2. ریست bool/state: `IsPaused, IsStartMenuOpen, IsTabletOpen?, IsZooming?, IsSprinting?, IsCrouching?, FlashlightOn?, HasFlashlight?, bIsMainMenu, HasFuse?, bTabletVisible` → false؛ `Tablet on?` و `Can Turn Camera?` → true
3. Refها: `PauseMenuRef, StartMenuRef, NotificationContainerRef` → None
4. `RemoveAllWidgets`

## حفظ / ریست
| دسته | رفتار |
|---|---|
| Settings (persistent) | حفظ |
| state بازیکن و UI | ریست در تابع |
| Timer / Mission / Objective Manager | روی BP_PlayerMode (GameMode)؛ با OpenLevel نابود و بازسازی می‌شوند |
| `DoorKeys`, `NoteArray`, `Has Tablet?`, `Can Do Tablet`, `CanDoFlashlight` | عمداً ریست نشدند؛ Pawn با OpenLevel بازسازی می‌شود |

## وابستگی‌ها
- BP_Player (Pawn)، نقشه‌ی `MainLevel`.

## مشکلات شناخته‌شده
- **ShowFinalResult هنوز از گیم‌پلی صدا زده نمی‌شود**؛ فقط از دکمه‌های Dev در `WB_StartMenu`. اتصال `OnTimerTimeout` (Timeout) و پایان M5_Launch (Win) و Fail (Lose) هنوز انجام نشده.
- Stats (Missions 0/5، Time، Penalties) placeholder است.
- تست PIE دستی (۳ حالت + Restart + Exit) باقی است.
- `OpenLevel("MainLevel")` هاردکد است.

## یادداشت‌های توسعه
- متغیر جدید gameplay در BP_Player → در `ResetAllGameData` هم اضافه شود.
- `SetGamePaused(true)` بعد از Restart با `ResetAllGameData` برداشته می‌شود؛ بدون آن، لول جدید Pause می‌ماند.
- Skill: `.ai/SKILLS/05_FinalResult_Widget.md`
