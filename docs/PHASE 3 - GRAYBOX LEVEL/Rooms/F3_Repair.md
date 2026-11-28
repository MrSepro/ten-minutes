# F3 — Repair

- **رنگ zone:** نارنجی #E85D1F
- **هدف اتاق:** تعمیر لینک داده‌ی بازوی ۳.
- **معما:** کد خطا روی ترمینال → جدول کد خطا → قطعه‌ی درست از قفسه → نصب در شکاف درست رک → دکمه‌ی شروع تست (۵ ثانیه).

## Propهای مهم
ترمینال (`T_F3_Terminal.png`)، جدول کد (`T_F3_CodeChart.png`)، رک ۴ شکاف (ناوبری/مخابرات/حرارتی/توزیع برق؛ شکاف ۳ در شروع خالی)، قفسه‌ی ۴ قطعه‌ی یدکی، میز کار بزرگ، دیوار ابزار.

## Emptyهای تعامل
| Empty | ue_class | Objective | UE (cm) |
|---|---|---|---|
| `INT_Elev_Button_F3` | BP_ElevatorButton |  | -767, -85, 1330 |
| `INT_Elev_Door_F3` | BP_ElevatorDoor |  | -775, -230, 1310 |
| `INT_F3_Bench` | None (decor) |  | 250, -900, 1295 |
| `INT_F3_CodeChart` | None (read only) |  | 420, -35, 1390 |
| `INT_F3_DiagButton` | BP_DiagButton | M3_RunDiag | 185, -70, 1305 |
| `INT_F3_RackSlot_1` | BP_RackSocket | M3_InstallSpare | 1088, -554, 1330 |
| `INT_F3_RackSlot_2` | BP_RackSocket | M3_InstallSpare | 1088, -652, 1330 |
| `INT_F3_RackSlot_3` | BP_RackSocket | M3_InstallSpare | 1088, -748, 1330 |
| `INT_F3_RackSlot_4` | BP_RackSocket | M3_InstallSpare | 1088, -846, 1330 |
| `INT_F3_Spare_01` | BP_SparePart | M3_PickSpare | 331, -1523, 1282 |
| `INT_F3_Spare_02` | BP_SparePart | M3_PickSpare | 388, -1523, 1282 |
| `INT_F3_Spare_03` | BP_SparePart | M3_PickSpare | 445, -1523, 1282 |
| `INT_F3_Spare_04` | BP_SparePart | M3_PickSpare | 502, -1523, 1282 |
| `INT_F3_Terminal` | BP_DiagTerminal | M3_ReadFault | 100, -44, 1390 |

## Emptyهای متن (فارسی)
- `TXT_Dir_F3`: «به سمت ترمینال عیب‌یابی»
- `TXT_Elev_Btn1_F3`: «۱»
- `TXT_Elev_Btn2_F3`: «۲»
- `TXT_Elev_Btn3_F3`: «۳»
- `TXT_Elev_Btn4_F3`: «۴»
- `TXT_Elev_Btn5_F3`: «۵»
- `TXT_Elev_Display_F3`: «طبقه فعلی: ۱»
- `TXT_Elev_Side_F3`: «آسانسور — طبقه ۳»
- `TXT_Elev_SignNum_F3`: «۳»
- `TXT_Elev_Sign_F3`: «آسانسور»
- `TXT_Elev_Title_F3`: «فراخوانی»
- `TXT_F3_Chair_01`: «صندلی اپراتور»
- `TXT_F3_Chair_02`: «صندلی اپراتور»
- `TXT_F3_DiagButton`: «شروع تست»
- `TXT_F3_Slot1`: «شکاف ۱ — ناوبری»
- `TXT_F3_Slot2`: «شکاف ۲ — مخابرات»
- `TXT_F3_Slot3`: «شکاف ۳ — حرارتی»
- `TXT_F3_Slot4`: «شکاف ۴ — توزیع برق»
- `TXT_F3_Spare01`: «ماژول توزیع برق»
- `TXT_F3_Spare02`: «ماژول ناوبری»
- `TXT_F3_Spare03`: «ماژول حرارتی»
- `TXT_F3_Spare04`: «ماژول مخابرات»
- `TXT_F3_bench`: «میز کار»
- `TXT_F3_chart`: «جدول کد خطا»
- `TXT_F3_console`: «کنسول کنترل اصلی»
- `TXT_F3_esd`: «منطقه‌ی حساس به الکتریسیته ساکن»
- `TXT_F3_rack`: «رک ماژول‌های پرواز»
- `TXT_F3_spares`: «قطعات یدکی»
- `TXT_F3_terminal`: «ترمینال عیب‌یابی»
- `TXT_F3_title`: «طبقه ۳ — کارگاه تعمیر»
- `TXT_F3_tools`: «ابزار»
- `TXT_F3_warn`: «فقط کارکنان مجاز»
- `TXT_Room_F3`: «کارگاه تعمیر»

## نکات برای UE
- کد پیش‌فرض E-31 → حرارتی → شکاف ۳. در UE کد تصادفی از جدول انتخاب شود و شکاف متناظر خالی شود.
- متن‌ها: UMG Widget Component، فونت Vazirmatn.
- نور اتاق در UE (در Blender فقط مش چراغ‌ها).
