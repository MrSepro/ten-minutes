فهرست
نمای کلی سیستم

ساختار داده‌ها

کلاس‌ها و کامپوننت‌ها

جریان کار (Flow)

توابع کلیدی

رویدادها (Delegates)

سیستم Progress Bar ← جدید

نحوه‌ی اتصال اجزا

افزودن مأموریت جدید

باگ‌های رایج و راه‌حل‌ها ← به‌روز شده

دیباگ و تست

🎯 نمای کلی سیستم
سیستم از ۳ کامپوننت اصلی تشکیل شده که روی BP_PlayerMode (GameMode) نصب می‌شن:

text
BP_PlayerMode (GameMode)
   ├── BP_MissionManager  (مدیریت مأموریت‌ها)
   ├── BP_ObjectiveManager (مدیریت اهداف)
   └── BP_TimerManager     (مدیریت تایمر)
ارتباط کلی:

text
[پلیر با یه Objective تعامل می‌کنه]
         ↓
ObjectiveManager → CompleteObjective(ObjectiveID)
         ↓
Broadcast OnObjectiveChanged
         ↓
MissionManager → HandleObjectiveChanged → CheckMissionProgress
         ↓
اگه همه Objectiveها Complete شدن → CompleteMission
         ↓
Broadcast OnMissionCompleted
         ↓
AutoUnlockNextMission → مأموریت بعدی رو Unlock/Start می‌کنه
         ↓
Broadcast OnMissionStarted
         ↓
Tablet UI → Refresh → **آپدیت Progress Bar** ← جدید
📊 ساختار داده‌ها
S_ObjectiveData (ساختار یک هدف)
فیلد	نوع	توضیح
OwningMissionID	Name	ID مأموریتی که این هدف بهش تعلق داره (مثلاً M1_Power)
ObjectiveID	Name	شناسه یکتای هدف (مثلاً M1_GoToPower)
Title	Text	عنوان قابل‌نمایش
Description	Text	توضیحات
Type	Enum E_ObjectiveType	نوع هدف (GoTo, Interact, Collect, ...)
State	Enum E_ObjectiveState	وضعیت فعلی
CurrentProgress	Int	پیشرفت فعلی (برای اهداف شمارشی)
TargetProgress	Int	پیشرفت موردنیاز
IsOptional	Bool	آیا هدف اختیاریه؟
E_ObjectiveState
text
NewEnumerator0 = Inactive
NewEnumerator1 = Active
NewEnumerator2 = Completed
NewEnumerator3 = Failed
S_MissionData
فیلد	نوع	توضیح
MissionID	Name	شناسه یکتا
Title	Text	عنوان
Description	Text	توضیحات
State	Enum E_MissionState	وضعیت فعلی
ObjectiveIDs	Array of Name	لیست ID هدف‌ها
RequiredMissionID	Name	مأموریتی که باید Complete بشه تا این Unlock بشه
TimeLimit	Float	محدودیت زمانی (0 = بدون محدودیت)
bIsMainMission	Bool	آیا مأموریت اصلیه؟
E_MissionState
text
NewEnumerator0 = Locked
NewEnumerator1 = Available
NewEnumerator2 = Active
NewEnumerator3 = Completed
NewEnumerator4 = Failed
🧩 کلاس‌ها و کامپوننت‌ها
۱. BP_PlayerMode (GameMode)
مسئولیت‌ها:

نصب کامپوننت‌های Manager

راه‌اندازی اولیه‌ی مأموریت‌ها و اهداف در BeginPlay

اتصال Bind بین رویدادها

مدیریت تایمر بازی

۲. BP_MissionManager (ActorComponent)
متغیرها:

AllMissions: Array<S_MissionData>

CurrentMissionID: Name

AllCompleted: Bool

AnyFailed: Bool

FoundIndex: Int

Success: Bool

Total Count: Int ← جدید (برای Progress)

Completed Count: Int ← جدید (برای Progress)

Percent: Double ← جدید (برای Progress)

توابع اصلی:

AddMission, GetMissionByID, StartMission, CompleteMission, FailMission
همون‌طور که قبلاً بودن.

