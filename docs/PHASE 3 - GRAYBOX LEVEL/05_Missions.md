# ماموریت‌ها و Objectiveها

فایل داده: `UE_Export/missions.json` (فیلدها مطابق `S_MissionData` و `S_ObjectiveData`). تایمر کل: ۶۰۰ ثانیه.

## M1_Power — تولید برق (طبقه 1)
- RequiredMissionID: `—`
- TimeLimit: 0 (نامحدود؛ تایمر کل)

| ObjectiveID | عنوان | نوع |
|---|---|---|
| `M1_ReadLoads` | جدول بارها را روی میز هولوگرافیک بخوان | Interact |
| `M1_AssignBreakers` | ۶ کلید را روی ۳ فاز تقسیم کن (هیچ فازی بیش از حد نشود) | Interact |
| `M1_CloseMain` | کلید اصلی را وصل کن | Interact |

OnComplete: Elevator.UnlockFloor(2)، StatusBoard F4/F5 row Power = GO، Rocket: pad + tower lights on

## M2_Fuel — بارگیری سوخت (طبقه 2)
- RequiredMissionID: `M1_Power`
- TimeLimit: 0 (نامحدود؛ تایمر کل)

| ObjectiveID | عنوان | نوع |
|---|---|---|
| `M2_PurgeChill` | شیر پاکسازی و بعد سردسازی را باز کن | Interact |
| `M2_FillOx` | پرکردن اکسیدکننده (فشار را در بازه‌ی سبز نگه دار) | Interact |
| `M2_FillFuel` | پرکردن سوخت | Interact |
| `M2_ClosePanel` | شیرهای پرکردن را ببند — بارگیری کامل | Interact |

OnComplete: Elevator.UnlockFloor(3)، Progress bar 100%، Rocket: venting/frost FX

## M3_Repair — تعمیر (طبقه 3)
- RequiredMissionID: `M2_Fuel`
- TimeLimit: 0 (نامحدود؛ تایمر کل)

| ObjectiveID | عنوان | نوع |
|---|---|---|
| `M3_ReadFault` | کد خطا را روی ترمینال بخوان و در جدول پیدا کن | Interact |
| `M3_PickSpare` | قطعه‌ی یدکی درست را از قفسه بردار | Collect |
| `M3_InstallSpare` | قطعه را در شکاف درست رک بگذار | Interact |
| `M3_RunDiag` | دکمه‌ی شروع تست را بزن (۵ ثانیه) | Interact |

OnComplete: Elevator.UnlockFloor(4)، Rocket: arm 3 green light

## M4_Control — کنترل مرکزی (طبقه 4)
- RequiredMissionID: `M3_Repair`
- TimeLimit: 0 (نامحدود؛ تایمر کل)

| ObjectiveID | عنوان | نوع |
|---|---|---|
| `M4_BypassPower` | کنسول ۱: حسگر ناهمخوان را کنار بگذار و تأیید کن | Interact |
| `M4_BypassPropellant` | کنسول ۲: حسگر ناهمخوان را کنار بگذار و تأیید کن | Interact |
| `M4_BypassFlight` | کنسول ۳: حسگر ناهمخوان را کنار بگذار و تأیید کن | Interact |
| `M4_ConfirmGo` | تأیید نهایی | Interact |

OnComplete: Elevator.UnlockFloor(5)، Rocket: umbilical arms 1-3 retract

## M5_Launch — پرتاب (طبقه 5)
- RequiredMissionID: `M4_Control`
- TimeLimit: 60

| ObjectiveID | عنوان | نوع |
|---|---|---|
| `M5_ArmKey` | دکمه‌ی آرم — شمارش معکوس از T-30 | Interact |
| `M5_SafetyCheck` | چک‌لیست ایمنی: چهار چراغ سبز | Auto |
| `M5_Ignite` | احتراق در پنجره‌ی T-3 | Interact |
| `M5_Release` | رهاسازی وقتی تراست بالای ۹۵٪ | Interact |

OnComplete: Arm 4 retracts، Launch sequence on ROCKET_Root، Final result UI

نکته: نوع Objective (`E_ObjectiveType`) را با Enum واقعی پروژه تطبیق دهید؛ اینجا GoTo/Interact/Collect/Auto فرض شده.
