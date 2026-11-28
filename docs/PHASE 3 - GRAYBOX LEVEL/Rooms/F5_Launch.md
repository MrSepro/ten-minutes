# F5 — Launch

- **رنگ zone:** قرمز #E63333
- **هدف اتاق:** پرتاب راکت.
- **معما:** آرم → شمارش از T-30 → احتراق در T-3 → تراست بالا می‌رود → رهاسازی وقتی تراست > ۹۵٪. زودتر = توقف، دیرتر = بسته شدن پنجره. لغو اضطراری اختیاری.

## Propهای مهم
سکوی ۲×۲×۰.۳ m با ۳ دکمه‌ی Ø25 cm (آرم سفید، احتراق و رهاسازی قرمز)، صندلی فرمانده رو به راکت، ۳ مانیتور روی هم (`T_F5_Monitor1-3`)، تابلوی شمارش معکوس (`T_F5_Countdown.png`)، تابلوی وضعیت پرتاب (`T_F5_Status.png`)، چک‌لیست ایمنی (`T_F5_Checklist.png`)، نمایشگر تراست.

## Emptyهای تعامل
| Empty | ue_class | Objective | UE (cm) |
|---|---|---|---|
| `INT_Elev_Button_F5` | BP_ElevatorButton |  | -767, -85, 2530 |
| `INT_Elev_Door_F5` | BP_ElevatorDoor |  | -775, -230, 2510 |
| `INT_F5_Button_ARM` | BP_LaunchButton | M5_ArmKey | 200, -842, 2541 |
| `INT_F5_Button_IGNITION` | BP_LaunchButton | M5_Ignite | 150, -842, 2541 |
| `INT_F5_Button_RELEASE` | BP_LaunchButton | M5_Release | 100, -842, 2541 |
| `INT_F5_CancelButton` | BP_AbortButton |  | 82, -814, 2535 |
| `INT_F5_CountdownDisplay` | BP_CountdownDisplay |  | -480, -1516, 2760 |
| `INT_F5_StatusBoard` | BP_StatusBoard |  | -1164, -1250, 2640 |
| `INT_F5_ThrustDisplay` | BP_ThrustDisplay |  | 1164, -1150, 2640 |

## Emptyهای متن (فارسی)
- `TXT_Dir_F5`: «به سمت سکوی فرمان»
- `TXT_Elev_Btn1_F5`: «۱»
- `TXT_Elev_Btn2_F5`: «۲»
- `TXT_Elev_Btn3_F5`: «۳»
- `TXT_Elev_Btn4_F5`: «۴»
- `TXT_Elev_Btn5_F5`: «۵»
- `TXT_Elev_Display_F5`: «طبقه فعلی: ۱»
- `TXT_Elev_Side_F5`: «آسانسور — طبقه ۵»
- `TXT_Elev_SignNum_F5`: «۵»
- `TXT_Elev_Sign_F5`: «آسانسور»
- `TXT_Elev_Title_F5`: «فراخوانی»
- `TXT_F5_Btn_ARM`: «آرم»
- `TXT_F5_Btn_IGNITION`: «احتراق»
- `TXT_F5_Btn_RELEASE`: «رهاسازی»
- `TXT_F5_Commander_01`: «صندلی فرمانده»
- `TXT_F5_Commander_02`: «صندلی فرمانده»
- `TXT_F5_abort`: «لغو اضطراری»
- `TXT_F5_checklist`: «چک‌لیست ایمنی»
- `TXT_F5_countdown`: «شمارش معکوس»
- `TXT_F5_extinguisher`: «کپسول آتش‌نشانی»
- `TXT_F5_monitors`: «پایش پرتاب»
- `TXT_F5_pedestal`: «سکوی فرمان»
- `TXT_F5_status`: «وضعیت پرتاب»
- `TXT_F5_thrust`: «تراست موتور»
- `TXT_F5_title`: «طبقه ۵ — کنترل پرتاب»
- `TXT_F5_warn`: «فقط کارکنان مجاز»
- `TXT_F5_warn2`: «منطقه‌ی پرتاب — دقت کنید»
- `TXT_Room_F5`: «اتاق کنترل پرتاب»

## نکات برای UE
- پرتاب: Timeline/Level Sequence روی `ROCKET_Root` (۱۵ قطعه‌ی راکت فرزند آن‌اند). از صندلی فرمانده دید مستقیم به بدنه‌ی راکت تأیید شده.
- متن‌ها: UMG Widget Component، فونت Vazirmatn.
- نور اتاق در UE (در Blender فقط مش چراغ‌ها).
