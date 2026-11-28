 فهرست مطالب
نمای کلی

ساختار فایل‌ها

Enum: E_MissionState

Struct: S_MissionData

BP_MissionManager

پیاده‌سازی دقیق توابع

اتصال به بقیه سیستم‌ها

ترتیب Bind در BeginPlay

اشتباهات رایج و راه‌حل

فلوی کامل یک Mission

راهنمای استفاده

چک‌لیست تست

راهنمای AI دیگر

۱. نمای کلی
سیستم Mission یه سیستم مرکزی برای مدیریت Missionهای بازیه. هر Mission از چند Objective تشکیل شده.

وظایف اصلی:

نگه‌داری لیست همه Missionها

باز کردن قفل (Unlock) Missionها به ترتیب

تشخیص خودکار Complete/Fail شدن Mission بر اساس Objectiveها

اطلاع‌رسانی به UI و بقیه سیستم‌ها از طریق Event Dispatcher

جایگاه در معماری بازی:

text
┌──────────────────────────────────────────────┐
│              GameMode (BP_PlayerMode)        │
│  ┌─────────────────┐  ┌──────────────────┐  │
│  │ BP_TimerManager │  │ BP_ObjectiveMgr  │  │
│  └────────┬────────┘  └────────┬─────────┘  │
│           │                    │             │
│           │                    ↓             │
│           │          ┌──────────────────┐    │
│           └─────────→│ BP_MissionManager│    │
│                      └────────┬─────────┘    │
└───────────────────────────────┼──────────────┘
                                ↓ (Events)
                       ┌─────────────────┐
                       │   WB_Tablet UI  │
                       └─────────────────┘
۲. ساختار فایل‌ها
text
Content/
└── Missions/
    ├── Data/
    │   ├── E_MissionState       (Enum - 5 states)
    │   └── S_MissionData        (Struct - اطلاعات هر Mission)
    │
    └── Manager/
        └── BP_MissionManager    (ActorComponent روی GameMode)

Content/UI/Tablet/Widgets/
├── WB_Tablet                     (UI اصلی تبلت)
└── WB_MissionItem                (آیتم هر Mission در لیست)
۳. Enum: E_MissionState
مقدار	نام	معنی	آیکون UI
0	NewEnumerator0	Locked (قفل)	🔒
1	NewEnumerator1	Available (در دسترس)	⭐
2	NewEnumerator2	Active (در حال اجرا)	🔃
3	NewEnumerator3	Completed (تکمیل)	✅
4	NewEnumerator4	Failed (شکست)	❌
۴. Struct: S_MissionData
نام فیلد	نوع	Default	توضیح
MissionID	Name	None	شناسه یکتا (مثلاً "M1_Power")
Title	Text	-	عنوان نمایشی
Description	Text	-	توضیحات کامل
State	E_MissionState	Locked	وضعیت فعلی
ObjectiveIDs	Array of Name	-	لیست IDهای Objective
RequiredMissionID	Name	None	Mission پیش‌نیاز
TimeLimit	Float	0.0	محدودیت زمانی (0 = نامحدود)
bIsMainMission	Bool	true	اصلی یا فرعی
۵. BP_MissionManager
نوع: ActorComponent
مسیر: Content/Missions/Manager/BP_MissionManager
محل نصب: روی BP_PlayerMode (همراه با BP_ObjectiveManager و BP_TimerManager)

📌 متغیرها
نام	نوع	دسترسی	توضیح
AllMissions	Array of S_MissionData	Public	همه Missionها
CurrentMissionID	Name	Public	Mission فعال فعلی
FoundIndex	Int	Local	ایندکس پیدا شده (داخل توابع)
Success	Bool	Local	نتیجه عملیات
AllCompleted	Bool	Local	(CheckMissionProgress)
AnyFailed	Bool	Local	(CheckMissionProgress)
📡 Event Dispatcherها
text
OnMissionStarted(MissionID: Name)
OnMissionCompleted(MissionID: Name)
OnMissionFailed(MissionID: Name)
OnMissionUnlocked(MissionID: Name)
📚 لیست توابع
تابع	ورودی	خروجی	کار اصلی
AddMission	NewMission: S_MissionData	-	اضافه/جایگزین Mission
GetMissionByID	MissionID: Name	Found: Bool, Mission: S_MissionData	جستجو
GetAllMissions	-	Missions: Array	برگرداندن کل لیست
StartMission	MissionID: Name	Success: Bool	State=Active, Set CurrentMissionID, Broadcast
CompleteMission	MissionID: Name	Success: Bool	State=Completed, Clear CurrentMissionID, Broadcast
FailMission	MissionID: Name	Success: Bool	State=Failed, Broadcast
UnlockMission	MissionID: Name	Success: Bool	State=Available, Broadcast
CheckMissionProgress	MissionID: Name	-	بررسی وضعیت Objectiveها
AutoUnlockNextMission	MissionID: Name	-	پیدا کردن و Unlock/Start کردن Mission بعدی
۶. پیاده‌سازی دقیق توابع
🔧 StartMission(MissionID)
ساختار نودها:

text
[FunctionEntry]
    ↓
[Set Success = false]
    ↓
[Set FoundIndex = -1]
    ↓
[ForEachLoopWithBreak روی AllMissions]
    ├─ LoopBody:
    │   └─ [If BreakStruct.MissionID == MissionID ورودی]
    │       ├─ true: [Set FoundIndex = ArrayIndex] → [Break]
    │       └─ false: (ادامه حلقه)
    │
    └─ Completed:
        └─ [If FoundIndex >= 0]
            ├─ true:
            │   ├─ [GetArrayItem(AllMissions, FoundIndex)] → [BreakStruct_1]
            │   ├─ [MakeStruct: State = NewEnumerator2 (Active)]
            │   ├─ [Array_Set(AllMissions, FoundIndex, MakeStruct)]
            │   ├─ **[Set CurrentMissionID = BreakStruct_1.MissionID]** ← حیاتی
            │   ├─ [Call OnMissionStarted(MissionID)]
            │   ├─ [Set Success = true]
            │   └─ [Return Success]
            │
            └─ false:
                └─ [Return Success = false]
⚠️ نکته حیاتی: Call OnMissionStarted.MissionID رو باید مستقیم از BreakStruct_1.MissionID بگیری، نه از Output_Get نود Set CurrentMissionID.

🔧 CompleteMission(MissionID)
دقیقاً مثل StartMission، با ۳ تفاوت:

تغییر	مقدار قبلی	مقدار جدید
MakeStruct.State	NewEnumerator2 (Active)	NewEnumerator3 (Completed)
Call Delegate	OnMissionStarted	OnMissionCompleted
Set CurrentMissionID	BreakStruct_1.MissionID	None (خالی)
⚠️ نکته حیاتی: Call OnMissionCompleted.MissionID رو باید مستقیم از BreakStruct_1.MissionID بگیری. نه از Output_Get نود Set CurrentMissionID (چون اون None می‌ده).

🔧 AutoUnlockNextMission(MissionID)
ساختار نودها:

text
[FunctionEntry(MissionID)]
    ↓
[ForEachLoopWithBreak روی AllMissions]
    ├─ LoopBody:
    │   └─ [BreakStruct_0 (ArrayElement)]
    │       ↓
    │   [If (BreakStruct_0.RequiredMissionID == MissionID ورودی)]
    │       ↓
    │   [If (BreakStruct_0.State == NewEnumerator0 (Locked))]  ← Enum Equality
    │       ├─ true:
    │       │   ├─ [UnlockMission(BreakStruct_0.MissionID)]
    │       │   ├─ [StartMission(BreakStruct_0.MissionID)]
    │       │   └─ [Break]  ← از حلقه خارج شو
    │       └─ false: (ادامه حلقه)
    │
    └─ Completed: (توقف)
⚠️ نکته حیاتی: پین B نود Enum Equality باید روی NewEnumerator0 (Locked) ست شده باشه. اگه خالی باشه، هیچ‌وقت Unlock نمی‌شه.

🔧 UnlockMission(MissionID)
ساختار (شبیه StartMission، ولی با State = Available):

text
Set Success = false → Set FoundIndex = -1
    ↓
ForEachLoopWithBreak
    ↓
If FoundIndex >= 0
    ├─ true:
    │   ├─ MakeStruct(State = NewEnumerator1 = Available)
    │   ├─ Array_Set
    │   ├─ Call OnMissionUnlocked(MissionID)
    │   ├─ Set Success = true
    │   └─ Return
    └─ false: Return false
