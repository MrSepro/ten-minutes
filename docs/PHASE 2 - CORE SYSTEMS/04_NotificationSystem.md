# Notification System

## هدف
نمایش پیام Info / Warning / Error / Success به بازیکن. **تنها مسیر** برای Warning/Error/Success UI.

## فایل‌ها (مسیر assetها)
| Asset | نقش |
|---|---|
| `/Game/UI/Notifications/E_NotificationType` | Info=NewEnumerator0، Warning=1، Error=2، Success=3 |
| `/Game/UI/Notifications/WB_Notification` | یک کارت: accent + آیکن + Title/Body + Btn_Dismiss + انیمیشن |
| `/Game/UI/Notifications/WB_NotificationContainer` | Top-Center، حداکثر ۳ هم‌زمان، صف |
| `/Game/Core/Player/BP_Player` | API عمومی |
| `/Game/UI/HUD/WB_PlayerHud` | `AddNotification` (قدیمی) + نوتیف Objective |

## API / Functionها
| نام | محل |
|---|---|
| `ShowNotification(Type, Title, Body, Duration)` | BP_Player (Duration ≤ 0 → 3.0) |
| `ShowInfo / ShowWarning / ShowError / ShowSuccess(Title, Body)` | BP_Player (3.0 / 3.5 / 4.0 / 3.0 ثانیه) |
| `EnsureNotificationContainer()` | BP_Player — ساخت lazy، AddToViewport ZOrder 50 |
| `ShowNotification`, `ReplaceSameType`, `PumpQueue`, `HandleDismissed` | WB_NotificationContainer |
| `ApplyTypeStyle`, `Dismiss`, `FastDismiss`, `FinishDismiss`, `PlayTypeSound` | WB_Notification |
| `OnDismissed(Notification)` | dispatcher در WB_Notification |
| `AddNotification(Message, Item, Color)` | WB_PlayerHud → `ShowInfo(Message, Item)` |
| `NotifyObjectiveState(ID, State)` | WB_PlayerHud: Completed→ShowSuccess، Failed→ShowError |

## نحوه استفاده (مثال کوتاه)
```
(bind p (Utilities|Casting|CastToBP_Player (Game|GetPlayerPawn 0)))
(Class|BPPlayer|ShowError :self p :Title "خطا" :Body "این در قفل است")
```

## منطق / Flow
Show* → EnsureNotificationContainer → Container.ShowNotification:
ReplaceSameType (هم‌نوع قبلی → FastDismiss) → CreateWidget + Set Type/Title/Body/Duration → PendingQueue
→ PumpQueue: اگر صف خالی نیست و فرزندان VB_Stack < 3 → Cast(Get 0) → RemoveIndex 0 → Bind OnDismissed → AddChild → تایمر 0.05.
WB_Notification.Construct → ApplyTypeStyle → PlayTypeSound → تایمر Dismiss (اگر bAutoDismiss).
Dismiss → FadeOut 0.25s → FinishDismiss → OnDismissed → RemoveFromParent → Container.PumpQueue.

نوتیف Objective: WB_PlayerHud.Construct → Cast BP_PlayerMode → Bind `ObjectiveManager.OnObjectiveChanged` → HandleObjectiveNotif → NotifyObjectiveState.

## وابستگی‌ها
- BP_Player (Pawn)، BP_ObjectiveManager، فونت Vazirmatn.

## مشکلات شناخته‌شده
- Sound = None (صدای `SW_Notification_*` وجود ندارد).
- نوتیف Objective متن Body را با ObjectiveID نشان می‌دهد، نه عنوان فارسی.
- ورودی Color در `AddNotification` نادیده گرفته می‌شود؛ همه Info.

## رفع باگ / بهبود
- WB_Notification از نو ساخته شد (InitializeWidget حذف).
- ۵ نمونه‌ی خالی designer در VB_Notifications حذف شد.
- PumpQueue: «Attempted to access index 0 from array PendingQueue» → ترتیب exec به Cast → RemoveIndex اصلاح شد. تست PIE: نوتیف Objective نمایش داده شد.
- اتصال گمشده‌ی HandleObjectiveNotif به Bind وصل شد.

## یادداشت‌های توسعه
- نمونه‌ی WB_Notification را در designer قرار نده؛ فقط runtime.
- Skill کامل: `.ai/SKILLS/04_Notification_System.md`.
