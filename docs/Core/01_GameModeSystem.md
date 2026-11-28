فهرست مطالب
نمای کلی معماری

BP_PlayerMode - GameMode اصلی

Componentهای اصلی

نحوه‌ی ارتباط بین سیستم‌ها

فلوی BeginPlay

فلوی کلی بازی

Event Dispatcherها و Bindها

متغیرها و Referenceها

چک‌لیست راه‌اندازی

نکات کلیدی و اشتباهات رایج

راهنمای AI دیگر

۱. نمای کلی معماری
🏗️ ساختار کلی
text
┌─────────────────────────────────────────────────────────────────┐
│                    BP_PlayerMode (GameMode)                      │
│                                                                   │
│   ┌──────────────────┐  ┌──────────────────┐  ┌──────────────┐   │
│   │ BP_MissionManager│  │BP_ObjectiveManager│  │BP_TimerManager│   │
│   │  (ActorComponent)│  │  (ActorComponent) │  │(ActorComponent)│  │
│   └────────┬─────────┘  └────────┬──────────┘  └──────┬───────┘   │
│            │                     │                     │           │
│            │  ┌──────────────────┘                     │           │
│            │  │                                         │           │
│            ▼  ▼                                         ▼           │
│   ┌────────────────────────────────────────────────────────┐      │
│   │          Event Graph (BP_PlayerMode)                    │      │
│   │  - BeginPlay: ساخت Missionها + Bindها                   │      │
│   │  - HandleMissionCompleted → AutoUnlockNext              │      │
│   │  - HandleTimerTimeout → FailMission                     │      │
│   └────────────────────────────────────────────────────────┘      │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼ (Events)
                    ┌─────────────────────┐
                    │    WB_Tablet UI     │
                    │  (Bind به Mission)  │
                    └─────────────────────┘
🎯 فلسفه‌ی طراحی
Component-based Architecture: هر سیستم یه ActorComponent مستقل روی GameMode

Event-driven Communication: سیستم‌ها از طریق Event Dispatcher با هم حرف می‌زنن

Loose Coupling: هر Component فقط به Eventهای Componentهای دیگه گوش می‌ده، بدون وابستگی مستقیم

🔗 چرا Component روی GameMode؟
چون:

همه‌ی سیستم‌ها نیاز به دسترسی به هم دارن (Get Owner → GetComponentByClass)

GameMode همیشه توی همه‌ی Levelها هست

طول عمرشون با هم یکیه (از BeginPlay تا EndPlay)

توی Blueprint ساده‌تر از Singleton یا GameInstance هستن

۲. BP_PlayerMode - GameMode اصلی
نوع: GameModeBase → BP_PlayerMode
مسیر: Content/Core/BP_PlayerMode
Base Class: GameModeBase

📌 Componentهای نصب‌شده
Component	نوع	اسم متغیر	نقش
BP_MissionManager	ActorComponent	MissionManager	مدیریت Missionها
BP_ObjectiveManager	ActorComponent	ObjectiveManager	مدیریت Objectiveها
BP_TimerManager	ActorComponent	TimerManager	مدیریت تایمر
📌 متغیرهای اصلی
نام	نوع	توضیح
MissionManager	BP_MissionManager_C*	Reference به Component
ObjectiveManager	BP_ObjectiveManager_C*	Reference به Component
TimerManager	BP_TimerManager_C*	Reference به Component
📡 Eventها و Handlerهای اصلی
Event	منبع	کار
Event BeginPlay	خود GameMode	ساخت Missionها + Bindها
HandleMissionCompleted	CustomEvent	AutoUnlockNextMission
HandleTimerTimeout	CustomEvent (اختیاری)	FailMission(CurrentMissionID)
Event Tick	خود GameMode	آپدیت TimerManager
۳. Componentهای اصلی
🔹 BP_MissionManager
نقش: مدیریت چرخه‌ی حیات Missionها.

مسئولیت‌ها:

نگه‌داری لیست Missionها (AllMissions)

پیگیری Mission فعال (CurrentMissionID)

Broadcast کردن Eventهای Mission

تشخیص Complete/Fail بر اساس Objectiveها

ارتباط با بقیه:

← ObjectiveManager (گوش دادن به OnObjectiveChanged)

→ PlayerMode (Broadcast OnMissionCompleted → AutoUnlockNextMission)

→ Tablet UI (Broadcast همه‌ی Eventها)

📖 سند کامل: [Mission System Documentation]

🔹 BP_ObjectiveManager
نقش: مدیریت Objectiveهای داخل هر Mission.

مسئولیت‌ها:

نگه‌داری لیست Objectiveها (AllObjectives)

