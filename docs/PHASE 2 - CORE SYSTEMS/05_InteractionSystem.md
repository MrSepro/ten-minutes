================================================================================
                    INTERACTION SYSTEM - DOCUMENTATION
                    پروژه: بازی فضایی/صنعتی 10 دقیقه‌ای
                    موتور: Unreal Engine 5
================================================================================

تاریخ ساخت: 2026/09/15
آخرین آپدیت: 2026/09/15
وضعیت: ✅ کامل و تست‌شده

================================================================================
                            🎯 این سیستم چیه؟
================================================================================

سیستم Interaction اجازه می‌دهد بازیکن با Actorهای قابل تعامل ارتباط برقرار کند.

فرآیند:
1. بازیکن به Actor قابل تعامل نگاه می‌کند → Line Trace
2. Actor قابل تعامل است؟ → Interface چک می‌شود
3. Prompt "Press E" ظاهر می‌شود → Widget
4. Actor با Outline نارنجی Highlight می‌شود → Post Process Material
5. بازیکن کلید E را می‌زند → Interact اجرا می‌شود

این سیستم شامل ۴ بخش است:
- I_Interactable (Interface)
- Interaction Component (ActorComponent)
- Interaction Prompt (Widget)
- Highlight System (Post Process Material)

================================================================================
                            📁 ساختار فایل‌ها
================================================================================

Content/
├── Interaction/
│   ├── Interface/
│   │   └── BP_Interact               (Blueprint Interface)
│   ├── Components/
│   │   └── BP_InteractionComponent   (ActorComponent)
│   ├── Materials/
│   │   └── M_Highlight               (Post Process Material)
│   ├── Actors/
│   │   └── BP_TestInteractable       (Actor تستی)
│   └── Prompts/
│
├── UI/
│   ├── HUD/
│   │   └── WB_PlayerHud              (User Widget - شامل WP_Interaction)
│   └── Widgets/
│       └── WP_Interaction            (User Widget - Prompt)
│
└── Core/
    └── Player/
        └── BP_Player                 (Character)

================================================================================
                    🔌 Interface: BP_Interact
================================================================================

مسیر: /Game/Interaction/Interface/BP_Interact
نوع: Blueprint Interface

توابع:

1. Can_Interact?
   - Inputs:  (هیچی)
   - Outputs: CanInteract? (Boolean)

2. Interact
   - Inputs:  Player (Actor Object Reference)
   - Outputs: (هیچی)

3. Interact_Prompt
   - Inputs:  (هیچی)
   - Outputs: ShowPrompt? (Boolean), Name (Name)

⚠️ نکته: خروجی Interact_Prompt از نوع Name است، نه Text.

================================================================================
                🔧 BP_InteractionComponent - ActorComponent
================================================================================

نوع: ActorComponent
مسیر: Content/Interaction/Components/BP_InteractionComponent
نصب روی: BP_Player

این Component منطق Interaction را از BP_Player جدا کرده و قابل استفاده
مجدد روی هر Actor دیگری است.

================================================================================
                            📌 متغیرها
================================================================================

| نام                    | نوع               | پیش‌فرض | توضیح                        |
|-----------------------|-------------------|---------|------------------------------|
| CameraComponent       | Camera Component  | None    | از BP_Player ست می‌شود       |
| InteractionTraceLength| Float             | 200.0   | طول Line Trace               |
| CanInteract?          | Boolean           | false   | آیا می‌تواند تعامل کند       |
| ShowPrompt?           | Boolean           | false   | آیا Prompt نمایش داده شود    |
| InteractHitActor      | Actor             | None    | Actor قابل تعامل فعلی        |
| InteractPrompt        | Name              | None    | متن Prompt فعلی              |
| LastHighlightedActor  | Actor             | None    | Actor قبلی که Highlight شده  |

نکته: InteractionTraceLength باید Instance Editable باشد.

================================================================================
                            📚 توابع
================================================================================

