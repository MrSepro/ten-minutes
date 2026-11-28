# Notification UI

## هدف
ظاهر کارت نوتیف و جایگاه آن روی صفحه. جایگزین تمام Warning/Error/Success UIها.

## فایل‌ها (مسیر assetها)
- `/Game/UI/Notifications/WB_Notification`
- `/Game/UI/Notifications/WB_NotificationContainer`

## ساختار درخت
```
WB_Notification:
SizeBox (Width 460) > Border_Root (RoundedBox r=12, #0A2E38 A0.85)
  > HBox_Main > Img_Accent (4×64) | TXT_Icon | VBox_Text (TXT_Title, TXT_Body) | Btn_Dismiss (TXT_Close "✕")

WB_NotificationContainer:
RootCanvas (SelfHitTestInvisible) > VB_Stack (anchor 0.5, 0.08 / alignment 0.5, 0 / width 460)
```

## API / Functionها
منطق کامل: `PHASE 2 - CORE SYSTEMS/04_NotificationSystem.md`.

## نحوه استفاده (مثال کوتاه)
`BP_Player.ShowSuccess("هدف تکمیل شد", "M1_GoToPower")`

## منطق / Flow — ظاهر هر نوع
| Type | رنگ accent (Linear) | آیکن | انیمیشن ورود |
|---|---|---|---|
| Info | (0.04, 0.58, 0.75) | i | Anim_SlideIn (0.3s) |
| Warning | (0.89, 0.38, 0.02) | ⚠ | SlideIn + Anim_Shake ×1 |
| Error | (0.79, 0.03, 0.03) | ✖ | SlideIn ×2 speed + Shake ×2 @1.6 |
| Success | (0.03, 0.52, 0.10) | ✔ | Anim_ScaleIn (0.25s) |

- خروج: Anim_FadeOut 0.25s (FastDismiss با speed 3).
- فونت: TXT_Icon Bold 24، TXT_Title Bold 18 سفید، TXT_Body Regular 14 (0.75, 0.8, 0.82) با AutoWrap.

## وابستگی‌ها
- فونت Vazirmatn-Bold / Regular.

## مشکلات شناخته‌شده
- Sound = None.
- رنگ و آیکن فقط چشمی توسط کاربر تأیید شده (ابزار مقدار runtime را نمی‌خواند).

## رفع باگ / بهبود
- کارت‌های خالی designer در WB_PlayerHud.VB_Notifications حذف شدند.
- نمایش نشدن نوتیف (باگ PumpQueue) رفع شد.

## یادداشت‌های توسعه
- Shake یک انیمیشن جداست روی HBox_Main؛ شدت با PlaybackSpeed و NumLoops.