آپدیت State هر Objective (NotStarted / InProgress / Completed / Failed)

Broadcast کردن OnObjectiveChanged وقتی State تغییر می‌کنه

توابع کلیدی:

AddObjective(NewObjective)

GetObjectiveByID(ObjectiveID)

UpdateObjectiveState(ObjectiveID, NewState)

CompleteObjective(ObjectiveID)

FailObjective(ObjectiveID)

Event Dispatcherها:

OnObjectiveChanged(ObjectiveID, NewState)

OnObjectiveCompleted(ObjectiveID)

OnObjectiveFailed(ObjectiveID)

🔹 BP_TimerManager
نقش: مدیریت تایمر Mission (شمارش معکوس).

مسئولیت‌ها:

شمارش معکوس زمان باقی‌مونده

Format کردن زمان به صورت MM:SS

Broadcast کردن OnTimerTick هر فریم

Broadcast کردن OnTimerTimeout وقتی به صفر رسید

توابع کلیدی:

StartTimer(Duration) → شروع شمارش

UpdateTimer(DeltaTime) → آپدیت هر فریم (از Tick)

GetRemainingTime() → زمان باقی‌مونده

FormatTime(TimeInSeconds) → تبدیل به Text

Event Dispatcherها:

OnTimerTick(RemainingTime)

OnTimerTimeout()

۴. نحوه‌ی ارتباط بین سیستم‌ها
🔗 A) MissionManager ← ObjectiveManager
هدف: وقتی Objective تغییر کرد، Mission چک بشه.

text
[BP_ObjectiveManager]
    OnObjectiveChanged(ObjectiveID, NewState)
        ↓ (Bind در MissionManager)
[BP_MissionManager]
    HandleObjectiveChanged(ObjectiveID, NewState)
        ↓
    CheckMissionProgress(CurrentMissionID)
        ↓
    اگر همه Completed → CompleteMission
    اگر یکی Failed → FailMission
نحوه‌ی Bind (توی MissionManager.BeginPlay):

text
[Get Owner] → [GetComponentByClass(BP_ObjectiveManager)]
    ↓
[Bind Event to OnObjectiveChanged]
    ↓
[CustomEvent: HandleObjectiveChanged(ObjectiveID, NewState)]
    ↓
[CheckMissionProgress(CurrentMissionID)]
🔗 B) MissionManager ← TimerManager
هدف: وقتی تایمر تموم شد، Mission Fail بشه.

text
[BP_TimerManager]
    OnTimerTimeout()
        ↓ (Bind در PlayerMode یا MissionManager)
[BP_MissionManager]
    FailMission(CurrentMissionID)
🔗 C) MissionManager → PlayerMode
هدف: وقتی Mission تموم شد، Mission بعدی Unlock/Start بشه.

text
[BP_MissionManager]
    OnMissionCompleted(MissionID)
        ↓ (Bind در PlayerMode)
[BP_PlayerMode]
    HandleMissionCompleted(MissionID)
        ↓
    AutoUnlockNextMission(MissionID)
🔗 D) MissionManager → Tablet UI
هدف: آپدیت UI با تغییرات Mission.

text
[BP_MissionManager]
    OnMissionStarted    ┐
    OnMissionCompleted  ├─→ (Bind در WB_Tablet.Construct)
    OnMissionUnlocked   ┘
        ↓
[WB_Tablet]
    HandleMissionStarted   ┐
    HandleMissionCompleted ├─→ RefreshMissionDisplay
    HandleMissionUnlocked  ┘
🔗 E) TimerManager → Tablet UI
هدف: نمایش زمان باقی‌مونده در تبلت.

text
[BP_TimerManager]
    OnTimerTick(RemainingTime)
        ↓ (Bind در WB_Tablet.Construct)
[WB_Tablet]
    HandleTimerTick(RemainingTime)
        ↓
    TimerText.SetText(FormatTime(RemainingTime))
۵. فلوی BeginPlay
این ترتیب حیاتیه! هر اشتباهی اینجا باعث می‌شه Eventها از دست برن.

📊 ترتیب کامل
text
[Event BeginPlay]  (در BP_PlayerMode)
    ↓
┌─────────────────────────────────────────────────────┐
│ فاز ۱: ساخت Missionها                              │
├─────────────────────────────────────────────────────┤
│ [Make S_MissionData(M1_Power, Available)]           │
│     ↓                                                │
│ [AddMission(M1_Power)]                              │
│     ↓                                                │
│ [Make S_MissionData(M2_Fuel, Locked, Req=M1)]       │
│     ↓                                                │
│ [AddMission(M2_Fuel)]                               │
│     ↓                                                │
│ ... (برای M3, M4, M5)                               │
└─────────────────────────────────────────────────────┘
    ↓