CheckMissionProgress(MissionID) — قلب سیستم
بدون تغییر در منطق، ولی یادآوری نکته‌ی حیاتی:

⚠️ توی مرحله‌ی Found == false، مقدار AllCompleted حتماً باید false بشه (نه true!).

AutoUnlockNextMission(MissionID) — بدون تغییر
⚠️ MissionID ورودی این تابع باید از ورودی تابع CompleteMission گرفته بشه، نه از BreakStruct.

🆕 GetMissionProgress(MissionID: Name) → (Percent: Double, CompletedCount: Int, TotalCount: Int)
تابع جدید برای محاسبه‌ی Progress مأموریت:

text
[FunctionEntry(MissionID)]
    ↓
[GetMissionByID(MissionID)]
    ↓
[Branch: Found?]
    false → [Return (Percent=0.0, CompletedCount=0, TotalCount=0)]
    true  ↓
[BreakStruct → ObjectiveIDs]
    ↓
[Array Length] → TotalCount
    ↓
[Branch: TotalCount > 0?]
    false → [Return (Percent=0.0, CompletedCount=0, TotalCount=TotalCount)]
    true  ↓
[Set Completed Count = 0]
    ↓
[ForEachLoop روی ObjectiveIDs]
    LoopBody:
        [GetGameMode → Cast to BP_PlayerMode]
        ↓
        [Get ObjectiveManager]
        ↓
        [GetObjectiveByID(ArrayElement)]
        ↓
        [Branch: Found?]
            true:
                [BreakStruct → State]
                ↓
                [EnumEquality: State == NewEnumerator2 (Completed)?]
                    true → [Completed Count = Completed Count + 1]
                    false → skip
            false → skip
    ↓
    Completed:
    ↓
[Conv_IntToDouble(Completed Count)] → ┐
                                        ├→ [Divide (Double)] → [Set Percent]
[Conv_IntToDouble(Total Count)]     → ┘
    ↓
[Return (Percent, CompletedCount, TotalCount)]
🔴 نکته حیاتی: حتماً از Divide_DoubleDouble استفاده کن، نه Divide_IntInt.
توی Integer Division، 1 ÷ 2 = 0 میشه (نه 0.5). پس برای Progress Bar که درصد می‌خواد، باید هر دو عدد رو به Double تبدیل کنی قبل از تقسیم.

۳. BP_ObjectiveManager (ActorComponent)
بدون تغییر.

🔄 جریان کار
جریان کامل
text
┌─────────────────────────────────────────────────────────┐
│ BeginPlay (BP_PlayerMode)                              │
├─────────────────────────────────────────────────────────┤
│ 1. StartTimer()                                         │
│ 2. AddMission(M1) ... AddMission(M5)                    │
│ 3. StartMission("M1_Power")     → CurrentMissionID = M1 │
│ 4. AddObjective × 10 (همه‌ی Objectiveهای M1-M5)          │
└─────────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────────┐
│ CompleteObjective("M1_GoToPower")                       │
│   → Broadcast OnObjectiveChanged                        │
│        ↓                                                │
│   MissionManager.CheckMissionProgress("M1_Power")       │
│   → AllCompleted = false                                │
│        ↓                                                │
│   Tablet → HandleObjectiveChangedForProgress           │
│        ↓                                                │
│   RefreshMissionDisplay → GetMissionProgress            │
│   → Percent = 1/2 = 0.5 ✅                             │
│   → SetProgressBar.Percent = 0.5                       │
└─────────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────────┐
│ CompleteObjective("M1_FindFuse")                        │
│   → CheckMissionProgress → AllCompleted = true          │
│   → CompleteMission("M1_Power")                         │
│   → Broadcast OnMissionCompleted                        │
│   → AutoUnlockNextMission → M2 Unlock + Start           │
│   → Broadcast OnMissionStarted                          │
│        ↓                                                │
│   Tablet → RefreshMissionDisplay                        │
│   → CurrentMissionID = M2_Fuel                          │
│   → GetMissionProgress → Percent = 0/2 = 0.0 ✅        │
└─────────────────────────────────────────────────────────┘
🔔 رویدادها (Delegates)
بدون تغییر. رویدادها همون‌قبلی‌ها هستن:

