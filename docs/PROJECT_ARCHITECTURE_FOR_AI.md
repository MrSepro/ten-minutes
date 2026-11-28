# معماری کلی پروژه — Rocket Launch Facility

> سند مرجع برای فهم سریع پروژه توسط انسان یا چت‌بات هوش مصنوعی.
> این سند از روی داکیومنت‌های پروژه (`Documents/`, `.ai/`) و نام/ساختار asset‌ها نوشته شده است؛
> داخل گراف بلوپرینت‌ها بازخوانی نشده و جزئیات node-level عمداً حذف شده است.
>
> نسخه: 2026-11-16 · موتور: Unreal Engine 5.8 · نوع پروژه: Blueprint-only (بدون C++)

---

## 0. خلاصه‌ی یک‌پاراگرافی (برای چت‌بات)

این پروژه یک بازی اول‌شخص ۱۰ دقیقه‌ای در Unreal Engine 5.8 است که کاملاً با Blueprint ساخته شده.
بازیکن نقش یک مهندس سیستم‌ها را دارد و باید در یک ساختمان ۵ طبقه (تأسیسات پرتاب راکت) پنج ماموریت
زنجیره‌ای را انجام دهد تا راکت را سالم پرتاب کند: F1 برق، F2 سوخت، F3 تعمیر، F4 کنترل، F5 پرتاب.
معماری پروژه لایه‌ای است: داده‌ها در DataTable، منطق در Manager/Component، تعامل با دنیا در
`BP_Interactable_Base` و `BP_Interact`، و نمایش در Widget/Blueprint. ارتباط سیستم‌ها event-driven
با Event Dispatcher است، نه Tick و polling. هسته‌ی بازی `BP_PlayerMode` (GameMode) است که سه
Component دارد: `BP_MissionManager`، `BP_ObjectiveManager`، `BP_TimerManager`. یک سیستم آسانسور
طبقات را باز می‌کند، هر طبقه یک پازل مستقل با یک Actor منطق مرکزی دارد، و UI اصلی یک تبلت
(`WB_Tablet`) است که ماموریت/Objective/نقشه/تایمر را نشان می‌دهد.

---

## 1. هویت و هدف بازی

| مورد | مقدار |
|---|---|
| نام پروژه | `FirstPersonMovementTempl` (Rocket Launch Facility) |
| موتور | Unreal Engine 5.8 |
| نوع | First-Person، Puzzle/Exploration، Blueprint-only |
| مدت هدف | حدود ۱۰ دقیقه |
| محیط | تأسیسات پرتاب راکت، ۵ طبقه + آسانسور + محوطه و سکوی پرتاب |
| شخصیت | Systems Specialist / مهندس بازیابی |
| هدف نهایی | انجام ۵ ماموریت و پرتاب موفق راکت قبل از پایان پنجره‌ی زمانی |
| شکست | اتمام تایمر / شکست ماموریت |
| زبان UI | فارسی و RTL (فونت Vazirmatn) |

### قوس ماموریت‌ها
| طبقه | ماموریت | موضوع |
|---|---|---|
| F1 | `M1_Power` | تعادل فازها، بریکرها، روشن‌کردن شبکه‌ی برق |
| F2 | `M2_Fuel` | Purge/Chill، فشار اکسیژن و سوخت، بستن پنل |
| F3 | `M3_Repair` | خواندن خطا، تعویض ماژول، اجرای تست |
| F4 | `M4_Control` | مقایسه‌ی حسگرها، bypass، تأیید نهایی |
| F5 | `M5_Launch` | ARM، چک‌لیست، احتراق، آزادسازی clamp |

---

## 2. معماری لایه‌ای (قانون اصلی پروژه)

از پایین به بالا؛ هر لایه فقط به لایه‌ی پایین‌تر وابسته است.

