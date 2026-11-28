# F2 — Fuel

- **رنگ zone:** زرد #F5C518
- **هدف اتاق:** بارگیری سوخت راکت از راه دور.
- **معما:** ترتیب شیرها: پاکسازی → سردسازی → پرکردن اکسیدکننده → پرکردن سوخت؛ در حین پر شدن فشار را با شیر تخلیه در بازه‌ی سبز نگه دار. نوار پیشرفت ۲۵/۵۰/۷۵/۱۰۰٪.

## Propهای مهم
پنل P&ID ۴×۲ m (`T_F2_PID.png`) + کنسول ۵ کلید، نوار پیشرفت ۳×۰.۳ m (مش پرشونده)، عقربه‌ی فشار، ۳ شیر دستی + گیج، پمپ اصلی/کمکی، میز آچار، کابینت مواد خطرناک، بشکه‌ها.

## Emptyهای تعامل
| Empty | ue_class | Objective | UE (cm) |
|---|---|---|---|
| `INT_Elev_Button_F2` | BP_ElevatorButton |  | -767, -85, 730 |
| `INT_Elev_Door_F2` | BP_ElevatorDoor |  | -775, -230, 710 |
| `INT_F2_ExitGate` | BP_EmergencyExit |  | -1145, -620, 725 |
| `INT_F2_HandValve_01` | BP_HandValve |  | 1105, -550, 730 |
| `INT_F2_HandValve_02` | BP_HandValve |  | 1105, -850, 730 |
| `INT_F2_HandValve_03` | BP_HandValve |  | 1105, -1150, 730 |
| `INT_F2_Hazmat` | BP_HazmatCabinet |  | -1090, -1050, 700 |
| `INT_F2_PressureGauge` | BP_PressureDisplay |  | -88, -36, 862 |
| `INT_F2_Progress` | BP_LoadProgress |  | 100, -35, 714 |
| `INT_F2_ValveChill` | BP_FuelValve | M2_PurgeChill | 177, -64, 700 |
| `INT_F2_ValveFillFuel` | BP_FuelValve | M2_FillFuel | 21, -64, 700 |
| `INT_F2_ValveFillOx` | BP_FuelValve | M2_FillOx | 99, -64, 700 |
| `INT_F2_ValvePurge` | BP_FuelValve | M2_PurgeChill | 255, -64, 700 |
| `INT_F2_ValveVent` | BP_FuelValve | M2_FillOx | -57, -64, 700 |
| `INT_F2_Wrench` | BP_PickupWrench |  | 195, -849, 695 |

## Emptyهای متن (فارسی)
- `TXT_Dir_F2`: «به سمت کنسول سوخت»
- `TXT_Elev_Btn1_F2`: «۱»
- `TXT_Elev_Btn2_F2`: «۲»
- `TXT_Elev_Btn3_F2`: «۳»
- `TXT_Elev_Btn4_F2`: «۴»
- `TXT_Elev_Btn5_F2`: «۵»
- `TXT_Elev_Display_F2`: «طبقه فعلی: ۱»
- `TXT_Elev_Side_F2`: «آسانسور — طبقه ۲»
- `TXT_Elev_SignNum_F2`: «۲»
- `TXT_Elev_Sign_F2`: «آسانسور»
- `TXT_Elev_Title_F2`: «فراخوانی»
- `TXT_F2_Chair_01`: «صندلی اپراتور»
- `TXT_F2_SwitchChill`: «شیر ۲ — سردسازی»
- `TXT_F2_SwitchFillFuel`: «شیر ۴ — پرکردن سوخت»
- `TXT_F2_SwitchFillOx`: «شیر ۳ — پرکردن اکسیدکننده»
- `TXT_F2_SwitchPurge`: «شیر ۱ — پاکسازی»
- `TXT_F2_SwitchVent`: «شیر ۵ — تخلیه»
- `TXT_F2_console`: «کنسول کنترل اصلی»
- `TXT_F2_extinguisher`: «کپسول آتش‌نشانی (سوخت)»
- `TXT_F2_flammable`: «خطر — مواد قابل اشتعال»
- `TXT_F2_hand1`: «شیر دستی ۱»
- `TXT_F2_hand2`: «شیر دستی ۲»
- `TXT_F2_hand3`: «شیر دستی ۳»
- `TXT_F2_hazmat`: «مواد خطرناک — کپسول آتش‌نشانی»
- `TXT_F2_load_ctrl`: «کنترل بارگیری»
- `TXT_F2_pid_title`: «نقشه‌ی لوله‌کشی سوخت»
- `TXT_F2_progress`: «پیشرفت بارگیری: ۰٪»
- `TXT_F2_pump_aux`: «پمپ کمکی»
- `TXT_F2_pump_main`: «پمپ اصلی»
- `TXT_F2_title`: «طبقه ۲ — سیستم سوخت»
- `TXT_Room_F2`: «اتاق سیستم سوخت»

## نکات برای UE
- `SM_F2_ProgressFill_01`: pivot در انتهای راست → Scale X از ۰ تا ۱ از راست به چپ پر می‌شود. صدای hum پمپ در UE.
- متن‌ها: UMG Widget Component، فونت Vazirmatn.
- نور اتاق در UE (در Blender فقط مش چراغ‌ها).