BP_ObjectiveManager:
OnObjectiveAdded(ObjectiveID)

OnObjectiveChanged(ObjectiveID, NewState) ← مهم‌ترین

OnObjectiveProgress(ObjectiveID, Current, Target)

BP_MissionManager:
OnMissionUnlocked(MissionID)

OnMissionStarted(MissionID)

OnMissionCompleted(MissionID)

OnMissionFailed(MissionID)

🆕 سیستم Progress Bar
معماری کلی
text
[MissionManager.GetMissionProgress(MissionID)]
        ↓ (Percent, CompletedCount, TotalCount)
[WB_Tablet.RefreshMissionDisplay]
        ↓
[MissionProgressBar.SetPercent(Percent)]
Bindها در WB_Tablet.Construct
توی Event Construct تبلت، این چهار Bind باید باشن:

text
[Event Construct]
    ↓
[GetGameMode → Cast to BP_PlayerMode]
    ↓
[Get MissionManager / ObjectiveManager]
    ↓
[Bind OnMissionStarted]    → HandleMissionStarted    → RefreshMissionDisplay
[Bind OnMissionCompleted]  → HandleMissionCompleted  → RefreshMissionDisplay
[Bind OnMissionUnlocked]   → HandleMissionUnlocked   → RefreshMissionDisplay
[Bind OnObjectiveChanged]  → HandleObjectiveChangedForProgress → RefreshMissionDisplay
    ↓
[RefreshMissionDisplay]  ← یک‌بار هم مستقیم صدا بزن
⚠️ نکته: اسم HandleObjectiveChangedForProgress رو بدون فاصله در آخر بذار.

تابع RefreshMissionDisplay (نسخه‌ی نهایی)
text
[FunctionEntry]
    ↓
[IsValid(MissionManagerRef)]
    ↓
[GetMissionByID(CurrentMissionID)]
    ↓
[Branch: Found?]

true:
    [SetText MissionTitle = BreakStruct.Title]
    ↓
    [SetText MissionDescription = BreakStruct.Description]
    ↓
    [MissionManagerRef → GetMissionProgress(CurrentMissionID)]
        ↓ (then)
    [Set ProgressBar.Percent = GetMissionProgress.Percent]
        ↓
    [ClearChildren(MissionsScrollBox)]
        ↓
    [ForEachLoop روی AllMissions → ساخت WB_MissionItem]
    
false:
    [SetText MissionTitle = "بدون ماموریت"]
    ↓
    [SetText MissionDescription = "ماموریت فعال نیست"]
    ↓
    [Set ProgressBar.Percent = 0.0]
        ↓
    [ClearChildren(MissionsScrollBox)]
        ↓
    [ForEachLoop روی AllMissions → ساخت WB_MissionItem]
تنظیمات Progress Bar توی Designer
پراپرتی	مقدار
Name	MissionProgressBar
Percent	0.0
Bar Fill Type	Left to Right
Fill Color and Opacity	سبز یا رنگ دلخواه
🔴 باگ کلیدی Progress Bar
علت: استفاده از Divide_IntInt به جای Divide_DoubleDouble در GetMissionProgress.

نتیجه:

1 ÷ 2 = 0 (باید 0.5 باشه)

Progress Bar همیشه 0.0 یا 1.0 می‌مونه

راه‌حل: قبل از Divide، هر دو عدد رو با Conv_IntToDouble به Double تبدیل کن.

🔗 نحوه‌ی اتصال اجزا
قدم ۱: نصب کامپوننت‌ها روی BP_PlayerMode
سه کامپوننت: MissionManager, ObjectiveManager, TimerManager.

قدم ۲: Bind در BP_MissionManager.BeginPlay
text
Event BeginPlay
    ↓
Get GameMode → Cast to BP_PlayerMode
    ↓
Get ObjectiveManager
    ↓
[Bind Event to OnObjectiveChanged]
    self ← ObjectiveManager
    Delegate ← HandleObjectiveChanged
    ↓