```
┌──────────────────────────────────────────────────────────────┐
│ 4. Presentation  — دیده/شنیده می‌شود                          │
│    Widgets (WB_*), Materials (M_*/MI_*), Meshes (SM_*),      │
│    Lights, Sounds (SW_*), TextRender, Niagara/VFX            │
└───────────────────────────▲──────────────────────────────────┘
                            │ فقط نمایش
┌───────────────────────────┴──────────────────────────────────┐
│ 3. Interaction  — ارتباط بازیکن با دنیا                      │
│    BP_Interact (Interface) · BP_Interactable_Base            │
│    BP_PuzzleObject · BP_InteractionComponent                 │
└───────────────────────────▲──────────────────────────────────┘
                            │ فراخوانی API
┌───────────────────────────┴──────────────────────────────────┐
│ 2. Logic  — قوانین بازی، بدون شناخت مش/صدا                    │
│    BP_PlayerMode (GameMode)                                  │
│    ├─ BP_MissionManager (Component)                          │
│    ├─ BP_ObjectiveManager (Component)                        │
│    └─ BP_TimerManager (Component)                            │
│    BP_PuzzleLogic (پازل هر طبقه) · BP_Elevator · AC_FloorAccess│
└───────────────────────────▲──────────────────────────────────┘
                            │ خواندن
┌───────────────────────────┴──────────────────────────────────┐
│ 1. Data  — هر چیزی که طراح عوض می‌کند                        │
│    DT_Missions · DT_Objectives · DT_ObjectiveOrder           │
│    DT_InteractBindings · DT_InteractText                     │
│    DT_Power* · DT_Fuel* · DT_Repair* · DT_Control* · DT_Launch*│
│    DT_ElevatorFloors · DT_ElevatorSettings · DT_IntroLines   │
└──────────────────────────────────────────────────────────────┘
```

قوانین:
- لایه‌ی ۴ هیچ قانونی ندارد؛ لایه‌ی ۲ هیچ مش/صدایی نمی‌شناسد.
- داده‌ی بازی هرگز داخل گراف Blueprint hard-code نمی‌شود.
- ارتباط یک‌به‌چند با Event Dispatcher، نه Tick.
- الگوها: Base+Child برای ≥۳ شیء مشابه، Component برای رفتار مستقل، Interface برای ارتباط بدون شناخت کلاس.

---

## 3. هسته‌ی بازی: GameMode و Managerها

### 3.1 ساختار

```
BP_PlayerMode  (GameMode اصلی — GlobalDefaultGameMode)
│
├── BP_MissionManager      (ActorComponent)  ← مدیریت ماموریت‌ها
├── BP_ObjectiveManager    (ActorComponent)  ← مدیریت Objectiveها و ترتیب Step
└── BP_TimerManager        (ActorComponent)  ← تنها منبع زمان بازی
```

مسیرها:
- `/Game/Core/BP_PlayerMode`
- `/Game/Missions/Manager/BP_MissionManager`
- `/Game/Objectives/Manager/BP_ObjectiveManager`
- `/Game/Timer/Manager/BP_TimerManager`

### 3.2 نقش هر Manager

| Manager | نقش | داده‌ی اصلی |
|---|---|---|
| `BP_MissionManager` | چرخه‌ی عمر ماموریت: Add/Unlock/Start/Complete/Fail، AutoUnlock ماموریت بعدی | `DT_Missions` |
| `BP_ObjectiveManager` | افزودن/تکمیل/شکست Objective، فعال‌سازی مرحله‌به‌مرحله با Step | `DT_Objectives`, `DT_ObjectiveOrder` |
| `BP_TimerManager` | تنها ساعت بازی؛ Warning/Timeout/Penalty/Format | `TotalTime` (پیش‌فرض ۶۰۰ ثانیه) |

### 3.3 API سطح بالا (نه جزئیات node)

**MissionManager**
- `AddMission(S_MissionData)`
- `GetMissionByID(ID)` / `GetAllMissions`
- `UnlockMission(ID)` / `StartMission(ID)` / `CompleteMission(ID)` / `FailMission(ID)`
- `CheckMissionProgress(ID)` / `AutoUnlockNextMission(ID)`
- Dispatcherها: `OnMissionStarted` · `OnMissionCompleted` · `OnMissionFailed` · `OnMissionUnlocked`

**ObjectiveManager**
- `AddObjective(S_ObjectiveData)`
- `GetObjectiveByID(ID)` / `GetAllObjectives`
- `UpdateObjectiveProgress(ID, Delta)` / `CompleteObjective(Success?, ID)` / `FailObjective(ID)`
- `ClearAllObjectives`
- کمکی‌ها: `GetObjectiveStep(ID)` · `ComputeMinPendingStep(MissionID)`
- Dispatcher: `OnObjectiveChanged(ObjectiveID, NewState)`

**TimerManager**
- `StartTimer` / `PauseTimer` / `ResumeTimer` / `ResetTimer`
- `UpdateTimer(Delta)` (از Tick خود PlayerMode)
- `EvaluateTimer()` — تنها نقطه‌ی تصمیم Warning/Timeout
- `ApplyPenalty(Seconds)` / `GetRemainingTime()` / `FormatTime()`
- Dispatcherها: `OnTimerTick` · `OnTimerWarning` · `OnTimerTimeout`

### 3.4 جریان BeginPlay

