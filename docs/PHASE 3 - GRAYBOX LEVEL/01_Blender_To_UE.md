# راهنمای Export (Blender) و Import (UE)

## Export (انجام شده)
- اسکریپت‌ها: `Blender/scripts/fix22_export_prep.py` (UV + JSON) و `Blender/scripts/export_fbx_groups.py` (۵ FBX).
- تنظیمات FBX: Apply Unit Scale ON، Scale 1.0، **FBX_SCALE_ALL**، Forward -Y، Up Z، Custom Props ON، بدون انیمیشن، بدون Leaf Bones.
- Light، Camera و `BO_GroundFog` در هیچ FBX نیستند (در فایل Blender هنوز هستند).
- Emptyها فقط در `empties.json` (FBX آن‌ها را به‌صورت Null بی‌مصرف می‌برد).
- ۳۹۵ مش که UV نداشتند UV خودکار گرفتند (Box projection، ۱ واحد UV = ۱ متر). UV صفحه‌ها/تابلوهای متنی دست‌نخورده.
- بازخوانی همه‌ی FBXها در Blender: همه UV دارند، Scale = 1، موقعیت‌ها درست، ۱۵ قطعه‌ی راکت زیر `ROCKET_Root`.

## Import در UE (برای هر FBX)
| تنظیم | مقدار |
|---|---|
| **Import Uniform Scale** | **100** (تست واقعی: با 1.0 مش‌ها ۱۰۰ برابر کوچک وارد شدند) |
| Convert Scene | ON |
| Force Front X Axis | OFF |
| Combine Meshes | OFF |
| Generate Lightmap UVs | ON |
| Transform Vertex to Absolute | ON برای Building/Interior/Elevator/Site (مش در مکان جهانی) — یا OFF و جای‌گذاری با Python (پیشنهاد: ON، ساده‌تر) |
| Import Materials | ON (اسلات‌ها) — Textureها جدا از `UE_Export/Textures` |
| Import Textures | OFF |
| Normal Import Method | Compute Normals (برای جلوگیری از هشدار tangent) |

## ترتیب پیشنهادی
1. `Textures/*.png` → `/Game/LaunchFacility/Textures` (sRGB ON، Never Stream برای صفحه‌ها).
2. هر FBX → پوشه‌ی خودش (`02_Folder_Structure.md`).
3. قرار دادن مش‌ها در `/Game/Maps/MainLevel` در (0,0,0).
4. اسکریپت Python بخواند `empties.json` و برای هر `INT_*` یک BP و برای هر `TXT_*` یک Widget Component بسازد (`03_Empty_List.md`).
5. ماموریت‌ها از `missions.json` (`05_Missions.md`).

## اتصال MCP
`ue-mcp` 1.3.8 روی این سیستم نصب و به ادیتور وصل است (live). نسخه‌ی 1.3.10 منتشر شده: `npm i -g ue-mcp@latest`.