HandleObjectiveChanged(ObjectiveID, NewState):
    ↓
    [Branch: CurrentMissionID != None]
        true → CheckMissionProgress(CurrentMissionID)
قدم ۳: Bind در WB_Tablet.Construct
طبق بخش سیستم Progress Bar.

قدم ۴ و ۵
بدون تغییر.

➕ افزودن مأموریت جدید
برای اضافه کردن مأموریت M6:

MakeStruct میژن جدید:

text
MissionID = "M6_NewMission"
State = NewEnumerator0 (Locked)
ObjectiveIDs = ["M6_Obj1", "M6_Obj2"]
RequiredMissionID = "M5_Launch"
AddMission(M6) توی BeginPlay (قبل از StartMission M1).

AddObjective برای هر هدف:

text
OwningMissionID = "M6_NewMission"
ObjectiveID = "M6_Obj1"
State = NewEnumerator1 (Active)
RequiredMissionID مأموریت M6 رو روی مأموریت قبلی ست کن.

نکته: سیستم خودکار Unlock می‌کنه. Progress Bar هم خودکار آپدیت می‌شه چون GetMissionProgress از ObjectiveIDs می‌خونه.

⚠️ باگ‌های رایج و راه‌حل‌ها
🔴 باگ ۱: AllCompleted = true اشتباه در CheckMissionProgress
توی IfThenElse_1.else (وقتی Objective پیدا نشد)، مقدار AllCompleted باید false باشه، نه true.

🔴 باگ ۲: MissionID اشتباه در AutoUnlockNextMission
ورودی این تابع نباید از BreakStruct.MissionID بیاد. باید از پارامتر ورودی CompleteMission بیاد.

🔴 باگ ۳: IDهای ناهماهنگ بین MakeArray و AddObjective
هر ObjectiveID توی Mission.ObjectiveIDs باید دقیقاً با یه AddObjective هم‌خوان باشه.

🔴 باگ ۴: Bind نکردن OnObjectiveChanged
اگه MissionManager به OnObjectiveChanged گوش نده، CheckMissionProgress هیچ‌وقت اجرا نمی‌شه.

🔴 باگ ۵: صدا زدن AutoUnlockNextMission از چند جا
هم توی CompleteMission و هم توی HandleMissionCompleted → دوبار اجرا. یکیش رو حذف کن.

🔴 باگ ۶ (جدید): Progress Bar همیشه 0.0 می‌مونه
علت: استفاده از Divide_IntInt به جای Divide_DoubleDouble.
راه‌حل: هر دو عدد رو با Conv_IntToDouble به Double تبدیل کن قبل از Divide.

🔴 باگ ۷ (جدید): HandleObjectiveChangedForProgress با فاصله در آخر
علت: اگه اسم CustomEvent فاصله اضافه داشته باشه، ممکنه Bind درست کار نکنه.
راه‌حل: اسم رو HandleObjectiveChangedForProgress (بدون فاصله) کن.

🔴 باگ ۸ (جدید): RefreshMissionDisplay بعد از GetMissionProgress خطا می‌خوره
علت: ممکنه Found = false بشه یا MissionManagerRef معتبر نباشه.
راه‌حل: توی RefreshMissionDisplay، قبل از همه چیز IsValid بزن، و اگه CurrentMissionID = None بود، مستقیم Return.

🟡 نکته: String Concatenation در Blueprint
"متن" + Variable کار نمی‌کنه. باید از Append استفاده کنی.

🟡 نکته: Conv_NameToString برای نمایش Name
اگه ObjectiveID یا MissionID (نوع Name) رو به Append وصل کنی، خالی چاپ می‌شه. اول باید با Conv_NameToString به String تبدیلش کنی.

🟡 نکته: ErrorType=1 روی Bindها
اگه ErrorType=1 دیدی (حتی با پین‌های وصل)، Refresh Node بزن یا Recreate کن.