```
BP_PlayerMode.BeginPlay
 ├─ StartTimer
 ├─ Bind: MissionManager.OnMissionStarted/Completed/Failed
 ├─ Bind: TimerManager.OnTimerTimeout
 ├─ LoadMissionData()        ← همه‌ی ردیف‌های DT_Missions
 ├─ StartMission(M1_Power)
 └─ InitDebugInput()         ← فقط در Editor/Dev
```

### 3.5 جریان حلقه‌ی اصلی بازی

```
StartMission(ID)
   └─ OnMissionStarted(ID)
        └─ PlayerMode.LoadMissionObjectives(ID)
             └─ ObjectiveManager.AddObjective(...) برای ردیف‌های همان ماموریت

بازیکن با شیء تعاملی کار می‌کند
   └─ ObjectiveManager.CompleteObjective(ID)
        ├─ OnObjectiveChanged(ID, Completed)
        └─ فعال‌سازی Objectiveهای Step بعدی

MissionManager.HandleObjectiveChanged
   └─ CheckMissionProgress(CurrentMissionID)
        ├─ همه Completed → CompleteMission(ID)
        │     └─ OnMissionCompleted(ID)
        │          ├─ PlayerMode.AutoUnlockNextMission(ID)
        │          │     └─ Unlock + Start ماموریت بعدی
        │          ├─ Tablet.Refresh
        │          └─ AC_FloorAccess (باز شدن طبقه)
        └─ هر Failed → FailMission(ID)

TimerManager.OnTimerTimeout
   └─ PlayerMode.FailMission(CurrentMissionID)

بعد از M5 و خالی شدن CurrentMissionID
   └─ CheckWin() → LaunchRocket() → GameOver(Win)
```

### 3.6 جدول Event Dispatcherها

| منبع | Event | مصرف‌کننده |
|---|---|---|
| MissionManager | `OnMissionStarted` | PlayerMode, Tablet |
| MissionManager | `OnMissionCompleted` | PlayerMode, Tablet, AC_FloorAccess, BP_PowerLights |
| MissionManager | `OnMissionFailed` | PlayerMode, Tablet |
| MissionManager | `OnMissionUnlocked` | Tablet |
| ObjectiveManager | `OnObjectiveChanged` | MissionManager |
| TimerManager | `OnTimerTick` | Tablet |
| TimerManager | `OnTimerTimeout` | PlayerMode |
| Elevator | `OnMoveStarted` / `OnArrived` | WBP_ElevatorDisplay |

---

## 4. داده‌ها (DataTables و Structها)

### 4.1 ماموریت و Objective
| Asset | مسیر | نقش |
|---|---|---|
| `DT_Missions` | `/Game/Missions/Data` | ۵ ردیف M1..M5، State، ObjectiveIDs، RequiredMissionID، TimeLimit |
| `DT_Objectives` | `/Game/Objectives/Data` | همه‌ی Objectiveها با OwningMissionID، Type، State، Progress |
| `DT_ObjectiveOrder` | `/Game/Objectives/Data` | Step هر Objective؛ Step مساوی = موازی |
| `E_MissionState` | `/Game/Missions/Data` | Locked/Available/Active/Completed/Failed |
| `E_ObjectiveState` | `/Game/Objectives/Data` | Inactive/Active/Completed/Failed |
| `E_ObjectiveType` | `/Game/Objectives/Data` | نوع Objective |
| `S_MissionData` | `/Game/Missions/Data` | ساختار ماموریت |
| `S_ObjectiveData` | `/Game/Objectives/Data` | ساختار Objective |
| `S_ObjectiveOrder` | `/Game/Objectives/Data` | فقط Step |

### 4.2 تعامل
| Asset | مسیر | نقش |
|---|---|---|
| `BP_Interact` | `/Game/Interaction/Interface` | Interface تعامل |
| `S_InteractBinding` | `/Game/Interaction/Data` | اتصال نام شیء → ObjectiveID/PromptKey/SoundKey/OneShot |
| `DT_InteractBindings` | `/Game/Interaction/Data` | جدول اتصال اشیای تعاملی |
| `S_InteractText` | `/Game/Interaction/Data` | Prompt/Done |
| `DT_InteractText` | `/Game/Interaction/Data` | متن‌های فارسی |

### 4.3 پازل‌ها (هر طبقه DataTable جدا)
| طبقه | DataTableها |
|---|---|
| F1 Power | `DT_PowerBreakers`, `DT_PowerPhases`, `DT_PowerSettings` |
| F2 Fuel | `DT_FuelNum`, `DT_FuelText`, `DT_FuelSteps`, `DT_FuelSettings` |
| F3 Repair | `DT_RepairParts`, `DT_RepairSettings` |
| F4 Control | `DT_ControlConsoles`, `DT_ControlSensors`, `DT_ControlSettings` |
| F5 Launch | `DT_LaunchSettings` |