┌────────────────────────────────────────────────────────────────────────┐
│ 1. UpdateInteractionTrace                                              │
├────────────────────────────────────────────────────────────────────────┤
│ Inputs:  (هیچی)                                                        │
│ Outputs: (هیچی)                                                        │
│                                                                        │
│ هر فریم از Event Tick صدا زده می‌شود:                                  │
│                                                                        │
│  1. Is Valid? CameraComponent → اگر نه، Return                         │
│  2. SetHighlight (LastHighlightedActor, false)  ← خاموش کردن قبلی      │
│  3. Camera Location + Forward Vector × TraceLength                     │
│  4. LineTraceSingle (Channel: Visibility, DrawDebug: None)             │
│  5. BreakHitResult → HitActor                                          │
│  6. Set InteractHitActor = HitActor                                    │
│  7. DoesImplementInterface (BP_Interact) روی HitActor؟                 │
│     ├─ True:                                                           │
│     │    - ActorHasTag "NoHighlight"؟                                  │
│     │       ├─ True  → (Highlight نمی‌شود)                             │
│     │       └─ False → SetHighlight (HitActor, true)                   │
│     │                 Set LastHighlightedActor = HitActor              │
│     │    - Can_Interact? Message → Set CanInteract?                    │
│     │    - Interact_Prompt Message → Set ShowPrompt? + Set InteractPrompt│
│     │                                                                  │
│     └─ False:                                                          │
│          - Set InteractHitActor = None                                 │
│          - Set CanInteract? = false                                    │
│          - Set ShowPrompt? = false                                     │
│          - Set InteractPrompt = None                                   │
│          - Set LastHighlightedActor = None                             │
└────────────────────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────────────────┐
│ 2. TryInteract                                                         │
├────────────────────────────────────────────────────────────────────────┤
│ Inputs:  (هیچی)                                                        │
│ Outputs: (هیچی)                                                        │
│                                                                        │
│ وقتی کلید E زده می‌شود:                                                │
│                                                                        │
│  1. Branch (CanInteract? AND IsValid(InteractHitActor))                │
│     ├─ False → Return                                                  │
│     └─ True:                                                           │
│          - Interact Message روی InteractHitActor (Player = GetOwner)   │
│          - UpdateInteractionTrace (آپدیت مجدد)                          │
└────────────────────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────────────────┐
│ 3. SetHighlight                                                        │
├────────────────────────────────────────────────────────────────────────┤
│ Inputs:  TargetActor (Actor), bEnable (Boolean)                        │
│ Outputs: (هیچی)                                                        │
│                                                                        │
│  1. Is Valid? TargetActor → اگر نه، Return                             │
│  2. Get Components by Class (PrimitiveComponent)                       │
│  3. For Each Loop:                                                     │
│       - Set Render Custom Depth (Target=ArrayElem, Value=bEnable)     │
│       - Set Custom Depth Stencil Value (Target=ArrayElem, Value=1)    │
└────────────────────────────────────────────────────────────────────────┘

================================================================================
                    🎨 Material: M_Highlight
================================================================================

مسیر: /Game/Interaction/Materials/M_Highlight
نوع: Post Process Material

تنظیمات:
- Material Domain: Post Process
- Blend Mode: Translucent
- Shading Model: Default Lit

گراف (HLSL Custom Node):

  Custom Node تنظیمات:
  - Description: Outline
  - Output Type: CMOT Float 3
  
  کد HLSL:
  
  float2 uv = GetDefaultSceneTextureUV(Parameters, 14);
  float2 pixelSize = View.ViewSizeAndInvSize.zw;
  float thickness = 1.5;
  
  float center = SceneTextureLookup(uv, 25, false).r;
  float up = SceneTextureLookup(uv + float2(0, pixelSize.y * thickness), 25, false).r;
  float down = SceneTextureLookup(uv - float2(0, pixelSize.y * thickness), 25, false).r;
  float left = SceneTextureLookup(uv - float2(pixelSize.x * thickness, 0), 25, false).r;
  float right = SceneTextureLookup(uv + float2(pixelSize.x * thickness, 0), 25, false).r;
  
  float sum = up + down + left + right;
  float outline = saturate(sum - center * 4.0);
  
  return outline * float3(1.0, 0.5, 0.0);  ← رنگ نارنجی
  
  نکته: thickness = ضخامت Outline (1.0 = باریک، 3.0 = ضخیم)
  
  نکته: float3(1.0, 0.5, 0.0) = رنگ نارنجی. برای رنگ‌های دیگر:
  - 🔴 قرمز:    float3(1.0, 0.0, 0.0)
  - 🟡 زرد:     float3(1.0, 1.0, 0.0)
  - 🟢 سبز:     float3(0.0, 1.0, 0.0)
  - 🔵 آبی:     float3(0.0, 0.5, 1.0)
  - ⚪ سفید:    float3(1.0, 1.0, 1.0)
  - 🟣 بنفش:    float3(0.8, 0.2, 1.0)

اتصال به Output:
- خروجی Custom Node ← A نود Add
- SceneTexture:PostProcessInput0 → Component Mask (RGB) ← B نود Add
- خروجی Add ← Emissive Color

