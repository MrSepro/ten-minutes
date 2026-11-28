# PHASE 2 — Core Systems: Overview

## هدف
پیاده‌سازی سیستم‌های پایه‌ی گیم‌پلی (Player، Interaction، Objective، Mission، Timer) و سیستم‌های پشتیبان منو/نوتیف که بقیه‌ی فازها روی آن‌ها ساخته می‌شوند.

## فایل‌ها (مسیر assetها)
| سیستم | Asset اصلی |
|---|---|
| GameMode | `/Game/Core/BP_PlayerMode` |
| Player | `/Game/Core/Player/BP_Player` |
| Objective | `/Game/Objectives/Manager/BP_ObjectiveManager` |
| Mission | `BP_MissionManager` (Component روی BP_PlayerMode) |
| Timer | `BP_TimerManager` (Component روی BP_PlayerMode) |
| Pause | `/Game/UI/Menus/WB_PauseMenu` |
| Start Menu | `/Game/UI/Menus/WB_StartMenu` |
| Settings | `/Game/UI/Settings/WB_Settings` |
| Notification | `/Game/UI/Notifications/*` |

## API / Functionها
جزئیات هر سیستم در فایل‌های 01 تا 08 همین پوشه (05 Interaction، 06 Objective، 07 Mission، 08 Timer). معماری GameMode در `Documents/Core/01_GameModeSystem.md`.

## نحوه استفاده (مثال کوتاه)
```
Cast To BP_Player (GetPlayerPawn 0) → ShowSuccess("هدف تکمیل شد", ObjectiveID)
```

## منطق / Flow
BP_PlayerMode (BeginPlay) → ساخت Missionها + Bind → StartMission → ObjectiveManager.OnObjectiveChanged → MissionManager.CheckMissionProgress و WB_PlayerHud.NotifyObjectiveState.

## وضعیت (TaskList)
| بخش | آیتم | وضعیت |
|---|---|---|
| Player | Movement / Camera / Sprint / Interaction Trace | ✅ |
| Interaction | I_Interactable / Component / Prompt / Highlight | ✅ |
| Objective | Data / Manager / Complete / Fail / Update | ✅ |
| Mission | Data / Manager / Start / Complete / Unlock | ✅ |
| Mission | Mission Sequence (Auto-Advance بدون هاردکد) | ⬜ |
| Timer | Countdown / Penalty / Warning / Timeout | ✅ |
| Timer | Restart | ✅ (`WB_FinalResult` → `ResetAllGameData` + OpenLevel) — `09_GameResetSystem.md` |
| Timer / Mission | اتصال Win / Lose / Timeout به `ShowFinalResult` | ⬜ (فقط دکمه‌های Dev) |
| پشتیبان | Pause / StartMenu / Settings / Notification | ✅ |

## وابستگی‌ها
- فونت‌ها: `/Game/UI/Tablet/Fonts/Vazirmatn-*`
- همه‌ی UIها به BP_Player و BP_PlayerMode وابسته‌اند.

## مشکلات شناخته‌شده
- BP_PlayerMode برای تست، `M1_GoToPower` و `M1_FindFuse` را با Delay خودکار Complete می‌کند — قبل از release حذف شود.
- Auto-Advance Mission هنوز M2_Fuel را هاردکد دارد.
- ابزار `search_call_sites` ادیتور را کرش می‌دهد (دو بار).

## رفع باگ / بهبود
- Accessed None در Show/Hide Interaction (MainMenu) → Branch(bIsMainMenu).
- PumpQueue در NotificationContainer: Get(0) بعد از RemoveIndex → ترتیب اصلاح شد.
- Restart: `ResetAllGameData` اضافه شد؛ بدون آن `SetGamePaused(true)` بعد از OpenLevel باقی می‌ماند.

## یادداشت‌های توسعه
- لاگ کامل: `.ai/PROGRESS.md`، درس‌ها: `.ai/LEARNINGS.md`.
- نکات DSL و ابزار MCP: `.ai/SKILLS/`.
