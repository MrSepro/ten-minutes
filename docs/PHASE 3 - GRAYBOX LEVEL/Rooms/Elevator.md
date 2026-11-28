# آسانسور

- **جای:** شفت ۴×۴ m در گوشه‌ی جنوب‌غربی (x −11.7..−7.7، y 0.3..4.3)، از z −0.7 (پیت) تا 29.7.
- **کابین:** ۳.۵×۳.۵×۲.۵ m، در F1 پارک.
- **درب هر طبقه:** دو لنگه‌ی کشویی، کل ۱.۸×۲.۲ m، شیشه‌ی وسط ۳۰×۱۰۰ cm، چراغ قرمز/سبز بالا، تابلو «آسانسور» + شماره‌ی طبقه، پنل فراخوانی ۵ دکمه.
- **قفل:** دکمه‌ی طبقه‌ی N فقط وقتی ماموریت N−1 Complete باشد.
- **کار باز (کاربر در UE):** زمین ویرایش‌شده‌ی fix21 روی پیت را پوشانده.

## Emptyها
| Empty | ue_class | UE (cm) |
|---|---|---|
| `INT_Elev_Button_F1` | BP_ElevatorButton | -767, -85, 130 |
| `INT_Elev_Button_F2` | BP_ElevatorButton | -767, -85, 730 |
| `INT_Elev_Button_F3` | BP_ElevatorButton | -767, -85, 1330 |
| `INT_Elev_Button_F4` | BP_ElevatorButton | -767, -85, 1930 |
| `INT_Elev_Button_F5` | BP_ElevatorButton | -767, -85, 2530 |
| `INT_Elev_Cabin` | BP_Elevator | -970, -230, 0 |
| `INT_Elev_Door_F1` | BP_ElevatorDoor | -775, -230, 110 |
| `INT_Elev_Door_F2` | BP_ElevatorDoor | -775, -230, 710 |
| `INT_Elev_Door_F3` | BP_ElevatorDoor | -775, -230, 1310 |
| `INT_Elev_Door_F4` | BP_ElevatorDoor | -775, -230, 1910 |
| `INT_Elev_Door_F5` | BP_ElevatorDoor | -775, -230, 2510 |
| `INT_Elev_Panel_Inside` | BP_ElevatorButton | -803, -105, 130 |

متن‌ها: `TXT_Elev_*` (دکمه‌ها ۱..۵، «فراخوانی»، «طبقه فعلی: N»، «آسانسور — طبقه N»، «آسانسور» + شماره).

## نکات برای UE
- `INT_Elev_Cabin.props.attach_children`: مش‌هایی که باید به کابین attach شوند.
- `INT_Elev_Door_F*.props.leaves`: نام دو لنگه؛ `slide_m` = 0.9.
- زمان حرکت ۵ ثانیه برای هر طبقه (Timeline).