================================================================================
                    🎬 Post Process Volume
================================================================================

در Level اصلی بازی:

1. یک PostProcessVolume بگذار
2. Infinite Extent (Unbound) = ✅
3. Rendering Features → Post Process Materials → + 
4. Index [0] → M_Highlight
5. Weight = 1.0

تنظیمات Project Settings:
- Edit → Project Settings → Rendering → Postprocessing
- Custom Depth-Stencil Pass = Enabled with Stencil

================================================================================
                    🎨 Widget: WP_Interaction
================================================================================

مسیر: /Game/UI/Widgets/WP_Interaction
Parent: User Widget

محتوا:
- Canvas Panel
  - TextBlock (PromptTextBlock)
    - Anchors: Center
    - Position: (0, 80) — کمی پایین‌تر از Crosshair

ساختار واقعی (2026-11): CanvasPanel_41 → IMG_Dot_Filled / IMG_Dot_Stroked / HorizontalBox (InputKey_Background>TextBlock_127 = «E»، Text_Background>TextBlock_59 = متن پرامپت)

تابع:
- Show/Hide Interaction(CanInteract?, ShowPrompt?)
  - اگر CanInteract? و ShowPrompt? هر دو true → نمایش (SetVisibility = SelfHitTestInvisible)
  - در غیر این صورت → مخفی (Collapsed)
  - روی مسیر نمایش: SetText(TextBlock_59, GetText())
- GetText() → Text: از Player Reference → InteractionComponent.InteractPrompt (Name) → To Text
  (نام پرامپت تعاملی‌ها خودش متن فارسی است؛ DT_InteractText در BP_Interactable_Base خوانده می‌شود، نه اینجا)

متغیر:
- Player Reference (BP_Player) — در PreConstruct ست می‌شود
- ItemName (Text) — بی‌استفاده

================================================================================
                    🖥️ HUD: WB_PlayerHud
================================================================================

مسیر: /Game/UI/HUD/WB_PlayerHud
Parent: User Widget

محتوا:
- Canvas Panel
  - WP_Interaction (User Widget)
  - Crosshair (اختیاری)

متغیر:
- WP_Interaction (Object Reference)

================================================================================
                    🎮 BP_Player - اتصالات
================================================================================

Components:
- Character Movement
- FirstPersonCamera
- BP_InteractionComponent (اسم: InteractionComponent)

Variables مرتبط:
| نام              | نوع             | توضیح                    |
|-----------------|-----------------|--------------------------|
| WP_PlayerHUD    | WB_PlayerHud    | مرجع HUD                 |
| FirstPersonCamera| Camera Component| دوربین                    |

Event BeginPlay:
  1. ساخت WP_PlayerHUD و Add to Viewport (تنها نمونه‌ی WP_Interaction داخل HUD است)
  2. InteractionComponent.Set CameraComponent = FirstPersonCamera
  ⚠️ 2026-11-22: زنجیره‌ی اضافی Create WP_Interaction → Set WP_Interaction → Add to Viewport از تابع PlayerHud حذف شد (منبع نمایش دائمی «Text Block»).

Event Tick:
  1. InteractionComponent.UpdateInteractionTrace
  2. Get WP_PlayerHUD → Get WP_Interaction → Show/Hide Interaction
     - CanInteract? ← InteractionComponent.CanInteract?
     - ShowPrompt?  ← InteractionComponent.ShowPrompt?

رویداد IA_Interact (کلید E):
  InteractionComponent.TryInteract

================================================================================
                    💻 نحوه استفاده
================================================================================

### مرحله ۱: ساخت یک Actor قابل تعامل

1. یک Blueprint Class (Actor) بساز
2. BP_Interact را Implement کن
3. سه تابع را پیاده‌سازی کن:
   - Can_Interact?: Return = true
   - Interact: Print String یا منطق دلخواه
   - Interact_Prompt: ShowPrompt? = true, Name = "Press E"
4. یک Static Mesh با Collision (Block Visibility) اضافه کن

### مرحله ۲: غیرفعال کردن Highlight برای یک Actor

1. در Level، روی Actor کلیک کن
2. در پنل Details → Actor → Tags
3. روی + بزن → تایپ کن: "NoHighlight"
4. حالا این Actor Highlight نمی‌شود

### مرحله ۳: تعامل با Actor در بازی

1. Play
2. جلوی Actor برو → Prompt ظاهر می‌شود + Outline نارنجی
3. E بزن → تابع Interact اجرا می‌شود

