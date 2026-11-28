# F4 — Control

- **رنگ zone:** سبز #33BF59
- **هدف اتاق:** تأیید ۳ زیرسامانه.
- **معما:** هر کنسول ۳ حسگر افزونه دارد، یکی ناهمخوان است؛ رأی ۲ از ۳: کنار گذاشتن حسگر خراب → تأیید کنسول؛ بعد از ۳ کنسول → تأیید نهایی.

## Propهای مهم
۳ کنسول (هر کدام ۳ مانیتور: وسط `T_F4_Console#.png`، کناری `T_F4_Trend.png`)، ۳ کلید کنارگذاری + LED در هر کنسول، پدستال تأیید نهایی، میز جلسه، تابلوی وضعیت سیستم (`T_F4_Status.png`)، قفسه‌ی مستندات.

## Emptyهای تعامل
| Empty | ue_class | Objective | UE (cm) |
|---|---|---|---|
| `INT_Elev_Button_F4` | BP_ElevatorButton |  | -767, -85, 1930 |
| `INT_Elev_Door_F4` | BP_ElevatorDoor |  | -775, -230, 1910 |
| `INT_F4_ApproveButton` | BP_FinalApprove | M4_ConfirmGo | 960, -75, 1925 |
| `INT_F4_Chair_01` | None (sit optional) |  | -300, -201, 1850 |
| `INT_F4_Chair_02` | None (sit optional) |  | 150, -201, 1850 |
| `INT_F4_Chair_03` | None (sit optional) |  | 600, -201, 1850 |
| `INT_F4_Console_01` | BP_ConsoleStation | M4_BypassPower | -300, -56, 1950 |
| `INT_F4_Console_02` | BP_ConsoleStation | M4_BypassPropellant | 150, -56, 1950 |
| `INT_F4_Console_03` | BP_ConsoleStation | M4_BypassFlight | 600, -56, 1950 |
| `INT_F4_DocsShelf` | BP_DocsShelf |  | 1119, -720, 1930 |
| `INT_F4_Sensor_A` | BP_SensorBypass |  | 90, -109, 1898 |
| `INT_F4_Sensor_B` | BP_SensorBypass |  | 150, -109, 1898 |
| `INT_F4_Sensor_C` | BP_SensorBypass |  | 210, -109, 1898 |
| `INT_F4_StatusBoard` | BP_StatusBoard |  | -1163, -1300, 2020 |

## Emptyهای متن (فارسی)
- `TXT_Dir_F4`: «به سمت کنسول‌های کنترل»
- `TXT_Elev_Btn1_F4`: «۱»
- `TXT_Elev_Btn2_F4`: «۲»
- `TXT_Elev_Btn3_F4`: «۳»
- `TXT_Elev_Btn4_F4`: «۴»
- `TXT_Elev_Btn5_F4`: «۵»
- `TXT_Elev_Display_F4`: «طبقه فعلی: ۱»
- `TXT_Elev_Side_F4`: «آسانسور — طبقه ۴»
- `TXT_Elev_SignNum_F4`: «۴»
- `TXT_Elev_Sign_F4`: «آسانسور»
- `TXT_Elev_Title_F4`: «فراخوانی»
- `TXT_F4_C1_SensorA`: «حسگر A»
- `TXT_F4_C1_SensorB`: «حسگر B»
- `TXT_F4_C1_SensorC`: «حسگر C»
- `TXT_F4_C2_SensorA`: «حسگر A»
- `TXT_F4_C2_SensorB`: «حسگر B»
- `TXT_F4_C2_SensorC`: «حسگر C»
- `TXT_F4_C3_SensorA`: «حسگر A»
- `TXT_F4_C3_SensorB`: «حسگر B»
- `TXT_F4_C3_SensorC`: «حسگر C»
- `TXT_F4_Chair_01`: «صندلی اپراتور»
- `TXT_F4_Chair_02`: «صندلی اپراتور»
- `TXT_F4_Chair_03`: «صندلی اپراتور»
- `TXT_F4_Confirm1`: «تأیید کنسول ۱»
- `TXT_F4_Confirm2`: «تأیید کنسول ۲»
- `TXT_F4_Confirm3`: «تأیید کنسول ۳»
- `TXT_F4_Console1`: «کنسول ۱ — برق»
- `TXT_F4_Console2`: «کنسول ۲ — سوخت»
- `TXT_F4_Console3`: «کنسول ۳ — پرواز»
- `TXT_F4_Vote1`: «رأی‌گیری»
- `TXT_F4_Vote2`: «رأی‌گیری»
- `TXT_F4_Vote3`: «رأی‌گیری»
- `TXT_F4_approve`: «تأیید نهایی»
- `TXT_F4_conf`: «میز جلسه»
- `TXT_F4_docs`: «مستندات فنی»
- `TXT_F4_extinguisher`: «کپسول آتش‌نشانی»
- `TXT_F4_status`: «وضعیت سیستم»
- `TXT_F4_title`: «طبقه ۴ — کنترل مرکزی»
- `TXT_F4_vote`: «رأی‌گیری»
- `TXT_F4_warn`: «فقط کارکنان مجاز»
- `TXT_Room_F4`: «اتاق کنترل مرکزی»

## نکات برای UE
- نویز حسگرهای سالم ∝ (۱ − کیفیت طبقات قبل) = زنجیره‌ی پیامد.
- متن‌ها: UMG Widget Component، فونت Vazirmatn.
- نور اتاق در UE (در Blender فقط مش چراغ‌ها).