### 4.4 آسانسور و UI
| Asset | مسیر | نقش |
|---|---|---|
| `DT_ElevatorFloors` | `/Game/Elevator/Data` | طبقه، ماموریت لازم، ارتفاع، پیام قفل |
| `DT_ElevatorSettings` | `/Game/Elevator/Data` | سرعت، درها، صف، صداها |
| `DT_IntroLines` | `/Game/UI/Intro` | خطوط اینترو |
| `E_NotificationType` | `/Game/UI/Notifications` | نوع اعلان |
| `E_FinalResult` | `/Game/UI/Menus` | Win/Lose/Timeout |

---

## 5. سیستم تعامل (Interaction)

### 5.1 مسیر اجرا

```
BP_Player.Tick
 └─ BP_InteractionComponent.UpdateInteractionTrace
      ├─ trace 200cm از دوربین روی کانال CAMERA (TraceTypeQuery2)
      ├─ Actor باید BP_Interact را implement کرده باشد
      ├─ highlight (پست‌پروسه) — تگ NoHighlight آن را رد می‌کند
      ├─ Can_Interact?() → bool
      └─ Interact_Prompt() → (ShowPrompt, Name)
           └─ WP_Interaction نام را با DT_InteractText به فارسی تبدیل می‌کند

کلید E (IA_Interact)
 └─ TryInteract → Interact(Player)
```

### 5.2 Interface `BP_Interact`
- `Can_Interact?() -> bool`
- `Interact(Player: Actor)`
- `Interact_Prompt() -> (ShowPrompt: bool, Name: Name)`

نکته: Prompt یک `Name` است نه متن؛ متن از DataTable می‌آید.

### 5.3 `BP_Interactable_Base`
- والد همه‌ی اشیای تعاملی تأسیسات (F1..F5 + آسانسور).
- یک‌بار `BP_Interact` را implement می‌کند.
- `BindingKey` = نام actor بدون پیشوند `INT_`.
- از `DT_InteractBindings` و `DT_InteractText` می‌خواند.
- دو حالت:
  - `ObjectiveID == None` → فقط بازخورد/اطلاعات، تکرارپذیر.
  - `ObjectiveID != None` → اگر Step مجاز باشد Objective را Complete می‌کند؛ یک‌بارمصرف.
- فرزندان فقط تفاوت خود را override می‌کنند.

### 5.4 `BP_PuzzleObject`
- فرزند `BP_Interactable_Base`.
- `DoInteract` را override می‌کند: `BindingKey` را به `BP_PuzzleLogic` همان طبقه می‌فرستد.
- مسیر مستقیم CompleteObjective را دور می‌زند.

---

## 6. سیستم پازل (F1..F5)

### 6.1 قرارداد مشترک

```
BP_PuzzleLogic  (Actor — یک نمونه در هر طبقه: LOGIC_F1..F5)
├─ Floor
├─ MissionID
├─ NoticeTitle
├─ LastMessage
├─ CompletedObjectives
├─ Press(Key) -> int        ← توسط فرزند override می‌شود
├─ IsObjectiveActive(ID)
├─ CompleteOnce(ID)
└─ ApplyPenaltySeconds(S)

BP_PuzzleObject  (فرزند BP_Interactable_Base)
└─ DoInteract → پیدا کردن BP_PuzzleLogic هم‌طبقه → Press(BindingKey)
                → نمایش ShowSuccess/Error/Info
```

کد بازگشتی `Press`:
`0` مرحله درست · `1` حل شد · `2` ترتیب اشتباه (+جریمه) · `3` اشتباه + reset · `4` هنوز زود است · `5` اطلاع.

قانون افزودن پازل جدید:
1. Child از `BP_PuzzleLogic`
2. DataTableهای مربوطه
3. Reparent کردن اشیا به `BP_PuzzleObject`
4. ست‌کردن `Floor` روی همه‌ی instanceهای level
5. ذخیره‌ی map

### 6.2 پازل‌های هر طبقه

