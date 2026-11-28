# لیست Blueprintها

همه‌ی BPهای موجود در پروژه خالی‌اند → همه جدید ساخته می‌شوند. سیستم‌های آماده: MissionManager، ObjectiveManager، TimerManager، Tablet، Interact (کلید E).
هر BP تعامل‌پذیر: پیاده‌سازی `BP_Interact` (Can_Interact? / Interact / Interact_Prompt) و در پایان کار `ObjectiveManager.CompleteObjective(ID)`.

| طبقه | Blueprint | تعداد | Empty(ها) | کار |
|---|---|---|---|---|
| F1 | BP_LoadTable | 1 | INT_F1_LoadTable | نمایش جدول بار (اعداد تصادفی + solver) |
| F1 | BP_Breaker | 6 | INT_F1_Breaker_01..06 | هر E: فاز A→B→C |
| F1 | BP_PhaseGauge | 3 | INT_F1_PhaseGauge_A..C | جمع بار هر فاز، قرمز اگر بیش‌بار |
| F1 | BP_MainSwitch | 1 | INT_F1_MainSwitch | اگر همه‌ی فازها مجاز → Complete M1 |
| F1 | BP_EmergencyExit | 1 | INT_F1_ExitGate | placeholder (بدون پله) |
| F2 | BP_FuelValve | 5 | INT_F2_ValvePurge/Chill/FillOx/FillFuel/Vent | ترتیب گام‌ها؛ Vent = کنترل فشار |
| F2 | BP_PressureDisplay | 1 | INT_F2_PressureGauge | حرکت عقربه، بازه‌ی سبز 0.45..0.65 |
| F2 | BP_LoadProgress | 1 | INT_F2_Progress | Scale X مش پرشونده ۰..۱، ۴ مرحله |
| F2 | BP_PickupWrench | 1 | INT_F2_Wrench | اختیاری |
| F2 | BP_HazmatCabinet | 1 | INT_F2_Hazmat | دکور/اختیاری |
| F2 | BP_HandValve | 3 | INT_F2_HandValve_01..03 | دکور/اختیاری |
| F2 | BP_EmergencyExit | 1 | INT_F2_ExitGate | placeholder |
| F3 | BP_DiagTerminal | 1 | INT_F3_Terminal | کد خطا (تصادفی از جدول) |
| F3 | BP_RackSocket | 4 | INT_F3_RackSlot_1..4 | قبول قطعه‌ی درست |
| F3 | BP_SparePart | 4 | INT_F3_Spare_01..04 | قابل برداشتن، شناسه‌ی نوع |
| F3 | BP_DiagButton | 1 | INT_F3_DiagButton | تست ۵ ثانیه → PASS/FAIL |
| F4 | BP_ConsoleStation | 3 | INT_F4_Console_01..03 | ۳ مقدار حسگر، یکی ناهمخوان |
| F4 | BP_SensorBypass | 9 (۳ در هر کنسول) | INT_F4_Sensor_A..C (+ مختصات هر کنسول در props) | کنار گذاشتن حسگر |
| F4 | BP_FinalApprove | 1 | INT_F4_ApproveButton | فعال وقتی هر ۳ کنسول تأیید شد |
| F4 | BP_StatusBoard | 1 | INT_F4_StatusBoard | ۴ ردیف GO/NO-GO |
| F4 | BP_DocsShelf | 1 | INT_F4_DocsShelf | اختیاری (راهنما) |
| F5 | BP_LaunchButton | 3 | INT_F5_Button_ARM/IGNITION/RELEASE | یک کلاس با متغیر `Button` |
| F5 | BP_CountdownDisplay | 1 | INT_F5_CountdownDisplay | T-30 → T-0 |
| F5 | BP_StatusBoard | 1 | INT_F5_StatusBoard | ۷ ردیف |
| F5 | BP_ThrustDisplay | 1 | INT_F5_ThrustDisplay | آستانه‌ی ۹۵٪ |
| F5 | BP_AbortButton | 1 | INT_F5_CancelButton | اختیاری (لغو ایمن) |
| آسانسور | BP_Elevator | 1 | INT_Elev_Cabin | Timeline، ۵ s هر طبقه |
| آسانسور | BP_ElevatorButton | 6 | INT_Elev_Button_F1..F5 + INT_Elev_Panel_Inside | قفل تا Complete ماموریت قبلی |
| آسانسور | BP_ElevatorDoor | 5 | INT_Elev_Door_F1..F5 | دو لنگه، ۰.۹ m لغزش، چراغ قرمز/سبز |

نام کلاس‌ها همان `ue_class` در `empties.json` است؛ اگر نام دیگری خواستید (مثل BP_Breaker به‌جای BP_PowerPanel) فقط همین ستون را عوض کنید.

## قفل آسانسور
`MissionManager` تابع `IsMissionCompleted` ندارد. معادل: `GetMissionByID("M{N-1}_...")` → `State == Completed (NewEnumerator3)`. دکمه‌ی F1 شرط ندارد.
