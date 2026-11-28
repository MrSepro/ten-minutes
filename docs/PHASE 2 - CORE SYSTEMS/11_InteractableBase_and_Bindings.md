# سیستم تعامل عمومی (BP_Interactable_Base) و جدول اتصال
به‌روز: 2026-10-13 · نقشه: `.ai\PROJECT_MAP.md` · تصمیم‌ها: `.ai\DECISIONS.md` (D12 تا D14) · تسک: M1

## هدف
همه‌ی ۵۱ شیء قابل‌تعامل (کلید برق، شیر سوخت، دکمه‌ها، …) یک **منطق مشترک** دارند و هر چه مخصوص خود شیء است (کدام Objective را کامل کند، چه متنی نشان بدهد) در **جدول** نوشته شده، نه در Blueprint. تغییر متن یا اتصال یک شیء = ویرایش یک ردیف جدول.

## ساختار
```
BP_Interact (Interface، دست‌نخورده)
   └─ BP_Interactable_Base  ← تنها منطق تعامل
         ├─ BP_Breaker, BP_PhaseGauge, BP_LoadTable, BP_MainSwitch, BP_EmergencyExit   (F1)
         ├─ BP_FuelValve, BP_HandValve, BP_HazmatCabinet, BP_LoadProgress, BP_PickupWrench, BP_PressureDisplay (F2)
         ├─ BP_DiagTerminal, BP_DiagButton, BP_RackSocket, BP_SparePart (F3)
         ├─ BP_ConsoleStation, BP_SensorBypass, BP_FinalApprove, BP_DocsShelf, BP_StatusBoard_F4 (F4)
         └─ BP_LaunchButton, BP_AbortButton, BP_CountdownDisplay, BP_ThrustDisplay, BP_StatusBoard_F5 (F5)
```
فرزندان **هیچ منطقی ندارند** (۲۶ BP خالی). بعداً هر پازل فقط تفاوت خودش را override می‌کند.
آسانسور (`BP_Elevator`, `BP_ElevatorButton`, `BP_ElevatorDoor`) هنوز فرزند نیست؛ در E3 تا E5 همراه منطق خودش.

## داده (`/Game/LaunchFacility/Data/`)
| Asset | نقش |
|---|---|
| `S_InteractBinding` | ObjectiveID، PromptKey، SoundKey، bOneShot، Notes |
| `DT_InteractBindings` | ۶۳ ردیف، کلید = نام شیء بدون `INT_` (مثل `F1_Breaker_01`). **۱۹ ردیف PRIMARY دارند** (هر Objective دقیقاً یک شیء اصلی)، بقیه فقط بازخورد |
| `S_InteractText` | Prompt (متن پرامپت) و Done (پیام موفقیت) |
| `DT_InteractText` | ۶۳ ردیف فارسی؛ **اینجا متن را عوض کن** |

## Flow (وقتی بازیکن E می‌زند)
1. `BeginPlay` ← `LoadBinding()`: ردیف اتصال و ردیف متن را با `BindingKey` می‌خواند. اگر ردیف نبود، `bHasBinding=false` و شیء بی‌اثر است.
2. `BP_InteractionComponent` (دست‌نخورده) ← `Interact_Prompt()` ← (true، متن فارسی به‌صورت Name) ← `WP_Interaction` نشان می‌دهد.
3. `Interact(Player)` ← `DoInteract(Player)`: اگر شیء Objective دارد و هنوز استفاده نشده، و **Step آن Objective برابر کوچک‌ترین Step باقی‌مانده** ماموریت فعلی است ← `ObjectiveManager.CompleteObjective` + `ShowSuccess(DoneText)`؛ وگرنه `ShowError("هنوز زود است")`.
4. `bUsed=true` (هر شیء فقط یک‌بار Objective را کامل می‌کند).

## API
| تابع | ورودی ← خروجی |
|---|---|
| `LoadBinding()` | — ← پر کردن `ObjectiveID`، `PromptName`، `DoneText`، `bHasBinding` |
| `DoInteract(Player)` | BP_Player ← — |
| `Interact_Prompt()` (واسط) | — ← (ShowPrompt: bool، Name: متن فارسی) |
| `Can_Interact?()` (واسط) | — ← bool |
متغیرهای قابل‌تنظیم روی هر Actor: `BindingKey`، `BindingTable`، `TextTable` (پیش‌فرض‌ها درست‌اند).

## یک مشکل مهم که پیدا و رفع شد
Actorهای `INT_` فقط یک `Mesh` **خالی** داشتند (مش واقعی Actor جدا با پیشوند `M_` است و ۲ تا ۷۰ cm دورتر). پس Line Trace بازیکن به `INT_` نمی‌خورد و هیچ پرامپتی ظاهر نمی‌شد. راه‌حل: کامپوننت `InteractBox` در Base که فقط کانال Visibility را بلاک می‌کند (بازیکن را متوقف نمی‌کند). **اندازه‌ی پیش‌فرض ۶۰×۶۰×۶۰ سانتی‌متر است؛ بعضی اشیاء بزرگ‌تر یا کوچک‌ترند و باید تنظیم شوند.**

## تست (PIE، 2026-10-13)
| سناریو | نتیجه |
|---|---|
| پرامپت فارسی از جدول | ✅ «کلید فیوز ۱ را وصل کن» |
| فشار زودهنگام (Breaker قبل از LoadTable) | ✅ Objective کامل نشد |
| ترتیب درست | ✅ LoadTable ← Breaker ← MainSwitch |
| **کل بازی: ۱۹ Objective فقط با `Interact` واقعی، بدون Skip** | ✅ M1 تا M5 کامل، `CurrentMissionID=None`، صفحه‌ی Win، Pause |
| دیدن/نشانه‌روی با دوربین واقعی (Line Trace واقعی) | ⏸ تست نشده (کاربر) |
| اندازه‌ی `InteractBox` روی هر شیء | ⏸ تست نشده (کاربر) |

## مشکلات شناخته‌شده
- ۱۵ شیء `INT_` فقط پرامپت دارند و Objective ندارند (وضعیت، تابلو، صندلی). همه‌ی Objectiveهای ۱۹گانه یک شیء اصلی دارند.
- ۷ شیء اضافه در Level هنوز کلاس Base ندارند: ۵ `TargetPoint` (محل‌های MissionArea) و ۳ کلاس آسانسور.
- صدا و رنگ: ستون `SoundKey` پر است ولی هنوز صدایی پخش نمی‌شود (تسک M2).
- `Notes` در جدول اتصال می‌گوید هر ردیف PRIMARY است یا فقط بازخورد.