| طبقه | Logic Actor | قانون کلی | اشیای تعاملی |
|---|---|---|---|
| F1 Power | `BP_PowerPuzzle` | ۶ بریکر → فاز A/B/C؛ هر فاز ≤ سقف بار؛ سپس MainSwitch | `BP_LoadTable`, `BP_Breaker`, `BP_PhaseGauge`, `BP_MainSwitch` |
| F2 Fuel | `BP_FuelPuzzle` | Purge → Chill → تعادل دو خط Ox/Fuel با پمپ و شیر دستی → Vent | `BP_FuelValve`, `BP_HandValve`, `BP_PressureDisplay`, `BP_LoadProgress` |
| F3 Repair | `BP_RepairPuzzle` | خواندن خطا → قطعه‌ی درست → اسلات درست → تست ۵ ثانیه | `BP_DiagTerminal`, `BP_SparePart`, `BP_RackSocket`, `BP_DiagButton` |
| F4 Control | `BP_ControlPuzzle` | هر کنسول ۳ خوانش دارد؛ حسگر ناهمخوان را bypass کن؛ ۳ کنسول → Approve | `BP_ConsoleStation`, `BP_SensorBypass`, `BP_FinalApprove`, `BP_DocsShelf`, `BP_StatusBoard_F4` |
| F5 Launch | `BP_LaunchPuzzle` | ARM → ۴ لامپ چک‌لیست → احتراق در پنجره‌ی زمانی → thrust ≥ 95 → Release | `BP_LaunchButton`, `BP_AbortButton`, `BP_StatusBoard_F5`, `BP_CountdownDisplay`, `BP_ThrustDisplay` |

### 6.3 لایه‌ی نمایش پازل (Presentation)
هر طبقه یک Actor افکت/نمایش دارد که فقط وضعیت `BP_PuzzleLogic` را می‌خواند و نمایش می‌دهد:

| Actor | نقش |
|---|---|
| `BP_PowerLights` | روشن/خاموش کردن نورها و لامپ‌ها بعد از M1 |
| `BP_PhaseNeedle` / `BP_SwitchLever` | عقربه‌ی فاز و اهرم اصلی |
| `BP_PressureFill` / `BP_HandWheel` | نمایش فشار و چرخش شیر |
| `BP_RepairFx` / `BP_TermScreen` | انیمیشن ماژول و صفحه‌ی ترمینال |
| `BP_ControlFx` | خوانش زنده‌ی کنسول‌ها، لامپ رأی، LED وضعیت، درپوش Approve |
| `BP_LaunchFx` | شمارش معکوس، نوار thrust، لامپ‌ها و LEDها |

---

## 7. سیستم آسانسور

```
BP_Elevator  (کابین — INT_Elev_Cabin)
├─ AC_FloorAccess (ActorComponent)
│    ├─ IsFloorUnlocked(Floor)
│    ├─ GetLockedMessage(Floor)
│    ├─ IsPowerOn()          ← M1_Power کامل شده؟
│    ├─ RefreshAll()
│    └─ OnFloorUnlocked(Floor)
├─ RequestFloor(Floor) -> 0 started / 1 here / 2 locked / 3 queue full
├─ GetCurrentFloor()
├─ MoveToFloor()  (latent)
├─ SetDoors(Floor, Open)
└─ Dispatcherها: OnMoveStarted / OnArrived

BP_ElevatorButton  (فرزند BP_Interactable_Base)
└─ HandleCall(Player) → RequestFloor + پیام فارسی

BP_ElevatorDoor  (فرزند BP_Interactable_Base)
└─ SlideDoor(Open) — دو لنگه

WBP_ElevatorDisplay  (روی WidgetComponent «Screen» کابین)
└─ UpdateDisplay(Current, Target, Moving)
```

قوانین:
- بدون برق (`M1_Power` ناتمام) درها باز نمی‌شوند.
- آسانسور فقط به طبقات بالاتر می‌رود.
- هر طبقه فقط بعد از تکمیل ماموریت قبلی باز می‌شود.
- صف تا ۳ درخواست.
- بازیکن سوار کابین می‌شود (movement base)، نه teleport.

---

## 8. رابط کاربری (UI / Widgets)

### 8.1 درخت کلی

```
/Game/UI/
├── HUD/
│   └── WB_PlayerHud
├── Menus/
│   ├── WB_MainMenu          (منوی اصلی — صحنه‌ی شب سه‌بعدی)
│   ├── WB_PauseMenu
│   ├── WB_FinalResult
│   └── E_FinalResult
├── Settings/
│   ├── WB_Settings
│   ├── WP_Settings_Controls
│   ├── WP_Settings_Graphics
│   └── WP_Settings_Sound
├── Notifications/
│   ├── WB_Notification
│   ├── WB_NotificationContainer
│   └── E_NotificationType
├── Intro/
│   ├── WB_Intro
│   ├── DT_IntroLines
│   └── S_IntroLine
├── Tablet/
│   └── Widgets/
│       ├── Tablet/WB_Tablet
│       ├── Mission/WB_MissionItem
│       ├── Objective/WB_ObjectiveItem
│       └── Map/WBP_MapDisplay + WBP_MapMarker
└── Widgets/
    ├── WB_InteractDot
    ├── WP_Interaction
    ├── WB_Note / WB_Note_FPM
    ├── WB_LoadBoard / BP_LoadBoard
    ├── WB_LiveScreen / BP_LiveScreen
    ├── WB_FuelMonitor
    └── WBP_Manitor
```