🐛 دیباگ و تست
پرینت‌های کلیدی
کجا	PrintString
BP_ObjectiveManager.CompleteObjective	"✅ CompleteObjective: " + Conv_NameToString(ObjectiveID)
BP_MissionManager.CheckMissionProgress (شروع)	"🔍 CheckMissionProgress: " + Conv_NameToString(MissionID)
BP_MissionManager.CompleteMission (قبل از Broadcast)	"📢 Broadcasting OnMissionCompleted: " + Conv_NameToString(MissionID)
BP_MissionManager.AutoUnlockNextMission (Match)	"✨ MATCH! Unlocking: " + Conv_NameToString(BreakStruct_0.MissionID)
WB_Tablet.HandleObjectiveChangedForProgress	"🔥 HandleObjectiveChangedForProgress FIRED"
WB_Tablet.RefreshMissionDisplay (ابتدای تابع)	"🔄 RefreshMissionDisplay FIRED"
WB_Tablet.RefreshMissionDisplay (بعد از GetMissionProgress)	"📊 Percent = " + Conv_FloatToString(Percent)
تست گام‌به‌گام
تست Objective تنها: فقط AddObjective و CompleteObjective. ببین OnObjectiveChanged Broadcast می‌شه.

تست Mission تنها: AddMission + StartMission + AddObjective + CompleteObjective.

تست زنجیره: دو تا Objective برای M1 → دونه‌دونه Complete کن → M1 Complete، M2 Unlock.

تست Progress: بعد از Complete اولی، Percent باید 0.5 باشه.

تست کامل: کل BeginPlay و دیدن Unlock مأموریت‌ها.

چک‌لیست خطاهای رایج
مشکل	علت	راه‌حل
مأموریت فوراً Complete می‌شه	AllCompleted = true اشتباه	مقدار رو false کن
کرش Array[-1] توی AutoUnlock	MissionID = None	از FunctionEntry بگیر
مأموریت هرگز Complete نمی‌شه	IDها ناهماهنگ	MakeArray رو با AddObjectiveها هم‌خوان کن
Bind کار نمی‌کنه	ErrorType=1 cache	Refresh Node یا Recompile
PrintString مقدار نشون نمی‌ده	String concatenation	از Append استفاده کن
Name خالی چاپ می‌شه	Conv_NameToString نذاشتی	اول تبدیل کن به String
Progress Bar همیشه 0.0	Divide_IntInt	Conv_IntToDouble + Divide
Progress Bar بعد از Complete دوم آپدیت نمی‌شه	Bind OnObjectiveChanged نیست	Bind رو چک کن
📋 خلاصه‌ی معماری
text
┌────────────────────────────────────────────────────────────┐
│                      BP_PlayerMode                          │
│  ┌────────────────┐  ┌─────────────────┐  ┌──────────────┐ │
│  │ MissionManager │  │ ObjectiveManager│  │ TimerManager │ │
│  │                │  │                 │  │              │ │
│  │ AllMissions[]  │  │ AllObjectives[] │  │ RemainingTime│ │
│  │ CurrentID      │  │                 │  │              │ │
│  │ GetMissionProg │  │ CompleteObj()   │  │              │ │
│  └───────┬────────┘  └────────┬────────┘  └──────────────┘ │
│          │                    │                             │
│          │  Bind              │  Broadcast                  │
│          │ ◄──────────────────┘                             │
│          │   OnObjectiveChanged                             │
│          │                                                  │
│  ┌───────▼─────────────────────────────────────────────┐   │
│  │ HandleObjectiveChanged → CheckMissionProgress       │   │
│  │   ↓                                                  │   │
│  │ اگه AllCompleted → CompleteMission → Broadcast      │   │
│  │   OnMissionCompleted → AutoUnlockNextMission        │   │
│  └─────────────────────────────────────────────────────┘   │
└────────────────────────────────────────────────────────────┘
                            │
                            ▼
                    ┌───────────────────────────┐
                    │       WB_Tablet           │
                    │                           │
                    │ Bind:                     │
                    │ - OnMissionStarted   ─┐   │
                    │ - OnMissionCompleted ─┤   │
                    │ - OnMissionUnlocked  ─┼─► RefreshMissionDisplay
                    │ - OnObjectiveChanged ─┘   │
                    │                           │
                    │ RefreshMissionDisplay:    │
                    │  - Set Title/Desc         │
                    │  - GetMissionProgress     │
                    │  - SetProgressBar.Percent │
                    │  - Rebuild Mission List   │
                    └───────────────────────────┘
