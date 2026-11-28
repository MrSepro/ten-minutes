# راهنمای Emptyها

همه در `UE_Export/empties.json`. هر رکورد:
```json
{"name": "INT_F5_Button_ARM", "type": "Interaction", "floor": "F5", "ue_class": "BP_LaunchButton",
  "blender_m": [2.0, 8.42, 25.41], "ue_cm": [200.0, -842.0, 2541.0],
  "ue_rotation": {"pitch": 90, "yaw": 0, "roll": 0}, "props": {"mission": "M5_Launch", "objective": "M5_ArmKey", ...}}
```
- `ue_rotation`: جهت «رو به» (محور X اکتور UE به سمت `facing`).
- `props`: اطلاعات خاص هر نوع (مش مرتبط، objective، دکمه‌ها، LEDها، متن).

## انواع
| نوع | تعداد | در UE |
|---|---|---|
| Interaction (`INT_*`) | 68 | Spawn از کلاس `ue_class` در `ue_cm` |
| Text (`TXT_*`) | 163 | Widget Component با UMG TextBlock، فونت **Vazirmatn**، متن از `props.text`، اندازه از `box_w_m`/`box_h_m` |
| Gameplay | 6 | `PlayerStart` و ۵ `MissionArea_F*` |

### متن فارسی
- `props.text` = متن منطقی (برای UMG — شکل‌دهی و RTL را خود UMG انجام می‌دهد).
- `props.text_shaped` = متن از قبل شکل‌داده‌شده (فقط اگر مجبور به `TextRenderComponent` شدید؛ آن کامپوننت فارسی را شکل نمی‌دهد).
- `props.color`، `props.box_w_m`، `props.box_h_m` = رنگ و قاب متن.

## Interaction بر اساس کلاس
| ue_class | تعداد |
|---|---|
| BP_AbortButton | 1 |
| BP_Breaker | 6 |
| BP_ConsoleStation | 3 |
| BP_CountdownDisplay | 1 |
| BP_DiagButton | 1 |
| BP_DiagTerminal | 1 |
| BP_DocsShelf | 1 |
| BP_Elevator | 1 |
| BP_ElevatorButton | 6 |
| BP_ElevatorDoor | 5 |
| BP_EmergencyExit | 2 |
| BP_FinalApprove | 1 |
| BP_FuelValve | 5 |
| BP_HandValve | 3 |
| BP_HazmatCabinet | 1 |
| BP_LaunchButton | 3 |
| BP_LoadProgress | 1 |
| BP_LoadTable | 1 |
| BP_MainSwitch | 1 |
| BP_PhaseGauge | 3 |
| BP_PickupWrench | 1 |
| BP_PressureDisplay | 1 |
| BP_RackSocket | 4 |
| BP_SensorBypass | 3 |
| BP_SparePart | 4 |
| BP_StatusBoard | 2 |
| BP_ThrustDisplay | 1 |
| None (decor) | 1 |
| None (read only) | 1 |
| None (sit optional) | 3 |

## نمونه‌ی اسکریپت Spawn (Python در UE)
```python
import unreal, json
data = json.load(open(r"<project>/../UE_Export/empties.json", encoding="utf-8"))
for e in data["empties"]:
    if e["type"] != "Interaction":
        continue
    cls = unreal.load_class(None, "/Game/LaunchFacility/Blueprints/%s/%s.%s_C" % (e["floor"], e["ue_class"], e["ue_class"]))
    if not cls:
        continue
    loc = unreal.Vector(*e["ue_cm"]); r = e["ue_rotation"]
    a = unreal.EditorLevelLibrary.spawn_actor_from_class(cls, loc, unreal.Rotator(r["roll"], r["pitch"], r["yaw"]))
    a.set_actor_label(e["name"])
```