### 8.2 نقش‌ها

| Widget | نقش |
|---|---|
| `WB_MainMenu` | شروع بازی، تنظیمات، خروج؛ پس‌زمینه صحنه‌ی سه‌بعدی |
| `WB_PauseMenu` | توقف، تنظیمات، بازگشت به منو |
| `WB_FinalResult` | Win/Lose/Timeout + آمار + Restart/Menu |
| `WB_Settings` + `WP_Settings_*` | کنترل/صدا/گرافیک |
| `WB_Tablet` | UI اصلی بازی: ماموریت فعال، لیست ماموریت‌ها، Objectiveها، نقشه، تایمر |
| `WB_MissionItem` | یک ردیف ماموریت در تبلت |
| `WB_ObjectiveItem` | یک ردیف Objective |
| `WBP_MapDisplay` / `WBP_MapMarker` | نقشه و مارکر |
| `WB_Notification` / `Container` | اعلان‌های کوتاه |
| `WB_Intro` | متن اینترو قبل از ورود به بازی |
| `WB_PlayerHud` | HUD بازیکن |
| `WP_Interaction` | پرامپت تعامل |
| `WB_InteractDot` | نقطه‌ی تعامل |

### 8.3 جریان صفحه‌ها

```
L_MainMenu (GameMode: BP_GameMode_Menu)
   │ BTN_Start
   ▼
WB_Intro  →  L_LaunchFacility (GameMode: BP_PlayerMode)
   │
   ├─ Pause → WB_PauseMenu → «منوی اصلی» → L_MainMenu
   ├─ Win/Lose/Timeout → WB_FinalResult → Restart / MainMenu
   └─ داخل بازی: Tab → WB_Tablet
```

---

## 9. بازیکن و ورودی

| Asset | مسیر | نقش |
|---|---|---|
| `BP_Player` | `/Game/Core/Player` | Pawn اول‌شخص، دوربین، فلش‌لایت، HUD، تبلت، پیام‌ها |
| `BP_PlayerController` | `/Game/Core/Player` | کنترلر، CheatClass |
| `BP_CheatManager` | `/Game/Core/Player` | دستورات Dev: `CompleteMission`, `SkipToMission` |
| `ABP_Player` | `/Game/Core/Player` | Anim Blueprint |
| `IMC_Default` | `/Game/Input` | Input Mapping Context |
| `IA_*` | `/Game/Input/Actions` | Move, Look, Jump, Sprint, Crouch, Zoom, Interact, Inspect, Flashlight, Tablet, Pause |

APIهای مهم `BP_Player`:
`ShowInfo` · `ShowWarning` · `ShowError` · `ShowSuccess` · `ShowNotification` ·
`ShowFinalResult` · `ResetAllGameData` · `OpenTablet` · `CloseTablet`.

---

## 10. جریان نقشه‌ها و GameInstance

| Asset | نقش |
|---|---|
| `L_MainMenu` | GameDefaultMap / EditorStartupMap — منوی سه‌بعدی شب |
| `L_LaunchFacility` | نقشه‌ی اصلی بازی |
| `L_Default_DevMap_FPM` | نقشه‌ی Dev قدیمی (هنگار) |
| `BP_GameMode_Menu` | GameMode منو + حرکت آرام دوربین |
| `BP_GameInstance` | نگه‌داری فلگ `bPlayIntro` بین نقشه‌ها |

جریان:
`L_MainMenu` → اینترو → `L_LaunchFacility` → پایان → `L_MainMenu` یا Restart.

---

## 11. پرتاب راکت

```
BP_PlayerMode.LaunchRocket
 ├─ TimerManager.PauseTimer
 ├─ پیدا کردن BP_LaunchSequence (روی ROCKET_Root)
 ├─ StartLaunch: شعله، لرزش، بلند شدن، صدا
 └─ Delay → GameOver(Win)

BP_LaunchSequence
 ├─ Flame / Core (Cone + متریال)
 ├─ Glow (PointLight)
 └─ Snd (SW_RocketLaunch)
```

نکته: `ROCKET_Root` یک TargetPoint با تگ `ROCKET_Root` است و ۱۵ مش راکت به آن attach هستند.

---

## 12. صدا و VFX

