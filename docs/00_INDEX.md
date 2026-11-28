# نقشه‌ی اسناد پروژه (00_INDEX)
آخرین به‌روزرسانی: 2026-11-23 · برای تغییر یا فهمیدن «کدام بخش چه می‌کند» از اینجا شروع کن. ساختار سلسله‌مراتبی است: بالا = کلی، پایین = جزئی.

## سطح ۰ — کل بازی و معماری
| سند | محتوا |
|---|---|
| `Core\01_GameModeSystem.md` | معماری GameMode و ارتباط Managerها |
| `Core\02_Architecture_Layers.md` | چهار لایه (Data/Logic/Interaction/Presentation)، الگوها، «اگر X عوض شد چه کنم» |
| `PHASE 4 - MISSION IMPLEMENTATION\00_Roadmap.md` | نقشه‌ی راه MS1/MS2/MS3، تقسیم 🤖/👤، ریسک‌ها |
| `PHASE 4 - MISSION IMPLEMENTATION\01_G1_W1_Interaction_and_Launch.md` | G1 اتصال ۶۸ شیء تعاملی + W1 پرتاب راکت و Win؛ تست‌ها و نحوه‌ی تغییر |
| `PHASE 4 - MISSION IMPLEMENTATION\02_P2_Fuel_Puzzle.md` | پازل سوخت‌گیری طبقه ۲: قوانین، فایل‌ها، چطور تغییرش بدهم، تست |
| `PHASE 4 - MISSION IMPLEMENTATION\03_P1_Power_Puzzle.md` | پازل برق طبقه ۱ + معماری مشترک پازل‌ها (BP_PuzzleLogic / BP_PuzzleObject) |
| `PHASE 4 - MISSION IMPLEMENTATION\04_P3_Repair_Puzzle.md` | پازل تعمیر طبقه ۳: ترمینال، قطعه، شکاف رک، تست |
| `PHASE 4 - MISSION IMPLEMENTATION\05_P4_Control_Puzzle.md` | پازل کنترل طبقه ۴: کنسول‌ها، حسگر ناهمخوان، تأیید نهایی |
| `PHASE 4 - MISSION IMPLEMENTATION\06_P5_Launch_Puzzle.md` | پازل پرتاب طبقه ۵: ARM، چک‌لیست، احتراق، تراست، رهاسازی |
| `PHASE 4 - MISSION IMPLEMENTATION\07_Full_Journey_Test.md` | تست بازی پیوسته F1 تا Win با آسانسور: چه تست شد و چه نشد |
| `PHASE 4 - MISSION IMPLEMENTATION\08_Bug_and_Idea_List.md` | فهرست باگ/ریسک/ایده با وضعیت اثبات هر مورد |
| `TaskList Project.txt` | چک‌لیست اصلی فازها (قدیمی؛ منبع تسک‌های روزانه: لیست Mini App) |
| `PHASE 10 - FINAL BUILD\01_Build_and_Release.md` | بیلد Shipping، نام/آیکون/نسخهٔ خروجی، پچ اطلاعات exe، زیپ و چکسام، اعداد پرفورمنس و چک‌لیست تحویل |

## سطح ۱ — سیستم‌ها
| پوشه | سیستم‌ها |
|---|---|
| `PHASE 2 - CORE SYSTEMS` | Pause، StartMenu، Settings، Notification، **Interaction (05)**، **Objective (06)**، **Mission (07)**، **Timer (08)**، GameReset |
| `PHASE 3 - GRAYBOX LEVEL` | محیط ۵ طبقه، Emptyها، BPهای تعامل، ماموریت‌ها، اتاق‌ها (`Rooms\`)، **07_UE_Status = وضعیت واقعی UE** |
| `PHASE 5 - UI-UX` | Pause/Start/Settings/Notification/FinalResult UI |
| `PHASE 4 - MISSION IMPLEMENTATION` | اجرای ماموریت‌ها (آسانسور، پازل‌ها) — در دست ساخت؛ هر سیستم یک سند `NN_Name.md` |
| `PHASE 6..9` | هنوز خالی (محیط، صدا/VFX، صیقل، QA) |
| `PHASE 10 - FINAL BUILD` | **01_Build_and_Release** (نسخهٔ ۱.۰.۰ ساخته و بسته‌بندی شد) |

## سطح ۲ — مرجع فنی برای agent (فشرده، انگلیسی)
`.ai\PROJECT_MAP.md` (BPها، APIها، DataTableها) · `.ai\SYSTEMS\*.md` · `.ai\DECISIONS.md` · `.ai\WORKFLOW.md` (قرارداد کاری) · `.ai\LEARNINGS.md` · `.ai\TOOLS\`

## قالب هر سند سیستم
هدف / فایل‌ها / API (ورودی-خروجی) / نحوه استفاده / Flow / وابستگی‌ها / مشکلات و رفع / تست / **تغییرات (changelog پایین سند)**.

## قانون به‌روزرسانی
هر تسک سند سیستم خودش + PROJECT_MAP + (اگر سند جدید) همین فهرست را در همان تسک به‌روز می‌کند.
