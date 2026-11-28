# PHASE 3 — وضعیت واقعی سمت UE (به‌روز: 2026-10-12)

نقشه: `/Game/LaunchFacility/Maps/L_LaunchFacility` (UE 5.8.2). واحد cm. تبدیل Blender→UE: (x, −y, z)×100.

## ساخته‌شده و تست‌شده
| مورد | وضعیت | یادداشت |
|---|---|---|
| ساختمان ۵ طبقه + شفت آسانسور | ✅ ایمپورت | کف طبقه‌ها z = 0/600/1200/1800/2400 |
| ۴۴۳ مش M_* + ۶۸ آکتور INT_* + ۱۶۳ مارکر TXT_* | ✅ در نقشه | TXT فعلاً فقط تگ دارد، ویجت ندارد |
| ۲۵ BP تعامل F1..F5 | ✅ فرزند BP_Interactable_Base | منطق مشترک + جدول؛ ۳ BP آسانسور هنوز پوسته |
| DataTableها (`/Game/LaunchFacility/Missions`) | ✅ | DT_Missions، DT_Objectives، **DT_ObjectiveOrder** (جدید) |
| زنجیره Mission/Objective/Timer | ✅ PIE | M1→M5 و Cheat کنسول (`SkipToMission`) |
| ترتیب هدف‌ها (Step) | ✅ تست PIE (2026-10-13) | هر لحظه فقط یک Objective هر Step فعال؛ M4 موازی درست |
| Win/Lose/Timeout + صفحه‌ی نتیجه | ✅ تست PIE | سند: PHASE 2/10_TimerUnification_and_GameOver.md |
| زمان واحد (TimerManager) | ✅ تست PIE | باگ Timeout رفع شد |
| صداهای پایه | ✅ فایل WAV | `Source_Audio/LaunchFacility/` — import در UE بعد از بسته‌شدن دیالوگ ادیتور |

## ترتیب هدف‌ها (DT_ObjectiveOrder)
هدف‌های هم‌Step هم‌زمان فعال می‌شوند؛ Step بعدی وقتی فعال می‌شود که همه‌ی Step قبلی Completed باشند.
- M1: ReadLoads(11) → AssignBreakers(12) → CloseMain(13)
- M2: PurgeChill(21) → FillOx(22) → FillFuel(23) → ClosePanel(24)
- M3: ReadFault(31) → PickSpare(32) → InstallSpare(33) → RunDiag(34)
- M4: BypassPower, BypassPropellant, BypassFlight (همه 41، موازی) → ConfirmGo(42)
- M5: ArmKey(51) → SafetyCheck(52) → Ignite(53) → Release(54)
قانون: هر Objective جدید باید یک ردیف در DT_ObjectiveOrder داشته باشد (بدون ردیف = Step 0 = بلافاصله فعال).

## باز / در انتظار
- آسانسور (BP_Elevator، BP_ElevatorButton، BP_ElevatorDoor): نقشه‌ی راه در `.ai/SYSTEMS/elevator.md`.
- منطق ۲۸ BP تعامل، ویجت TXT_*، SFX در نقشه.
- پیت آسانسور و پوشش ترنچ: ویرایش دستی کاربر (دست نمی‌خورد).
- نور فقط در UE؛ Blender فقط هندسه.
- مرتب‌سازی TaskList فاز ۳: چک‌باکس «قرار دادن محل تعامل‌ها» انجام‌شده است (INT_*)؛ «تست Navigation» و «تست زمان رفت‌وآمد» بعد از آسانسور.