- کتابخانه‌ی منبع خارج از UE: `Desktop\Game Audio` با نام‌گذاری `MUS_/UI_/ENV_/ELV_/MSN_`.
- ساختار UE: `/Game/Audio/Master_SoundMix` + `/Game/Audio/Music/SC_Music`.
- صداهای موجود: قدم‌ها، در، فلش‌لایت، pickup، `SW_RocketLaunch`.
- صداهای تأسیسات هنوز کامل import نشده‌اند.
- VFX: Niagara فعال است؛ افکت‌های پازل بیشتر Blueprint + Mesh/Material هستند.

---

## 13. ساختار پوشه‌ها و قرارداد نام‌گذاری

### 13.1 پوشه‌های اصلی `Content`

```
Content/
├── Core/            GameMode, Player, GameInstance, PowerLights
├── Missions/        Data + Manager
├── Objectives/      Data + Manager
├── Timer/           Manager
├── Interaction/     Interface, Component, Base, Data, Notes
├── Elevator/        Blueprints, Data, UI, Mesh
├── Puzzles/         Base, Data, F1..F5, Fuel/Power/Timer (legacy)
├── UI/              HUD, Menus, Settings, Notifications, Intro, Tablet, Widgets, Fonts
├── Rocket/          BP_LaunchSequence + Mesh
├── Props/           Doors, Items, Tablet
├── Input/           IMC + IA
├── Maps/            L_MainMenu, L_LaunchFacility
├── Mesh/            Building, Interior, Site, Rocket, tools
├── Material/        Facility + عمومی
├── Audio/           Music, SFX, SoundMix
├── VFX/             Headbob, Dirtlens
├── BluePrints/      legacy (BP_CCTV, NewBlueprint)
├── Environment/     legacy trigger/mesh
└── Fab/             assetهای آماده
```

### 13.2 پیشوندها

| پیشوند | معنی |
|---|---|
| `BP_` | Blueprint |
| `WB_` | Widget Blueprint اصلی |
| `WP_` | Widget فرزند/پنل |
| `WBP_` | Widget (نسخه‌ی جدیدتر) |
| `DT_` | DataTable |
| `DA_` | DataAsset |
| `AC_` | ActorComponent |
| `E_` | Enum |
| `S_` | Struct |
| `M_` / `MI_` | Material / Material Instance |
| `SM_` | Static Mesh |
| `SW_` | Sound Wave |
| `T_` | Texture |
| `INT_` | Actor تعاملی در Level |
| `TXT_` | مارکر متن در Level |
| `LF_` | نور Level |
| `LOGIC_` | نمونه‌ی BP_PuzzleLogic در Level |
| `FX_` | نمونه‌ی افکت/نمایش در Level |

---

## 14. فهرست Blueprintهای اصلی

### 14.1 هسته
- `BP_PlayerMode`
- `BP_GameMode_Menu`
- `BP_GameInstance`
- `BP_Player`
- `BP_PlayerController`
- `BP_CheatManager`
- `ABP_Player`

### 14.2 Managerها
- `BP_MissionManager`
- `BP_ObjectiveManager`
- `BP_TimerManager`

### 14.3 تعامل
- `BP_Interact` (Interface)
- `BP_InteractionComponent`
- `BP_Interactable_Base`
- `BP_PuzzleObject`
- `BP_InteractDot`

### 14.4 پازل‌ها
- `BP_PuzzleLogic`
- `BP_PowerPuzzle`, `BP_FuelPuzzle`, `BP_RepairPuzzle`, `BP_ControlPuzzle`, `BP_LaunchPuzzle`
- اشیای هر طبقه (جدول بخش ۶.۲)
- افکت‌ها: `BP_PowerLights`, `BP_PhaseNeedle`, `BP_SwitchLever`, `BP_PressureFill`, `BP_HandWheel`, `BP_RepairFx`, `BP_TermScreen`, `BP_ControlFx`, `BP_LaunchFx`

### 14.5 آسانسور
- `BP_Elevator`
- `BP_ElevatorButton`
- `BP_ElevatorDoor`
- `BP_ElevatorCallPanel`
- `AC_FloorAccess`

### 14.6 UI
- `WB_MainMenu`, `WB_PauseMenu`, `WB_FinalResult`, `WB_Settings`
- `WP_Settings_Controls`, `WP_Settings_Graphics`, `WP_Settings_Sound`
- `WB_Tablet`, `WB_MissionItem`, `WB_ObjectiveItem`, `WBP_MapDisplay`, `WBP_MapMarker`
- `WB_Notification`, `WB_NotificationContainer`
- `WB_Intro`, `WB_PlayerHud`, `WP_Interaction`, `WB_InteractDot`
- `WBP_ElevatorDisplay`

