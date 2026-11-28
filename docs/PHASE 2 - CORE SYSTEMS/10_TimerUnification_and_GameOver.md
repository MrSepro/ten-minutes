# سیستم زمان (Timer) و پایان بازی
به‌روز: 2026-10-13 · نقشه: `.ai\PROJECT_MAP.md` · تصمیم‌ها: `.ai\DECISIONS.md` (D08، D09)

## هدف
یک **ساعت واحد** برای کل بازی. هر جا که زمان لازم است از همین ساعت می‌خواند؛ هیچ نسخه‌ی دومی از زمان وجود ندارد. پایان بازی (برد، باخت، تایم‌اوت) هم از یک مسیر واحد می‌گذرد.

## فایل‌ها
| Asset | مسیر | نقش |
|---|---|---|
| `BP_TimerManager` | `/Game/Timer/Manager/` | **تنها مالک زمان.** Component روی `BP_PlayerMode` |
| `BP_PlayerMode` | `/Game/Core/` | مالک Managerها؛ فقط بین آن‌ها وصل می‌کند و پایان بازی را نشان می‌دهد |
| `WB_Tablet` | `/Game/UI/Tablet/Widgets/Tablet/` | تنها نمایش‌دهنده‌ی زمان (طبق تصمیم کاربر؛ HUD زمان نداریم) |
| `WB_FinalResult` | `/Game/UI/Menus/` | صفحه‌ی نتیجه (یک ویجت برای برد/باخت/تایم‌اوت) |

## API (ورودی ← خروجی)
**BP_TimerManager**
| تابع | کار |
|---|---|
| `StartTimer()` | `RemainingTime=TotalTime`، روشن، هشدار ریست |
| `UpdateTimer(DeltaTime)` | هر فریم از `BP_PlayerMode.Tick`: اگر روشن است کم می‌کند ← `OnTimerTick(RemainingTime)` ← `EvaluateTimer` |
| **`EvaluateTimer()`** (جدید) | **تنها جای تصمیم‌گیری:** اگر روشن و زمان ≤۰ ← زمان=۰، خاموش، `OnTimerTimeout`. وگرنه اگر زمان ≤ آستانه و هشدار نداده ← `OnTimerWarning` (فقط یک‌بار) |
| `ApplyPenalty(PenaltySeconds)` | کم می‌کند و **بلافاصله** `EvaluateTimer` (جریمه هم می‌تواند بازی را تمام کند) |
| `PauseTimer()` / `ResumeTimer()` / `ResetTimer()` | همان قبلی |
| `GetRemainingTime()` ← Float · `FormatTime(Seconds)` ← Text «دقیقه:ثانیه» | خواندن و قالب‌بندی |
| Dispatcherها | `OnTimerTick(Remaining)`، `OnTimerWarning`، `OnTimerTimeout` |
| متغیرها | `TotalTime` (فعلاً **۷۵ ثانیه، عمداً تستی**)، `WarningThreshold` (۶۰)، `RemainingTime`، `bIsRunning`، `bWarningTriggered` |

**BP_PlayerMode** (پایان بازی)
| تابع/رویداد | کار |
|---|---|
| `GameOver(ResultType)` | تنها راه نمایش صفحه‌ی نتیجه: `BP_Player.ShowFinalResult(ResultType, BuildResultStats())` |
| `CheckWin()` | بعد از `AutoUnlockNextMission`: اگر `CurrentMissionID` خالی ← `GameOver(Win)` |
| `OnMissionFail` / `OnTimeUp` | `GameOver(Lose)` / `GameOver(Timeout)` |
| `BuildResultStats()` ← Text | «ماموریت‌های کامل‌شده: x از y \| زمان باقی‌مانده: mm:ss» |
| `CountCompletedMissions()` ← Int (pure) | جای ماموریت فعلی در `DT_Missions` |
| `GetFormattedTime()` ← Text | فقط به `BP_TimerManager` پاس می‌دهد |

## Flow
```
PlayerMode.Tick → TimerManager.UpdateTimer → (کم کردن) → OnTimerTick → Tablet
                                            → EvaluateTimer → OnTimerWarning (یک‌بار)
                                                            → OnTimerTimeout → PlayerMode.HandleTimerTimeout → OnTimeUp → GameOver(Timeout)
MissionManager.OnMissionFailed → HandleMissionFailed → OnMissionFail → GameOver(Lose)
MissionManager.OnMissionCompleted → AutoUnlockNextMission → CheckWin → GameOver(Win)
```

## وابستگی‌ها
وابسته به: `BP_MissionManager` (ماموریت فعلی)، `DT_Missions` (تعداد کل)، `BP_Player.ShowFinalResult`. وابسته‌اند به آن: `WB_Tablet` (Bind به `OnTimerTick`)، `BP_PlayerMode`.

## تصمیم‌ها و تغییرات این نسخه
- **باگ Timeout:** شرط «زمان ≤۰» داخل شاخه‌ی هشدار بود؛ اگر زمان بدون عبور از آستانه می‌پرید (جریمه‌ی زیاد، فریم طولانی)، Timeout هرگز رخ نمی‌داد. حالا در `EvaluateTimer` مستقل از هشدار بررسی می‌شود. زنجیره‌ی ۱۳ گره‌ی قدیمی حذف شد.
- **یک ساعت:** از `BP_PlayerMode` شش متغیر مرده حذف شد (`RemainingTime`، `IsTimerActive?`، `CurrentMainStage`، `CurrentTaskDescription`، `CurrentObjectiveText`، `CurrentSubObjectiveText`). هیچ گرافی استفاده‌شان نمی‌کرد. `GetFormattedTime` که زمان را جدا حساب می‌کرد حالا به Timer می‌سپارد.
- پشتیبان قبل از تغییر: `hermes\backups\ue_pre_timer_unify`.

## تست (PIE، 2026-10-13)
| سناریو | نتیجه |
|---|---|
| پرش ناگهانی زمان از ۴۸ ثانیه به منفی (حالت باگ قدیمی) | ✅ صفحه‌ی نتیجه + Pause + `bIsRunning=false` |
| `ApplyPenalty` بزرگ | ✅ همین نتیجه |
| شمارش زمان واقعی بدون دست‌کاری | ✅ ۶۵٫۵ ← ۴۹٫۵ (هشدار فقط یک‌بار) ← ۱۷٫۴ ← ۰ + صفحه‌ی نتیجه |
| برد (M5 کامل) | ✅ |
| باخت (Fail ماموریت) | ✅ |
| Pause/Resume، Restart از صفحه‌ی نتیجه | ⏸ تست نشده |

## مشکلات شناخته‌شده
- `TotalTime=75` عمداً تستی است (تصمیم کاربر)؛ مقدار نهایی بعداً.
- `OnTimerWarning` به هیچ‌چیزی وصل نیست (هشدار بصری/صوتی در MS3).
- `WB_SmartTablet_BACKUP_BEFORE_CLEAR` هنوز `GetFormattedTime` را صدا می‌زند (ویجت قدیمی، لگسی).