🔧 CheckMissionProgress(MissionID)
منطق:

text
1. GetMissionByID(MissionID) → اگه پیدا نشد، Return
2. Break S_MissionData → ObjectiveIDs
3. Set AllCompleted = true
4. Set AnyFailed = false
5. ForEachLoop روی ObjectiveIDs:
   - GetComponentByClass(BP_ObjectiveManager)
   - GetObjectiveByID(ArrayElement)
   - اگر پیدا نشد → AllCompleted = false
   - اگر State == Completed → رد شو
   - اگر State != Completed → AllCompleted = false
   - اگر State == Failed → AnyFailed = true
6. بعد از حلقه:
   - اگر AnyFailed → FailMission(MissionID)
   - اگر AllCompleted → CompleteMission(MissionID)
۷. اتصال به بقیه سیستم‌ها
🔗 A) اتصال به Objective System
text
[BP_ObjectiveManager]
    └─ OnObjectiveChanged(ObjectiveID, NewState)
        ↓ (Bind در MissionManager)
[BP_MissionManager]
    └─ CustomEvent: HandleObjectiveChanged
        └─ CheckMissionProgress(CurrentMissionID)
پیاده‌سازی:

توی BP_MissionManager، توی Event BeginPlay:

text
[Get Owner] → [GetComponentByClass(BP_ObjectiveManager)]
    ↓
[Bind Event to OnObjectiveChanged]
    ↓
[CustomEvent: HandleObjectiveChanged(ObjectiveID, NewState)]
    ↓
[CheckMissionProgress(CurrentMissionID)]
نکته: چون CurrentMissionID ممکنه None باشه، قبل از صدا زدن چک کن:

text
[IsValid(CurrentMissionID) == Not None] → [CheckMissionProgress]
🔗 B) اتصال به Timer System
هدف: وقتی تایمر تمام شد → Mission Fail بشه.

text
[BP_TimerManager]
    └─ OnTimerTimeout
        ↓ (Bind در PlayerMode یا MissionManager)
[BP_MissionManager]
    └─ FailMission(CurrentMissionID)
پیاده‌سازی:

توی BP_PlayerMode، Bind کن به OnTimerTimeout.

داخل Handler، FailMission(CurrentMissionID) رو صدا بزن.

🔗 C) اتصال به UI (Tablet)
در WB_Tablet، توی Event Construct:

text
1. [GetGameMode] → [Cast to BP_PlayerMode]
2. [Get MissionManager از PlayerMode]
3. [Set MissionManagerRef = MissionManager]  ← ذخیره در متغیر
4. [Bind Event to OnMissionStarted]    → HandleMissionStarted
5. [Bind Event to OnMissionCompleted]  → HandleMissionCompleted
6. [Bind Event to OnMissionUnlocked]   → HandleMissionUnlocked
7. [RefreshMissionDisplay]  ← بار اول
نکته: هر ۳ Handler فقط RefreshMissionDisplay رو صدا می‌زنن.

RefreshMissionDisplay چیکار می‌کنه:

از MissionManagerRef.CurrentMissionID بخش بالایی (Title + Description) رو می‌سازه.

از MissionManagerRef.GetAllMissions لیست پایین رو با WB_MissionItem پر می‌کنه.

توی هر آیتم، با SwitchEnum روی E_MissionState آیکون مناسب رو می‌ذاره (🔒⭐🔃✅❌).

۸. ترتیب Bind در BeginPlay
این ترتیب حیاتیه! هر اشتباهی اینجا باعث می‌شه Eventها از دست برن.

در BP_PlayerMode، Event BeginPlay:
text
1. [AddMission × 5]  ← همه Missionها رو بساز
2. [StartMission("M1_Power")]  ← اولین Mission رو استارت بزن
3. **[Bind Event to OnMissionCompleted]**
   → CustomEvent: HandleMissionCompleted
   → داخلش: AutoUnlockNextMission(MissionID)
4. [Delay(5s)]  ← (فقط برای تست، در بازی واقعی حذف کن)
5. [CompleteMission("M1_Power")]  ← (فقط برای تست)
⚠️ چرا ترتیب مهمه؟
text
❌ اشتباه: Start → Delay → Complete (Broadcast) → Bind
   نتیجه: Broadcast قبل از Bind انجام می‌شه، کسی نمی‌شنوه!