### 14.7 پرتاب
- `BP_LaunchSequence`

---

## 15. وابستگی‌های کلیدی (چه چیزی به چه چیزی وصل است)

```
DataTableها
   ▲
   │ خوانده می‌شوند
Managerها (Mission/Objective/Timer)
   ▲
   │ Dispatcher
   ├──────────────► PlayerMode (GameOver / AutoUnlock / LaunchRocket)
   ├──────────────► WB_Tablet (Refresh)
   ├──────────────► AC_FloorAccess (باز شدن طبقه)
   └──────────────► BP_PowerLights (روشن شدن برق)

BP_Interactable_Base ──► ObjectiveManager.CompleteObjective
BP_PuzzleObject ───────► BP_PuzzleLogic.Press
BP_PuzzleLogic ────────► ObjectiveManager.CompleteObjective
BP_ElevatorButton ─────► BP_Elevator.RequestFloor
BP_Elevator ───────────► WBP_ElevatorDisplay.UpdateDisplay
BP_PlayerMode ─────────► BP_Player.ShowFinalResult
```

---

## 16. نکات مهم و محدودیت‌ها

- پروژه Blueprint-only است؛ C++ ندارد.
- `BP_InteractionComponent`، `BP_Player`، Structها و Enumها بدون تسک صریح دست‌کاری نشوند.
- `BP_TimerManager` تنها منبع زمان است؛ هیچ جای دیگر زمان نگه‌داری نکن.
- Bindها باید قبل از Broadcast انجام شوند.
- UI با Dispatcher آپدیت می‌شود، نه Tick.
- `DT_ObjectiveOrder` برای هر Objective جدید الزامی است؛ ردیف نداشته باشد Step=0 و فوری فعال می‌شود.
- `AddObjective` با ID تکراری باگ دارد؛ هر ماموریت فقط یک‌بار load شود.
- مسیرهای legacy (Doors قدیمی، Puzzles/Fuel، Puzzles/Power، Puzzles/Timer، BP_CCTV، BP_Player1، WB_SmartTablet) قبل از تغییر بررسی شوند.
- بیلد پکیج‌شده Win64 ساخته شده؛ برخی باگ‌های crash در `BP_ObjectiveManager.CompleteObjective` قبلاً رفع شده‌اند.

---

## 17. وضعیت فعلی (خلاصه)

| بخش | وضعیت |
|---|---|
| Mission/Objective/Timer | ساخته و PIE-verified |
| Interaction Base + DataTables | ساخته و PIE-verified |
| پازل F1..F5 | ساخته و PIE-verified (full journey 19/19) |
| آسانسور E1..E8 | ساخته و PIE-verified |
| UI منو/تنظیمات/تبلت/نتیجه | ساخته و عمدتاً PIE-verified |
| اینترو + پرتاب راکت | ساخته و PIE-measured |
| صدا | کتابخانه آماده؛ import کامل نشده |
| VFX/پالیش بصری | در حال پیشرفت |

---

## 18. راهنمای استفاده برای چت‌بات

اگر این سند را به یک AI می‌دهی، این جمله را همراه آن بفرست:

> این سند معماری یک بازی اول‌شخص Unreal Engine 5.8 است که کاملاً Blueprint-only ساخته شده.
> ساختار لایه‌ای Data → Logic → Interaction → Presentation دارد. هسته `BP_PlayerMode` با سه
> Component (Mission/Objective/Timer) است و ارتباط‌ها با Event Dispatcher انجام می‌شود.
> پازل هر طبقه یک `BP_PuzzleLogic` مرکزی دارد و اشیا از `BP_PuzzleObject` ارث می‌برند.
> UI اصلی `WB_Tablet` است. لطفاً پاسخ‌ها را در همین چارچوب معماری بده و داده‌ها را
> به‌جای hard-code در DataTable پیشنهاد کن.

---

## 19. منابع اصلی

- `Documents/00_INDEX.md`
- `Documents/Core/01_GameModeSystem.md`
- `Documents/Core/02_Architecture_Layers.md`
- `Documents/PHASE 2 - CORE SYSTEMS/*`
- `Documents/PHASE 3 - GRAYBOX LEVEL/*`
- `Documents/PHASE 4 - MISSION IMPLEMENTATION/*`
- `Documents/PHASE 5 - UI-UX/*`
- `.ai/PROJECT_MAP.md`
- `.ai/SYSTEMS/{missions,interactions,puzzles,elevator,ui_menus,facility_level,audio,story_base}.md`
- `.ai/DECISIONS.md`