================================================================================
                    🔗 ارتباط با سیستم‌های دیگر
================================================================================

┌─────────────────────────────────────────────────────────────┐
│ Interaction → Objective                                     │
├─────────────────────────────────────────────────────────────┤
│ در Interact Actor:                                          │
│   ObjectiveManager → UpdateObjectiveProgress                │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│ Interaction → Timer                                         │
├─────────────────────────────────────────────────────────────┤
│ در Interact اشتباه:                                         │
│   TimerManager → ApplyPenalty (30.0)                        │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│ Interaction → Mission                                       │
├─────────────────────────────────────────────────────────────┤
│ در Interact که Mission را کامل می‌کند:                     │
│   MissionManager → CompleteMission                          │
└─────────────────────────────────────────────────────────────┘

================================================================================
                        ⚠️ نکات مهم
================================================================================

1. Interface: خروجی Interact_Prompt از نوع Name است (نه Text)

2. Line Trace Channel: Visibility (TraceTypeQuery2)
   - Actorهای قابل تعامل باید Collision Preset = Block Visibility داشته باشند

3. Line Trace Length: 200 سانتی‌متر (قابل تغییر از Instance Editable)

4. Highlight رنگ: در کد HLSL قابل تغییر

5. Highlight ضخامت: در کد HLSL (متغیر thickness)
   - 1.0 = باریک
   - 1.5 = متوسط
   - 3.0 = ضخیم

6. NoHighlight Tag: برای غیرفعال کردن Highlight روی یک Actor خاص
   - در پنل Details → Actor → Tags
   - تایپ: "NoHighlight"

7. Custom Depth Stencil Value: باید 1 باشد
   - SetHighlight این را در Runtime ست می‌کند

8. Material Domain: باید Post Process باشد (نه Surface)

9. Blend Mode Material: باید Translucent باشد

10. اگر Material خطای HLSL داد:
    - Material Domain = Post Process
    - Material را ببند و دوباره باز کن
    - Apply بزن

================================================================================
                        🧪 تست‌های انجام شده
================================================================================

✅ Line Trace از دوربین
✅ تشخیص Actor قابل تعامل (DoesImplementInterface)
✅ Prompt نمایش داده می‌شود
✅ Prompt با دور شدن مخفی می‌شود
✅ کلید E تابع Interact را اجرا می‌کند
✅ Highlight Outline روی Actor ظاهر می‌شود
✅ Highlight با Tag "NoHighlight" غیرفعال می‌شود
✅ Interaction Component منطق را از BP_Player جدا کرد

================================================================================
                        🎯 کارهای آینده (TODO)
================================================================================

- [ ] Crosshair واقعی (به جای نقطه فعلی)
- [ ] صدای تعامل
- [ ] انیمیشن Prompt (Fade in/out)
- [ ] Highlight رنگ‌های مختلف برای انواع مختلف Actor
- [ ] Interaction در حالت نشسته/سوار (Drone)
- [ ] Prompt با آیکون (به جای فقط متن)
- [ ] Interaction با نگه داشتن کلید (Hold)

================================================================================
                        📌 دستورالعمل برای AI دیگر
================================================================================

اگر این سند را به یک AI دیگر می‌دهی، این را بگو:

"من یک سیستم Interaction در Unreal Engine 5 ساخته‌ام. سند کامل آن را
برای تو فرستادم. الان می‌خواهم [کار بعدی] را انجام دهم.

سیستم فعلی:
- BP_Interact (Blueprint Interface)
  - Can_Interact? (Output: Boolean)
  - Interact (Input: Player)
  - Interact_Prompt (Outputs: ShowPrompt? Boolean, Name Name)
- BP_InteractionComponent (ActorComponent روی BP_Player)
  - UpdateInteractionTrace (Line Trace + Interface + Highlight)
  - TryInteract (اجرای Interact)
  - SetHighlight (فعال/غیرفعال کردن CustomDepth)
- WP_Interaction (Widget Prompt)
- M_Highlight (Post Process Material با HLSL Custom Node)

سیستم‌های قبلی:
- Objective System (سند جداگانه دارد)
- Timer System (سند جداگانه دارد)
- Mission System (سند جداگانه دارد)

لطفاً بر اساس این ساختار، [کار بعدی] را قدم‌به‌قدم توضیح بده.
همیشه منتظر تأیید من بمان قبل از رفتن به مرحله بعد."

================================================================================
                            پایان سند
================================================================================