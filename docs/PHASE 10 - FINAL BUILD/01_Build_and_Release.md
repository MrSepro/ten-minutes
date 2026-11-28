# 01 — بیلد و انتشار (Build & Release)
آخرین به‌روزرسانی: 2026-11-23 · نسخهٔ جاری: **1.0.0**

این سند «چطور یک خروجی تمیز و قابل انتشار بسازیم» را قدم‌به‌قدم می‌گوید؛ همهٔ دستورها روی همین پروژه اجرا و تست شده‌اند.

---

## ۰. خلاصهٔ وضعیت فعلی

| مورد | مقدار |
|---|---|
| خروجی خام UAT | `Build/Package_Optimized/Windows` — ۳۰۲ MB |
| پوشهٔ انتشار | `Build/Release/RocketLaunchFacility_v1.0.0` — ۲۹۸ MB |
| بستهٔ نهایی | `Build/Release/RocketLaunchFacility_v1.0.0_Windows.zip` — ۱۹۱.۵ MB (۴۳ فایل) |
| لانچر | `RocketLaunchFacility.exe` (۲۰۰ KB) با آیکون و اطلاعات نسخهٔ خودمان |
| چکسام | `Build/Release/SHA256SUMS.txt` |

تنظیمات بسته‌بندی (در `Config/DefaultGame.ini`):
`bCookMapsOnly=True` (فقط `L_MainMenu` + `L_LaunchFacility`)، `bUseIoStore=True`، `bCompressed=True`، `bExcludeEditorContent=True`.
فرمت شیدر: فقط **D3D12/SM6** (`-D3D11TargetedShaderFormats=PCD3D_SM5` حذف می‌کند).

---

## ۱. هویت بازی (نام، نسخه، آیکون)
همه در `Config/DefaultGame.ini`، بخش `[/Script/EngineSettings.GeneralProjectSettings]`:

```ini
ProjectName=Rocket Launch Facility
ProjectDisplayedTitle=NSLOCTEXT("[/Script/EngineSettings]", "ProjectDisplayedTitle", "Rocket Launch Facility")
ProjectVersion=1.0.0.0
CompanyName=Rocket Launch Facility
Description=...
CopyrightNotice=Copyright 2026. All rights reserved.
```
- `ProjectDisplayedTitle` = عنوان پنجرهٔ بازی (تأیید شده: هنگام اجرا «Rocket Launch Facility»).
- `ProjectVersion` = نسخهٔ مندرج در منابع exe. برای هر انتشار عدد را بالا ببر.

**آیکون:** فایل `Build/Windows/Application.ico` (۷ سایز: ۱۶/۲۴/۳۲/۴۸/۶۴/۱۲۸/۲۵۶، گوشه‌های شفاف).
- پکیجر خودِ UE این فایل را در مرحلهٔ Stage/Package روی exe می‌نشاند (`WinPlatform.Automation.cs`: شناسهٔ ۱۰۱ برای لانچر بوت‌استرپ، ۱۰۳/۱۲۳ برای exe بازی). بازسازی دستی لازم نیست؛ فقط فایل باید وجود داشته باشد.
- ساخت مجدد آیکون از تصویر مادر: `.ai/WORK/make_icon.ps1` (System.Drawing؛ تصویر ورودی `Build/Windows/icon_source.jpg`).

---

## ۲. بیلد و کوک (گام‌به‌گام)
1. **ادیتور را ببند.** بیلد با ادیتور باز شکست می‌خورد.
   ```bash
   tasklist | grep -i UnrealEditor
   powershell -NoProfile -Command "$p=Get-Process -Id <PID>; $p.CloseMainWindow()"
   ```
2. اجرا:
   ```bash
   cmd //c ".ai/WORK/package.bat" > .ai/WORK/package_v1.log 2>&1; echo "EXIT:$?"
   ```
   محتوای `package.bat` (خلاصه): `RunUAT BuildCookRun -platform=Win64 -clientconfig=Shipping -build -cook -stage -pak -iostore -compressed -nodebuginfo -noprereqs -archive -archivedirectory=Build\Package_Optimized -clean`.
3. لاگ **UTF-16LE** است:
   ```bash
   iconv -f UTF-16LE -t UTF-8 .ai/WORK/package_v1.log | grep -E "BUILD SUCCESSFUL|UAT_EXIT|ERROR"
   ```
4. کنترل خروجی: `du -sh Build/Package_Optimized` (~۳۰۲ MB) و وجود `Windows/RocketLaunchFacility*`… در واقع `Windows/FirstPersonMovementTempl.exe` (لانچر) + پوشهٔ `FirstPersonMovementTempl/` + `Engine/`.

**خطاهای رایج**
| نشانه | علت | رفع |
|---|---|---|
| `'C:\Program' is not recognized` | صدا زدن `Build.bat`/`RunUAT.bat` از bash | از `powershell -NoProfile -Command "& '...'"` یا `cmd //c` استفاده کن |
| بیلد ادیتور شکست می‌خورد / `Could not be compiled` | `UE_MCP_Bridge` روشن است (Source/Binaries ندارد) | در `.uproject` مقدار `Enabled: false` |
| `-ExecCmds="t.MaxFPS 60"` بی‌اثر | در Shipping اجرا نمی‌شود | کپ را در `DefaultGameUserSettings.ini` / `[SystemSettings]` بگذار |
| کوک خیلی سنگین | `bCookMapsOnly` خاموش یا نقشهٔ اضافه در `MapsToCook` | فقط دو نقشهٔ نهایی |

