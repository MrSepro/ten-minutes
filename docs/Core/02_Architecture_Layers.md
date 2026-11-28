# معماری لایه‌ای بازی (Core/02)
هدف: هر تغییر در **یک نقطه** انجام شود و بقیه‌ی سیستم دست نخورد. این سند می‌گوید هر چیز کجا زندگی می‌کند و برای هر تغییر معمول چه چیزی باید عوض شود.
آخرین به‌روزرسانی: 2026-10-13 · قوانین کاری: `.ai\WORKFLOW.md` · تصمیم‌ها: `.ai\DECISIONS.md`

## ۱. چهار لایه (از پایین به بالا؛ هر لایه فقط به لایه‌ی زیرش وابسته است)
| لایه | چه چیزی | کجا | مثال |
|---|---|---|---|
| ۱ Data | هر چیزی که طراح عوض می‌کند | DataTable / DataAsset در `Content\LaunchFacility\Missions` و `\Data` | `DT_Missions`، `DT_Objectives`، `DT_ObjectiveOrder`، (برنامه‌ریزی‌شده) `DT_ElevatorFloors`، `DT_InteractText`، `DT_Sounds` |
| ۲ Logic | قوانین بازی، بدون دانستن مش و صدا | Component روی GameMode، یا Component مستقل | `BP_MissionManager`، `BP_ObjectiveManager`، `BP_TimerManager`، (برنامه‌ریزی‌شده) `AC_FloorAccess` |
| ۳ Interaction | ارتباط بازیکن با دنیا | Interface `BP_Interact` + کلاس پایه | `BP_Interactable_Base` (برنامه‌ریزی‌شده) و فرزندان نازکش |
| ۴ Presentation | آنچه دیده و شنیده می‌شود | Mesh، متریال، LED، صدا، ویجت | `M_LF_*`، `SM_*`، `WB_*` |
قانون: لایه‌ی ۴ هیچ قانونی نمی‌داند؛ لایه‌ی ۲ هیچ مشی نمی‌شناسد؛ داده‌ی بازی هرگز داخل گراف Blueprint نوشته نمی‌شود.

## ۲. چه الگویی کی؟ (انتخاب بر اساس نیاز، نه عادت)
| وضعیت | الگو |
|---|---|
| ≥۳ شیء با رفتار مشترک | Base class + Child نازک (فرزند فقط تفاوت را override می‌کند) |
| رفتار مستقل از نوع Actor، روی چند Actor | ActorComponent |
| ارتباط بدون شناخت کلاس طرف مقابل | Interface |
| مقدار قابل‌تنظیم (متن، رنگ، صدا، ترتیب، شماره‌ها) | DataTable / DataAsset |
| اطلاع‌رسانی یک‌به‌چند | Event Dispatcher (به‌جای Tick و Polling) |
| منطق خالص بدون state | Function Library |
| فقط یک‌بار استفاده می‌شود | ساده و محلی؛ تعمیم نده (قاعده‌ی سه: بار سوم تعمیم بده) |

## ۳. «اگر X عوض شد، چه چیزی را باید عوض کنم؟»
| تغییر | فقط این را عوض کن | به این دست نزن |
|---|---|---|
| مش یک Prop عوض شد | مش داخل همان BP (یا Asset مش) | منطق، DataTable |
| یک اتاق/Prop جابه‌جا شد | محل Actor در Level | منطق (اتصال با **نام Actor و ID** است، نه مختصات) |
| Puzzle جدید | ردیف جدید در `DT_Objectives` و `DT_ObjectiveOrder` + یک Child از Base | Manager ها |
| ترتیب ماموریت‌ها | ستون `RequiredMissionID` در `DT_Missions` | کد |
| متن/صدا/رنگ | DataTable مربوط | BP |
| قفل بودن طبقه‌ی آسانسور | ردیف همان طبقه در `DT_ElevatorFloors` | BP آسانسور |
| یک مدل بهتر برای Prop | جایگزینی Asset مش با همان Pivot | همه چیز دیگر |

## ۴. قرارداد نام‌ها و پوشه‌ها
- پیشوند: `BP_` Blueprint، `WB_` ویجت اصلی، `WP_` ویجت فرزند، `DT_` DataTable، `DA_` DataAsset، `AC_` ActorComponent، `E_` Enum، `S_` Struct، `M_`/`MI_` متریال، `SM_` StaticMesh، `SW_` صدا.
- پوشه: `Content\LaunchFacility\{Mesh,Material,Textures,Missions,Audio,Maps,Blueprints\{F1..F5,Elevator,Base}}`. سیستم‌های هسته (Mission، Interaction، UI) خارج از LaunchFacility و دست‌نخورده‌اند.
- Actor های Level: `INT_<طبقه>_<نام>` برای تعامل، `TXT_*` برای متن، `LF_*` برای نور.

## ۴.۱ وضعیت امروز در برابر طرح
ساخته‌شده و تست‌شده: Mission/Objective/Timer روی GameMode، داده‌ی ماموریت و ترتیب Objective، Cheat کنسول. هنوز **ساخته نشده** (در Roadmap): `BP_Interactable_Base`، سیستم آسانسور، جدول اتصال تعامل‌ها. ستون‌های این سند درباره‌ی چیزهای «برنامه‌ریزی‌شده» طرح هدف‌اند، نه ادعای وجود.
