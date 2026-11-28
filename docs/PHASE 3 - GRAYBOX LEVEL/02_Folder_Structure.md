# ساختار پوشه‌ها در UE

```
/Game/LaunchFacility/
├── Environment/
│   ├── Building/        ← Building.fbx (دیوار، کف، سقف، نما، Curtain Wall)
│   ├── Interior/
│   │   ├── F1_Power/    ← SM_F1_* از Interior_F1F5.fbx
│   │   ├── F2_Fuel/     ← SM_F2_*
│   │   ├── F3_Repair/   ← SM_F3_*
│   │   ├── F4_Control/  ← SM_F4_*
│   │   └── F5_Launch/   ← SM_F5_*  (+ SM_Signage_* در Interior/ ریشه)
│   ├── Elevator/        ← Elevator.fbx (SM_Elevator_*)
│   └── Site/            ← Site.fbx (زمین، جاده، فنس، ماشین‌ها، تأسیسات، کوه)
├── Rocket/              ← Pad_Rocket.fbx (PAD_*, FX_*, ROCKET_*, SM_Tower*)
├── Materials/           ← M_* (از اسلات‌های Blender؛ نام‌ها مثل BO_Concrete، F5_Red، M_F3_Terminal)
├── Textures/            ← T_* (۱۵ PNG)
└── Blueprints/
    ├── F1/  ├── F2/  ├── F3/  ├── F4/  ├── F5/
    └── Elevator/
```

Interior_F1F5.fbx یک فایل است؛ بعد از Import، مش‌ها را بر اساس پیشوند (`SM_F1_` … `SM_F5_`) به زیرپوشه‌ها منتقل کنید (یا با Python: `unreal.EditorAssetLibrary.rename_asset`).

قانون نام‌گذاری: `SM_<Floor>_<Category>_<Num>`، Blueprintها `BP_<Name>`، متریال `M_`، Texture `T_`.