---

## ۳. آماده‌سازی پوشهٔ انتشار
```bash
cmd //c ".ai/WORK/stage_release.bat"
```
این اسکریپت: کپی از `Build/Package_Optimized/Windows` به `Build/Release/RocketLaunchFacility_v<ver>`، حذف `d3d12SDKLayers.dll`، تغییر نام لانچر به `RocketLaunchFacility.exe`، و گذاشتن `README.txt`.

**چرا می‌شود exe را تغییر نام داد؟** لانچر یک بوت‌استرپ است که مسیر exe واقعی را از منبع داخلی خود (نسبی به پوشهٔ خودش) می‌خواند؛ تغییر نام خودِ فایل بی‌خطر است — با اجرا تست و تأیید شده.
**چرا پوشهٔ داخلی `FirstPersonMovementTempl` عوض نمی‌شود؟** مسیر نسبی داخل منابع لانچر و نام pak/utoc/global در بسته ثبت شده است.

---

## ۴. پچ اطلاعات نسخه (Properties فایل)
لانچر بوت‌استرپ به‌صورت پیش‌فرض «BootstrapPackagedGame / Epic Games» نشان می‌دهد. با این اسکریپت بازنویسی می‌شود (Win32 `BeginUpdateResource/UpdateResource`, RT_VERSION=16, lang 0x0409):
```bash
powershell -NoProfile -ExecutionPolicy Bypass -File ".ai/WORK/patch_version.ps1" \
  -ExePath "Build/Release/RocketLaunchFacility_v1.0.0/RocketLaunchFacility.exe" \
  -Version "1.0.0.0"
```
خروجی مورد انتظار:
`ProductName=Rocket Launch Facility` · `FileVersion=1.0.0.0` · `CompanyName=Rocket Launch Facility` · `OriginalFilename=RocketLaunchFacility.exe`.
> exe واقعی داخل `FirstPersonMovementTempl/Binaries/Win64/` از قبل نام/شرکت درست را دارد (UBT از `DefaultGame.ini` می‌خواند)؛ فقط `FileVersion` آن رشتهٔ نسخهٔ موتور است و اهمیتی ندارد.

---

## ۵. زیپ و چکسام
```bash
powershell -NoProfile -Command "Compress-Archive -Path 'Build/Release/RocketLaunchFacility_v1.0.0' -DestinationPath 'Build/Release/RocketLaunchFacility_v1.0.0_Windows.zip' -CompressionLevel Optimal"
powershell -NoProfile -Command "(Get-FileHash 'Build/Release/RocketLaunchFacility_v1.0.0_Windows.zip' -Algorithm SHA256).Hash"
```
نتیجهٔ v1.0.0: `191,512,483` بایت · `BB9717CF6BF9A9587325C56B9ABB4546174680A46A81C8530298B52F6815D970`

---

## ۶. چک‌لیست تأیید قبل از تحویل
- [ ] `BUILD SUCCESSFUL` + `UAT_EXIT:0` در لاگ.
- [ ] exe از داخل پوشهٔ انتشار اجرا می‌شود و عنوان پنجره «Rocket Launch Facility» است.
- [ ] آیکون exe همان آیکون پروژه است (`[System.Drawing.Icon]::ExtractAssociatedIcon`).
- [ ] `Properties → Details` نام/نسخه/شرکت درست را نشان می‌دهد.
- [ ] حجم و تعداد فایل زیپ منطقی است (۴۳ فایل در v1).
- [ ] `SHA256SUMS.txt` به‌روز است.

---

## ۷. پرفورمنس و پایداری (خلاصهٔ کاری که انجام شد)
- **کرش GPU:** `DEVICE_HUNG (0x887A0006)` روی باتری؛ VRAM مسئول نبود (۱.۰۴–۱.۵۱ از ۵.۲۳ GB).
- **علت مصرف ۹۹٪:** نبود سقف فریم + `FrameRateLimit=0` در تنظیمات ذخیره‌شدهٔ کاربر.
- **رفع:** کپ ۶۰ فریم در دو لایه کانفیگ + پاک‌سازی GUS کاربر. نتیجه در منو ۱۲۸۰×۷۲۰: ۹۹٪/۷۳ W/۷۹ °C → **۴۰٪/~۱۰ W/۵۹ °C**.
- **بهینه‌سازی‌های پروژه** (در `DefaultEngine.ini`): `r.Shadow.CSM.MaxCascades=3`، `r.Shadow.RadiusThreshold=0.06`، `r.MotionBlurQuality=0`، `r.BloomQuality=2`، `r.SkyLight.RealTimeReflectionCapture=0`، `r.Streaming.LimitPoolSizeToVRAM=1`، `r.Streaming.PoolSize=1200`، حذف `-D3D11TargetedShaderFormats=PCD3D_SM5`.
- **پلاگین‌های خاموش:** `NNEDenoiser`, `NNERuntimeORT`, `UE_MCP_Bridge`, `PythonScriptPlugin`, `ModelContextProtocol`, `AllToolsets`, `RemoteControl`.
- **باقی‌ماندهٔ بالقوه:** SkyLight با `bRealTimeCapture` در `L_MainMenu` هزینهٔ صحنه دارد؛ خاموش‌کردنش نیازمند BuiltData و ریسک ظاهری است (تصمیم با کاربر).

---

## Changelog
- **2026-11-23** — سند ایجاد شد: بیلد v1.0.0، آیکون، پچ نسخه، زیپ، اعداد پرفورمنس.