┌─────────────────────────────────────────────────────┐
│ فاز ۲: Bindهای حیاتی                                │
├─────────────────────────────────────────────────────┤
│ [Bind OnMissionCompleted → HandleMissionCompleted]  │
│ [Bind OnMissionFailed → HandleMissionFailed]        │
│ [Bind OnTimerTimeout → HandleTimerTimeout] (اختیاری)│
└─────────────────────────────────────────────────────┘
    ↓
┌─────────────────────────────────────────────────────┐
│ فاز ۳: شروع اولین Mission                          │
├─────────────────────────────────────────────────────┤
│ [StartMission("M1_Power")]                          │
│     ├─ M1.State = Active                            │
│     ├─ CurrentMissionID = "M1_Power"                │
│     ├─ Broadcast OnMissionStarted                   │
│     └─ (Tablet Refresh خودکار)                      │
└─────────────────────────────────────────────────────┘
⚠️ نکات حیاتی
Bind باید قبل از هر Broadcast باشه. مثلاً اگه CompleteMission توی BeginPlay صدا زده می‌شه، Bind باید قبلش باشه.

StartMission بعد از Bindها بیاد. چون OnMissionStarted Broadcast می‌شه و Tablet باید آماده باشه.

پرینت‌های Debug حذف بشن. توی نسخه‌ی نهایی، PrintStringها و Delayهای تستی پاک بشن.

۶. فلوی کلی بازی
🎬 سناریوی کامل: از شروع تا Mission دوم
text
┌─────────────────────────────────────────────────────────────┐
│ 1. BeginPlay                                                │
│    ├─ AddMission(M1_Power, Available)                       │
│    ├─ AddMission(M2_Fuel, Locked, Req=M1_Power)             │
│    ├─ AddMission(M3_Repair, Locked, Req=M2_Fuel)            │
│    ├─ Bind OnMissionCompleted → HandleMissionCompleted      │
│    └─ StartMission("M1_Power")                              │
│        ├─ CurrentMissionID = "M1_Power"                     │
│        └─ Broadcast OnMissionStarted                        │
│            └─ Tablet.Refresh → M1: 🔃                        │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│ 2. بازیکن Objectiveهای M1 رو انجام می‌ده                     │
│    ├─ Objective 1 (Go to Power Room) → Completed            │
│    │   └─ OnObjectiveChanged Broadcast                       │
│    │       └─ MissionManager.HandleObjectiveChanged         │
│    │           └─ CheckMissionProgress → AllCompleted=false  │
│    ├─ Objective 2 (Find Fuse) → Completed                   │
│    │   └─ CheckMissionProgress → AllCompleted=false         │
│    └─ ... (همینطور برای همه)                                │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│ 3. آخرین Objective Completed                                │
│    └─ CheckMissionProgress → AllCompleted = true            │
│        └─ CompleteMission("M1_Power")                       │
│            ├─ M1.State = Completed                          │
│            ├─ CurrentMissionID = None                       │
│            └─ Broadcast OnMissionCompleted("M1_Power")      │
│                ├─ Tablet.HandleMissionCompleted             │
│                │   └─ Refresh → M1: ✅                       │
│                │                                             │
│                └─ PlayerMode.HandleMissionCompleted         │
│                    └─ AutoUnlockNextMission("M1_Power")     │
│                        ├─ UnlockMission("M2_Fuel")          │
│                        │   ├─ M2.State = Available          │
│                        │   └─ Broadcast OnMissionUnlocked   │
│                        │       └─ Tablet.Refresh → M2: ⭐   │
│                        └─ StartMission("M2_Fuel")           │
│                            ├─ M2.State = Active             │
│                            ├─ CurrentMissionID = "M2_Fuel"  │
│                            └─ Broadcast OnMissionStarted    │
│                                └─ Tablet.Refresh            │
│                                    (Upper: M2, M2: 🔃)      │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│ 4. تایمر M2 شروع می‌شه (اگه TimeLimit > 0)                  │
│    ├─ TimerManager.StartTimer(M2.TimeLimit)                 │
│    ├─ هر فریم: UpdateTimer → Broadcast OnTimerTick          │
│    │   └─ Tablet.UpdateTimerDisplay                          │
│    └─ اگر timeout → Broadcast OnTimerTimeout                │
│        └─ PlayerMode.HandleTimerTimeout                     │
│            └─ FailMission(CurrentMissionID)                 │
└─────────────────────────────────────────────────────────────┘
۷. Event Dispatcherها و Bindها
📋 جدول کامل Bindها
#	Event Source	Event Name	Bind Location	Handler
۱	MissionManager	OnMissionStarted	PlayerMode + Tablet	HandleMissionStarted
۲	MissionManager	OnMissionCompleted	PlayerMode + Tablet	HandleMissionCompleted
۳	MissionManager	OnMissionFailed	PlayerMode + Tablet	HandleMissionFailed
۴	MissionManager	OnMissionUnlocked	Tablet	HandleMissionUnlocked
۵	ObjectiveManager	OnObjectiveChanged	MissionManager	HandleObjectiveChanged
۶	TimerManager	OnTimerTick	Tablet	HandleTimerTick
۷	TimerManager	OnTimerTimeout	PlayerMode	HandleTimerTimeout
🎯 محل Bindها
در BP_PlayerMode.BeginPlay:

