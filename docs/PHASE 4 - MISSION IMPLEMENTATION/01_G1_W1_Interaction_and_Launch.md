# G1 + W1 — اتصال تعامل‌ها به هدف‌ها و پرتاب راکت (MS1)
به‌روز: 2026-10-15 · تسک‌ها: G1، W1 · وضعیت: ✅ ساخته و در PIE تست شد

## هدف
بازی از F1 تا Win با دکمه‌ی E قابل‌بازی باشد: هر شیء تعاملی یا یک Objective را کامل کند یا فقط پیام بدهد؛ بعد از آخرین Objective راکت بالا برود و صفحه‌ی Win بیاید.

## G1 — چه ساخته شد
- ۶۸ شیء `INT_*` در `L_LaunchFacility`: ۵۱ تا روی `BP_Interactable_Base` (همه ردیف دارند)، ۱۲ تا آسانسور (کار E3 تا E5)، ۵ تا TargetPoint بدون BP (میز، جدول کد، ۳ صندلی؛ تزئینی و عمدی بدون تعامل).
- `DoInteract` در Base حالا دو نوع شیء را جدا می‌کند:
  - **PRIMARY** (۱۹ شیء، `ObjectiveID` دارد): Objective را فقط وقتی کامل می‌کند که نوبتش باشد؛ وگرنه خطای «هنوز زود است».
  - **بازخوردی** (۳۲ شیء، `ObjectiveID = None`): پیام «اطلاعات» با متن `Done` از `DT_InteractText`؛ هر بار قابل تکرار؛ Objective را عوض نمی‌کند.
- ۲۰ متن خالی در `DT_InteractText` (ستون Done) پر شد. متن‌ها را همان‌جا عوض کن.

## W1 — چه ساخته شد
- `BP_PlayerMode.LaunchRocket` (رویداد در EventGraph): تایمر را متوقف می‌کند، راکت (Actor با تگ `ROCKET_Root`) را با `MoveComponentTo` بالا می‌برد، بعد `GameOver(Win)`.
- `CheckWin` دیگر مستقیم Win نمی‌دهد؛ `LaunchRocket` را صدا می‌زند.
- ۱۵ مش `M_ROCKET_*` به `ROCKET_Root` وصل شدند (Movable). پد و برج ثابت می‌مانند.
- متغیرهای قابل‌ویرایش روی BP_PlayerMode: `LaunchHeight` = 60000 سانتی‌متر (۶۰۰ متر)، `LaunchDuration` = 6 ثانیه.

## چطور عوضش کنم
- ارتفاع/مدت پرتاب: BP_PlayerMode ← Defaults ← LaunchHeight / LaunchDuration.
- متن پیام هر شیء: `/Game/LaunchFacility/Data/DT_InteractText` (ستون Done).
- اتصال شیء به هدف: `DT_InteractBindings` (ستون ObjectiveID).

## تست (PIE، فراخوانی واقعی Interact)
| تست | نتیجه |
|---|---|
| ۳۲ شیء بازخوردی | هر کدام پیام خودش را داد (۳۲ از ۳۲) |
| فشار خارج از نوبت (F5_RELEASE در M1) | رد شد، وضعیت Objectiveها تغییر نکرد |
| بازی کامل F1 تا Win | ۱۹ از ۱۹ Objective: Active ← Completed |
| پرتاب | z راکت: 0 ← 7503 ← 29238 ← 60000؛ Win فقط بعد از رسیدن به 60000؛ تایمر ثابت ماند |

اسکریپت‌ها: `.ai/TOOLS/run_full.sh`، `run_w1.sh`، `pie_g1_probe.py`.

## محدودیت‌ها (برای تست دستی تو)
- تست من Interact را مستقیم صدا می‌زند؛ هدف‌گیری با دوربین و ردیاب (Trace) و دیده‌شدن prompt را باید خودت در بازی ببینی.
- حرکت راکت خطی با شتاب اولیه است؛ افکت، دود و صدا = MS3.
- ۱۲ شیء آسانسور هنوز منطق ندارند (E1 تا E6).