✅ درست:   Start → Bind → Delay → Complete (Broadcast)
   نتیجه: Bind قبل از Broadcast، پس Handle اجرا می‌شه.
۹. اشتباهات رایج و راه‌حل
#	مشکل	علت	راه‌حل
۱	CurrentMissionID آپدیت نمی‌شه	StartMission تابع Set CurrentMissionID نداره	اضافه کن بین Array_Set و Call OnMissionStarted
۲	OnMissionCompleted با None Broadcast می‌شه	پین MissionID از Output_Get نود Set CurrentMissionID می‌خونه	مستقیم از BreakStruct.MissionID بگیر
۳	Mission بعدی Unlock نمی‌شه	پین B نود Enum Equality خالیه	روی NewEnumerator0 (Locked) ست کن
۴	HandleMissionCompleted اجرا نمی‌شه	Bind بعد از Broadcast انجام شده	Bind رو قبل از Delay/Complete منتقل کن
۵	Tablet آپدیت نمی‌شه	به OnMissionUnlocked Bind نکردی	Bind کن و به RefreshMissionDisplay وصل کن
۶	CheckMissionProgress خودکار Complete نمی‌کنه	به OnObjectiveChanged Bind نشده	توی BeginPlay، Bind کن
۷	Objective پیدا نمی‌شه	GetComponentByClass اشتباهه	مطمئن شو ObjectiveManager روی همون Actor هست (Get Owner)
۱۰. فلوی کامل یک Mission
سناریو: M1_Power → M2_Fuel

text
┌─────────────────────────────────────────────────────────┐
│ ۱. BeginPlay                                            │
│    ├─ AddMission(M1_Power, Available)                   │
│    ├─ AddMission(M2_Fuel, Locked, Required=M1_Power)    │
│    ├─ ...                                                │
│    ├─ StartMission("M1_Power")                          │
│    │   ├─ M1.State = Active                             │
│    │   ├─ CurrentMissionID = "M1_Power"                 │
│    │   └─ Broadcast OnMissionStarted                    │
│    │       └─ Tablet → Refresh (M1: 🔃)                │
│    │                                                     │
│    └─ Bind Event to OnMissionCompleted                   │
└─────────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────────┐
│ ۲. بازیکن Objectiveها رو انجام می‌ده                     │
│    └─ هر Objective → OnObjectiveChanged                 │
│        └─ MissionManager.HandleObjectiveChanged         │
│            └─ CheckMissionProgress(CurrentMissionID)    │
└─────────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────────┐
│ ۳. همه Objectiveها Completed                            │
│    └─ CheckMissionProgress → AllCompleted = true        │
│        └─ CompleteMission("M1_Power")                   │
│            ├─ M1.State = Completed                      │
│            ├─ CurrentMissionID = None                   │
│            └─ Broadcast OnMissionCompleted("M1_Power")  │
│                ├─ Tablet → Refresh (M1: ✅، Upper: خالی)│
│                └─ PlayerMode.HandleMissionCompleted     │
│                    └─ AutoUnlockNextMission("M1_Power") │
│                        └─ پیدا کردن M2_Fuel             │
│                            ├─ UnlockMission("M2_Fuel")  │
│                            │   ├─ M2.State = Available │
│                            │   └─ Broadcast OnUnlocked  │
│                            │       └─ Tablet → Refresh │
│                            │           (M2: ⭐)         │
│                            └─ StartMission("M2_Fuel")   │
│                                ├─ M2.State = Active     │
│                                ├─ CurrentMissionID = M2 │
│                                └─ Broadcast OnStarted   │
│                                    └─ Tablet → Refresh  │
│                                        (Upper: M2، M2: 🔃) │
└─────────────────────────────────────────────────────────┘
۱۱. راهنمای استفاده
مرحله ۱: نصب Componentها روی GameMode
توی BP_PlayerMode:

text
Components → Add:
  - BP_MissionManager (اسم: MissionManager)
  - BP_ObjectiveManager (اسم: ObjectiveManager)
  - BP_TimerManager (اسم: TimerManager)
مرحله ۲: ساخت Missionهای اولیه در BeginPlay
text
[Make S_MissionData]  → M1_Power
   MissionID = "M1_Power"
   Title = "برق را وصل کن"
   State = Available
   ObjectiveIDs = ["M1_GoToPower", "M1_FindFuse", ...]
   RequiredMissionID = None
   ↓
