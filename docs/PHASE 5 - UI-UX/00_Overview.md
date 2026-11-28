# PHASE 5 — UI / UX: Overview

## هدف
تمام UIهای بازیکن طبق TaskList: HUD، منوها، نوتیف‌ها، نتیجه‌ی نهایی. تم: dark navy-teal `#0A2E38`، border cyan `#3AC9E0`، گوشه 12px، فونت Vazirmatn، RTL.

**وضعیت فاز: ✅ تکمیل (2026-10-06).** بدهی‌های باقی‌مانده در «مشکلات شناخته‌شده».

## چک‌لیست TaskList (وضعیت 2026-10-06)
| آیتم | وضعیت | توضیح |
|---|---|---|
| Crosshair | ✅ | نقطه داخل `/Game/UI/Widgets/WP_Interaction` (IMG_Dot_Filled/Stroked)؛ ویجت جدا ندارد |
| Interaction Prompt | ✅ | `WP_Interaction` (کلید + متن)، از BP_Player و WB_PlayerHud |
| Timer UI | ✅ (تصمیم) | **HUD تایمر ساخته نمی‌شود** (تصمیم کاربر)؛ فقط RemainingTime داخل WB_Tablet |
| Objective UI | ⏸ | `WB_ObjectiveItem` در WB_Tablet؛ `RefreshObjectives` تأیید نشده. نوتیف Completed/Failed ✅ |
| Mission Status | ✅ | `WB_MissionItem` در WB_Tablet |
| Tablet | ✅ | `/Game/UI/Tablet/Widgets/Tablet/WB_Tablet` |
| Warning / Error / Success UI | ✅ | از Notification (`ShowWarning/ShowError/ShowSuccess`) |
| Pause Menu | ✅ | عملکرد + Polish بصری (`01_PauseMenu_UI.md`) |
| Restart UI | ✅ | دکمه‌ی Restart در `WB_FinalResult` (→ `ResetAllGameData` + OpenLevel) |
| Final Result | ✅ | `WB_FinalResult` (Win/Lose/Timeout)؛ Stats placeholder (`05_FinalResult_UI.md`) |
| Start Menu + Settings | ✅ | خارج از TaskList، ولی موجود |

## فایل‌ها (مسیر assetها)
- `/Game/UI/Menus/` → WB_PauseMenu، WB_StartMenu، **WB_FinalResult**، **E_FinalResult**
- `/Game/UI/Settings/` → WB_Settings، WP_Settings_*
- `/Game/UI/Notifications/` → WB_Notification، WB_NotificationContainer، E_NotificationType
- `/Game/UI/HUD/WB_PlayerHud`، `/Game/UI/Widgets/WP_Interaction`، `/Game/UI/Tablet/`

## اسناد این پوشه
| فایل | موضوع |
|---|---|
| 01_PauseMenu_UI | منوی Pause + مشخصات استایل |
| 02_StartMenu_UI | منوی شروع + دکمه‌های Dev |
| 03_Settings_UI | تنظیمات |
| 04_Notification_UI | نوتیف‌ها |
| 05_FinalResult_UI | نتیجه‌ی نهایی (Win/Lose/Timeout) |

منطق هر سیستم: `PHASE 2 - CORE SYSTEMS`. تم و توکن‌ها: `.ai/SKILLS/06_Widget_Theme_Style.md`.

## API / Functionها
- Notification: `BP_Player.ShowInfo/ShowWarning/ShowError/ShowSuccess(Title, Body)`
- Final Result: `BP_Player.ShowFinalResult(ResultType, StatsText)` و `ResetAllGameData()`

## نحوه استفاده (مثال کوتاه)
`Cast To BP_Player (GetPlayerPawn 0) → ShowWarning(Title, Body)` یا `→ ShowFinalResult(Win/Lose/Timeout, StatsText)`.

## منطق / Flow
HUD در BP_Player (اگر `!bIsMainMenu`) ساخته می‌شود؛ Notification Container مستقل و lazy (ZOrder 50). Final Result: ZOrder 200 + GameAndUI + Pause.

## وابستگی‌ها
- فونت‌ها: `/Game/UI/Tablet/Fonts/Vazirmatn-Bold_Font`، `Vazirmatn-Regular_Font`.

## مشکلات شناخته‌شده
- `ShowFinalResult` فقط از دکمه‌های Dev صدا زده می‌شود؛ اتصال به گیم‌پلی (Timer Timeout / پایان M5 / Fail) باقی است.
- Stats در Final Result به Mission/Timer وصل نیست.
- دکمه‌های `BTN_Dev*` در WB_StartMenu قبل از release حذف شوند.
- تست PIE دستی: FinalResult (۳ حالت/Restart/Exit)، Pause، رنگ/آیکن/Btn_Dismiss نوتیف.
- `RefreshObjectives` تأیید نشده.
- WB_StartMenu هنوز به تم جدید منتقل نشده.

## رفع باگ / بهبود
- Warning/Error/Success به یک سیستم واحد (Notification) منتقل شد.
- Restart + Final Result با یک ویجت واحد اضافه شد.

## یادداشت‌های توسعه
- UI جدا برای Warning/Error/Success نساز؛ ویجت جدا برای Win/Lose/Timeout هم نساز.
- Timer HUD نمی‌خواهیم.
