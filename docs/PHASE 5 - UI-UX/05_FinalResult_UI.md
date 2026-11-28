# Final Result UI

## هدف
یک ویجت واحد برای نمایش نتیجه‌ی نهایی (Win / Lose / Timeout) با دکمه‌های Restart و Exit (تسک G).

## فایل‌ها (مسیر assetها)
- `/Game/UI/Menus/WB_FinalResult`
- `/Game/UI/Menus/E_FinalResult`

## ساختار درخت (فعلی)
```
RootCanvas (CanvasPanel, RTL)
├── BackgroundOverlay (Border, fullscreen, سیاه 70%)
└── CenterBox (SizeBox 500×620)
    └── MainBorder (Border, RoundedBox, outline cyan)
        └── MainVBox
            ├── TitleText
            ├── SubText
            ├── Img_TitleDivider
            ├── StatsVBox > Stat_Missions / Stat_Time / Stat_Penalties
            ├── Img_StatsDivider
            ├── SB_Restart > Btn_Restart > Text_Restart («↻  شروع مجدد»)
            └── SB_Exit    > Btn_Exit    > Text_Exit    («⏻  خروج»)
```

## API / Functionها
- متغیرها (Expose on Spawn): `ResultType` (E_FinalResult)، `StatsText` (Text)
- `BP_Player.ShowFinalResult(ResultType, StatsText)`، `BP_Player.ResetAllGameData()`
- منطق: `PHASE 2 - CORE SYSTEMS/09_GameResetSystem.md`

## نحوه استفاده (مثال کوتاه)
از هر BP: `Cast To BP_Player (GetPlayerPawn 0)` → `ShowFinalResult(Win, "")`.

## منطق / Flow
Construct: StatsText غیرخالی → Stat_Missions؛ Switch روی ResultType → متن/زیرمتن/رنگ تیتر.

| ResultType | Header | رنگ |
|---|---|---|
| Win | ماموریت موفق ✅ | سبز |
| Lose | ماموریت شکست خورد ❌ | قرمز |
| Timeout | زمان تمام شد ⏰ | نارنجی |

## وابستگی‌ها
- فونت Vazirmatn (`/Game/UI/Tablet/Fonts/`)، `BP_Player`، نقشه‌ی `MainLevel`.

## مشکلات شناخته‌شده
- Stats (Missions 0/5، Time، Penalties) placeholder است و به Mission/Timer وصل نشده.
- تست PIE (رنگ/متن ۳ حالت، Restart، Exit) باید دستی تأیید شود.
- دکمه‌های Dev در `WB_StartMenu` قبل از release حذف شوند.

## رفع باگ / بهبود
- اتصال Stats واقعی از Mission/Timer Manager.
- 2026-10-06: متن «ماموریت شکست خورد ❌» از کادر بیرون می‌زد (Overflow=Clip، AutoWrap خاموش). اصلاح: `AutoWrapText=true` روی TitleText/SubText/Stat_*، `TextOverflowPolicy=Ellipsis` روی TitleText، فونت تیتر 32→28، `CenterBox` از 500×620 به 560×640. تأیید بصری با Play هنوز لازم است.

## یادداشت‌های توسعه
- literal enum در DSL کار نکرد → مقدار با `set_node_property` روی نود ست شد.