[AddMission(M1_Power)]

[Make S_MissionData]  → M2_Fuel
   MissionID = "M2_Fuel"
   State = Locked
   RequiredMissionID = "M1_Power"
   ↓
[AddMission(M2_Fuel)]
مرحله ۳: Bindها (به ترتیب!)
text
[StartMission("M1_Power")]
    ↓
[Bind OnMissionCompleted → HandleMissionCompleted]
    ↓
[Bind OnMissionStarted → (اختیاری، برای UI)]
    ↓
[Bind OnMissionFailed → (اختیاری، برای Game Over)]
مرحله ۴: اتصال به ObjectiveManager
text
[Get Owner] → [GetComponentByClass(BP_ObjectiveManager)]
    ↓
[Bind OnObjectiveChanged → HandleObjectiveChanged]
    ↓
[HandleObjectiveChanged] → [CheckMissionProgress(CurrentMissionID)]
۱۲. چک‌لیست تست
✅ تست‌های پایه
□ AddMission → Mission در AllMissions اضافه می‌شه
□ GetMissionByID → مقدار درست رو برمی‌گردونه
□ UnlockMission → State = Available + Broadcast
□ StartMission → State = Active + CurrentMissionID ست می‌شه + Broadcast
□ CompleteMission → State = Completed + CurrentMissionID = None + Broadcast
□ FailMission → State = Failed + Broadcast
✅ تست‌های فلوی کامل
□ M1 رو Start کن → توی Tablet با 🔃 نمایش داده بشه
□ M1 رو Complete کن → توی Tablet با ✅ نمایش داده بشه
□ M2 خودکار Unlock بشه → توی Tablet از 🔒 به ⭐
□ M2 خودکار Start بشه → توی Tablet با 🔃 + بخش بالایی M2
□ Objectiveها با Completed شدن → Mission خودکار Complete بشه
✅ تست‌های Edge Case
□ CompleteMission با یه Mission ناموجود → Success = false
□ AutoUnlockNextMission بدون RequiredMissionID → هیچی Unlock نشه
□ StartMission روی Mission قفل → کار نکنه (State == Available نیست)
۱۳. راهنمای AI دیگر
اگه این سند رو به یه AI دیگه می‌دی، این متن رو هم بفرست:

من یه سیستم Mission در Unreal Engine 5 دارم. سند کاملش رو برای تو فرستادم.

ساختار فعلی:

BP_MissionManager (ActorComponent روی GameMode)

BP_ObjectiveManager (ActorComponent روی GameMode)

BP_TimerManager (ActorComponent روی GameMode)

WB_Tablet (UI که به Eventها گوش می‌ده)

توابع MissionManager: AddMission, GetMissionByID, GetAllMissions, UnlockMission, StartMission, CompleteMission, FailMission, CheckMissionProgress, AutoUnlockNextMission

Event Dispatcherها: OnMissionStarted, OnMissionCompleted, OnMissionFailed, OnMissionUnlocked

متغیرها: AllMissions (Array)، CurrentMissionID (Name)

ارتباطات:

به ObjectiveManager.OnObjectiveChanged گوش می‌ده → CheckMissionProgress

به TimerManager.OnTimerTimeout گوش می‌ده → FailMission

Eventها رو Broadcast می‌کنه → WB_Tablet رفرش می‌شه

نکات حیاتی که یاد گرفتم:

ترتیب Bind مهمه! Bind باید قبل از اولین Broadcast باشه.

OnMissionCompleted باید با BreakStruct.MissionID Broadcast بشه، نه با Output_Get نود Set CurrentMissionID.

StartMission باید Set CurrentMissionID = MissionID داشته باشه.

CompleteMission باید Set CurrentMissionID = None داشته باشه.

توی AutoUnlockNextMission، شرط State == Locked حتماً باید ست شده باشه.

الان می‌خوام [کار بعدی] رو انجام بدم. لطفاً بر اساس این ساختار، قدم‌به‌قدم توضیح بده و منتظر تأیید من بمان.

📌 پایان سند
وضعیت: ✅ کامل و تست‌شده
آخرین آپدیت: شامل تمام Fix ها و راهنمای کامل اتصال به بقیه سیستم‌ها