text
Bind OnMissionCompleted  → HandleMissionCompleted
Bind OnMissionFailed     → HandleMissionFailed
Bind OnTimerTimeout      → HandleTimerTimeout
در BP_MissionManager.BeginPlay:

text
Get Owner → GetComponentByClass(ObjectiveManager)
Bind OnObjectiveChanged → HandleObjectiveChanged
در WB_Tablet.Construct:

text
GetGameMode → Cast to BP_PlayerMode
Get MissionManager از PlayerMode → Set MissionManagerRef
Get TimerManager از PlayerMode → Set TimerManagerRef

Bind OnMissionStarted   → HandleMissionStarted
Bind OnMissionCompleted → HandleMissionCompleted
Bind OnMissionUnlocked  → HandleMissionUnlocked
Bind OnTimerTick        → HandleTimerTick

RefreshMissionDisplay  (اولین بار)
۸. متغیرها و Referenceها
📌 در BP_PlayerMode
نام	نوع	Default	توضیح
MissionManager	Component Ref	auto	از Add Component میاد
ObjectiveManager	Component Ref	auto	از Add Component میاد
TimerManager	Component Ref	auto	از Add Component میاد
📌 در WB_Tablet
نام	نوع	توضیح
MissionManagerRef	BP_MissionManager_C*	Reference به MissionManager (از PlayerMode)
TimerManagerRef	BP_TimerManager_C*	Reference به TimerManager
ContentSwitcher	WidgetSwitcher	برای تب‌ها (Mission/Objectives/Map)
MissionTitleDisplay	TextBlock	عنوان Mission فعال (Upper)
MissionDescriptionDisplay	TextBlock	توضیحات Mission فعال (Upper)
MissionsScrollBox	ScrollBox	لیست همه Missionها (پایین)
TimerText	TextBlock	نمایش زمان باقی‌مونده
۹. چک‌لیست راه‌اندازی
✅ مرحله ۱: ساخت Data
□ E_MissionState ساخته شده (۵ حالت)
□ S_MissionData ساخته شده (۸ فیلد)
□ E_ObjectiveState ساخته شده
□ S_ObjectiveData ساخته شده
✅ مرحله ۲: ساخت Componentها
□ BP_MissionManager (ActorComponent) ساخته شده
□ BP_ObjectiveManager (ActorComponent) ساخته شده
□ BP_TimerManager (ActorComponent) ساخته شده
✅ مرحله ۳: نصب روی GameMode
□ BP_PlayerMode ساخته شده
□ سه Component بهش اضافه شده
□ اسم‌ها: MissionManager, ObjectiveManager, TimerManager
✅ مرحله ۴: پر کردن توابع
□ MissionManager: همه ۹ تابع پیاده‌سازی شده
□ ObjectiveManager: AddObjective, GetObjectiveByID, UpdateState
□ TimerManager: StartTimer, UpdateTimer, FormatTime
✅ مرحله ۵: Bindها
□ در PlayerMode.BeginPlay: OnMissionCompleted, OnTimerTimeout
□ در MissionManager.BeginPlay: OnObjectiveChanged
□ در WB_Tablet.Construct: همه Eventهای Mission + Timer
✅ مرحله ۶: ساخت UI
□ WB_Tablet ساخته شده
□ WB_MissionItem ساخته شده
□ ContentSwitcher با ۳ تب
□ RefreshMissionDisplay پیاده‌سازی شده
✅ مرحله ۷: ساخت اولیه Missionها
□ توی BeginPlay: ۵ Mission با AddMission ساخته شدن
□ Mission 1 با State = Available
□ بقیه با State = Locked + RequiredMissionID درست
□ StartMission("M1_Power") صدا زده می‌شه
✅ مرحله ۸: تست کامل
□ شروع بازی → M1 توی تبلت با 🔃 نمایش داده می‌شه
□ تکمیل M1 → M1: ✅ + M2 خودکار Unlock و Start
□ توی تبلت، بخش بالایی M2 رو نشون می‌ده
□ Objectiveها → Mission خودکار Complete می‌شه
□ Timeout → Mission Fail می‌شه
۱۰. نکات کلیدی و اشتباهات رایج
⚠️ ۵ اشتباه رایج که همه انجام می‌دن:
۱. ترتیب Bind اشتباه
text
❌ اشتباه: Start → Complete (Broadcast) → Bind
   نتیجه: Broadcast قبل از Bind، کسی نمی‌شنوه!
   
