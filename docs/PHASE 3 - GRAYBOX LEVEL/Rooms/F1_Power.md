# F1 — Power

- **رنگ zone:** خاکستری #6B7280
- **هدف اتاق:** تولید برق اضطراری برای کل سامانه.
- **معما:** ۶ بار مصرفی را با ۶ کلید روی ۳ فاز تقسیم کن تا هیچ فازی از ظرفیت (مثلاً ۳۵ kW) نگذرد؛ بعد کلید اصلی. بیش‌بار = قطعی ۵ ثانیه.

## Propهای مهم
میز هولوگرافیک وسط، پنل ۶ کلید + ۳ گیج فاز (دیوار شرقی)، کلید اصلی (شمال‌شرق)، ۲ ترانسفورمر، ژنراتور، کابل‌تری، میز پایش با ۲ مانیتور، کمد ابزار، قفسه‌ی قطعات، تابلوهای فارسی (اطلس `T_F1_SignAtlas.png`).

## Emptyهای تعامل
| Empty | ue_class | Objective | UE (cm) |
|---|---|---|---|
| `INT_Elev_Button_F1` | BP_ElevatorButton |  | -767, -85, 130 |
| `INT_Elev_Cabin` | BP_Elevator |  | -970, -230, 0 |
| `INT_Elev_Door_F1` | BP_ElevatorDoor |  | -775, -230, 110 |
| `INT_Elev_Panel_Inside` | BP_ElevatorButton |  | -803, -105, 130 |
| `INT_F1_Breaker_01` | BP_Breaker | M1_AssignBreakers | 1120, -290, 150 |
| `INT_F1_Breaker_02` | BP_Breaker | M1_AssignBreakers | 1120, -410, 150 |
| `INT_F1_Breaker_03` | BP_Breaker | M1_AssignBreakers | 1120, -530, 150 |
| `INT_F1_Breaker_04` | BP_Breaker | M1_AssignBreakers | 1120, -650, 150 |
| `INT_F1_Breaker_05` | BP_Breaker | M1_AssignBreakers | 1120, -770, 150 |
| `INT_F1_Breaker_06` | BP_Breaker | M1_AssignBreakers | 1120, -890, 150 |
| `INT_F1_ExitGate` | BP_EmergencyExit | M1_CloseMain | -1145, -620, 125 |
| `INT_F1_LoadTable` | BP_LoadTable | M1_ReadLoads | 0, -800, 105 |
| `INT_F1_MainSwitch` | BP_MainSwitch | M1_CloseMain | 1045, -1515, 150 |
| `INT_F1_PhaseGauge_A` | BP_PhaseGauge | M1_AssignBreakers | 1140, -1100, 175 |
| `INT_F1_PhaseGauge_B` | BP_PhaseGauge | M1_AssignBreakers | 1140, -1240, 175 |
| `INT_F1_PhaseGauge_C` | BP_PhaseGauge | M1_AssignBreakers | 1140, -1380, 175 |

## Emptyهای متن (فارسی)
- `TXT_Dir_F1`: «به سمت پنل توزیع برق»
- `TXT_Elev_Btn1_F1`: «۱»
- `TXT_Elev_Btn1_Inside`: «۱»
- `TXT_Elev_Btn2_F1`: «۲»
- `TXT_Elev_Btn2_Inside`: «۲»
- `TXT_Elev_Btn3_F1`: «۳»
- `TXT_Elev_Btn3_Inside`: «۳»
- `TXT_Elev_Btn4_F1`: «۴»
- `TXT_Elev_Btn4_Inside`: «۴»
- `TXT_Elev_Btn5_F1`: «۵»
- `TXT_Elev_Btn5_Inside`: «۵»
- `TXT_Elev_Display_F1`: «طبقه فعلی: ۱»
- `TXT_Elev_Display_Inside`: «طبقه فعلی: ۱»
- `TXT_Elev_Side_F1`: «آسانسور — طبقه ۱»
- `TXT_Elev_SignNum_F1`: «۱»
- `TXT_Elev_Sign_F1`: «آسانسور»
- `TXT_Elev_Title_F1`: «فراخوانی»
- `TXT_F1_Breaker01`: «کلید ۱»
- `TXT_F1_Breaker02`: «کلید ۲»
- `TXT_F1_Breaker03`: «کلید ۳»
- `TXT_F1_Breaker04`: «کلید ۴»
- `TXT_F1_Breaker05`: «کلید ۵»
- `TXT_F1_Breaker06`: «کلید ۶»
- `TXT_F1_Chair_01`: «صندلی اپراتور»
- `TXT_F1_Chair_02`: «صندلی اپراتور»
- `TXT_F1_Console`: «کنسول کنترل اصلی»
- `TXT_F1_DeskTitle`: «میز پایش بار»
- `TXT_F1_DistPanel`: «پنل توزیع برق»
- `TXT_F1_Transformer`: «ترانسفورمر اصلی»
- `TXT_Room_F1`: «اتاق تولید برق»

## نکات برای UE
- اطلس متن F1 روی مش پخته شده (بقیه‌ی طبقات Empty متن دارند). اعداد بار با seed تصادفی + بررسی حل‌پذیری (حداکثر ۷۲۹ حالت).
- متن‌ها: UMG Widget Component، فونت Vazirmatn.
- نور اتاق در UE (در Blender فقط مش چراغ‌ها).