📝 نتیجه‌گیری
این سیستم با معماری Event-Driven کار می‌کنه:

Objectiveها واحدهای کوچیک کار هستن

Missionها مجموعه‌ای از Objectiveها

Delegates ارتباط یک‌طرفه بین کامپوننت‌ها

AutoUnlock مأموریت بعدی رو خودکار باز می‌کنه

Progress Bar به‌صورت Real-time آپدیت می‌شه

UI (Tablet) فقط به Delegates گوش می‌ده

🆕 نسخه‌ی 2.0 چه چیزهایی اضافه شد:
تابع GetMissionProgress برای محاسبه‌ی درصد پیشرفت

Progress Bar توی Tablet UI

Bindهای جدید در WB_Tablet.Construct

رفع باگ Divide_IntInt → Divide_DoubleDouble

اضافه شدن Total Count, Completed Count, Percent به متغیرهای MissionManager


🆕 نسخه‌ی 3.0 (2026-10-12) — ترتیب مرحله‌ای هدف‌ها:
- جدول `DT_ObjectiveOrder` (ساختار `S_ObjectiveOrder{Step:int}`، کلید ردیف = ObjectiveID) در `/Game/LaunchFacility/Missions`.
- `CompleteObjective` بعد از Completed کردن هدف، `ComputeMinPendingStep(MissionID)` را صدا می‌زند (کمترین Step بین هدف‌های Completed‌نشده‌ی همان ماموریت) و فقط هدف‌های Inactive با همان Step را Active می‌کند. هدف‌های هم‌Step موازی‌اند.
- توابع جدید در BP_ObjectiveManager: `GetObjectiveStep(ObjectiveID)->Step` (۰ اگر ردیف نباشد)، `ComputeMinPendingStep(MissionID)->MinPending`. متغیرها: OrderTable، MinStep، DoneState.
- ⚠ تست PIE هنوز تأیید نشده: در اجرای اول جدول Order در runtime خالی بود (۴۸۲ خطای Failed to resolve the table input). رفع: Default روی پین DataTable نودهای Get Data Table Row.
- هدف جدید = یک ردیف جدید در DT_ObjectiveOrder (و State=Active فقط برای اولین Step در DT_Objectives).

---
## تغییرات 2026-10-13: نمایش Objective در Tablet
- **مشکل:** تب Objectives خالی بود (۰ کارت در شروع)، و بعد از تغییر ماموریت یا Objective درست به‌روز نمی‌شد.
- **علت‌ها:** (۱) `Delay` بین `RefreshMissionDisplay` و `RefreshObjectives` در `HandleMissionStarted` و `HandleObjectiveChangedForProgress` با هر Broadcast جدید ریست می‌شد و اجرا نمی‌شد. (۲) Tablet دیرتر از شروع ماموریت اول ساخته می‌شود و `OnMissionStarted` را از دست می‌داد.
- **اصلاح در `WB_Tablet`:** Delayها حذف شدند؛ `RefreshObjectives` مستقیم صدا زده می‌شود. به `HandleMissionCompleted` و `HandleMissionUnlocked` هم اضافه شد. تابع جدید `SyncFromManagers()` (ماموریت فعلی را از `MissionManagerRef` می‌خواند ← `RefreshMissionDisplay` ← `RefreshObjectives`) در پایان `Construct` صدا زده می‌شود.
- **رفتار:** تب Objectives همه‌ی Objectiveهای ماموریت فعلی را نشان می‌دهد (فعال/غیرفعال/کامل با آیکن و رنگ `WB_ObjectiveItem`). در M2 چهار کارت، در M4 چهار کارت.
- **تست PIE:** شروع ۳، Skip به M2 → ۴، Complete یک Objective → ۴، Skip به M4 → ۴.