✅ درست: Bind → Start → Complete (Broadcast)
۲. CurrentMissionID آپدیت نمی‌شه
text
❌ StartMission تابع Set CurrentMissionID نداره
✅ باید بین Array_Set و Call OnMissionStarted اضافه بشه
۳. Broadcast با مقدار اشتباه
text
❌ Call OnMissionCompleted.MissionID ← از Output_Get نود Set CurrentMissionID
   (چون اون None می‌ده)
   
✅ Call OnMissionCompleted.MissionID ← از BreakStruct_1.MissionID (مستقیم)
۴. شرط AutoUnlock ناقص
text
❌ If (RequiredMissionID == MissionID)  ← فقط یه شرط
✅ If (RequiredMissionID == MissionID AND State == Locked)
۵. عدم Bind به OnMissionUnlocked
text
❌ Tablet فقط به Started و Completed گوش می‌ده
✅ باید به Unlocked هم Bind کنه (برای آپدیت ⭐)
💡 Best Practices
همیشه Bindها رو توی BeginPlay (برای Actor) یا Construct (برای Widget) انجام بده.

قبل از هر Broadcast، مطمئن شو Bind انجام شده.

از PrintString برای دیباگ استفاده کن، ولی حتماً بعداً حذفشون کن.

State هر Mission رو توی یه جا (MissionManager) نگه دار، توی چند جا کپی نکن.

UI رو با Event-driven آپدیت کن، نه با Tick هر فریم.

۱۱. راهنمای AI دیگر
اگه این سند رو به یه AI دیگه می‌دی، این متن رو هم بفرست:

من یه بازی فضایی/صنعتی ۱۰ دقیقه‌ای در Unreal Engine 5 دارم. یه سند کامل از ساختار GameMode و سیستم‌های داخلی‌اش برات فرستادم.

ساختار فعلی:

GameMode: BP_PlayerMode (شامل ۳ Component)

Component ۱: BP_MissionManager (مدیریت Missionها)

Component ۲: BP_ObjectiveManager (مدیریت Objectiveها)

Component ۳: BP_TimerManager (مدیریت تایمر)

UI: WB_Tablet (تبلت با نمایش Mission فعال + لیست Missionها)

ارتباطات:

MissionManager به OnObjectiveChanged گوش می‌ده → CheckMissionProgress

MissionManager به OnTimerTimeout گوش می‌ده → FailMission

PlayerMode به OnMissionCompleted گوش می‌ده → AutoUnlockNextMission

WB_Tablet به OnMissionStarted/Completed/Unlocked گوش می‌ده → RefreshMissionDisplay

نکات حیاتی که یاد گرفتم:

Bindها باید قبل از Broadcast انجام بشن.

StartMission باید Set CurrentMissionID = MissionID داشته باشه.

CompleteMission باید Set CurrentMissionID = None داشته باشه.

OnMissionCompleted باید با BreakStruct.MissionID Broadcast بشه (نه از Output_Get نود Set CurrentMissionID).

AutoUnlockNextMission شرط State == Locked رو حتماً باید چک کنه.

سیستم‌های قبلی که سند جداگانه دارن:

Mission System (سند جداگانه - کامل)

Objective System (در حال تکمیل)

Timer System (در حال تکمیل)

الان می‌خوام [کار بعدی] رو انجام بدم. لطفاً بر اساس این ساختار، قدم‌به‌قدم توضیح بده و منتظر تأیید من بمان.

📌 پایان سند
وضعیت: ✅ کامل و تست‌شده
آخرین آپدیت: شامل ساختار کامل GameMode + ۳ Component + UI

فایل‌های مرتبط:

📄 PHASE 2 - CORE SYSTEMS/07_MissionSystem.md → سند کامل MissionManager

📄 PHASE 2 - CORE SYSTEMS/06_ObjectiveSystem.md → سند کامل ObjectiveManager

📄 PHASE 2 - CORE SYSTEMS/08_TimerSystem.md → سند کامل TimerManager

📄 Core/01_GameModeSystem.md → همین فایل