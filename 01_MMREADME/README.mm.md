# အလိုအလျောက် ကုန်ထုတ်ခန်း တုပခြင်း

**ROS 2 Jazzy · Gazebo Harmonic · Nav2 · RViz · Python · Web/Android**

တုပထားသော အလိုအလျောက် ကုန်ထုတ်ခန်း ပစ္စည်းစီးဆင်းမှု ပရောဂျက်တစ်ခုဖြစ်သည်။ စိတ်ကြိုက်ထုတ်လုပ်ထားသော မြင့်မားစွာ reach ရှိ forklift တစ်စင်းသည် pallet နှင့် ကတ်ထူတလုံးကို ယူ၊ Nav2 ကို အသုံးပြု၍ ကုန်ထုတ်ခန်းကို ရှာဖွေရွေ့လျား၊ ရွေးချယ်ထားသော rack shelf ပေါ်တွင် ပစ္စည်းကို ထားခဲ့ပြီး  parking bay သို့ ပြန်သွားသည်။ Browser အခြေခံ dispatch dashboard နှင့် Android companion interface တို့သည် mission ရွေးချယ်မှု၊ တိုးတက်မှုနှင့် နှစ်ခု live camera views များကို ပံ့ပိုးပေးသည်။

![Warehouse layout](loading_dock_warehouse/world_preview.png)

*အရင် model မှ ကုန်ထုတ်ခန်းပုံသဏ္ဌာန် preview ဖြစ်သည်။ လက်ရှိ V2 forklift ကို အောက်တွင် ဖော်ပြထားသည်။*

## ထူးခြားချက်များ

- custom 6 pickup stations၊ 11 လေးထပ် rack bays၊ packing facilities နှင့် parking area တို့ပါရှိသော custom 36 × 28 m loading-dock warehouse။
- V2 forklift တွင် နှစ်ဆင့် mast ကို ပစ္စည်းတုပ၍ သုံးသပ်ထားပြီး၊ four shelf heights (0.50, 1.20, 1.90 နှင့် 2.60 m) နှင့် compact LiDAR housing တို့ပါရှိသည်။
- Nav2 aisle navigation၊ live LiDAR/SLAM mapping၊ costmaps၊ obstacle avoidance နှင့် RViz visualization။
- Physical pallet pickup နှင့် placement — measured lift၊ load-support နှင့် position checks များပြုလုပ်ပြီး၊ handling အတွင်း teleportation မရှိပါ။
- Browser နှင့် Android mission interface၊ driving/fork cameras၊ camera-stream performance profiles နှင့် authenticated phone relay။
- Experimental shelf retrieval — three dispatch bays၊ session-scoped shelf/dispatch occupancy နှင့် parked shelf stock ကို on-demand activation။

## Demonstrated results — 30 November 2026

| Capability | Verification |
| --- | --- |
| V2 unloaded and loaded lift | Passed live isolated tests |
| V2 placement at Levels 1–4 | Passed all four live isolated tests |
| V2 obstacle detour and return | Passed live isolated Nav2 test |
| Full warehouse storage at Level 1 | Verified pickup, loaded Nav2 travel, placement and return to parking |
| Shelf retrieval to dispatch, Levels 1–4 | Passed all four live isolated tests |
| Combined warehouse retrieval | Pilot: successfully retrieved and approached dispatch; latest run stopped at a docking alignment limit |
| Offline regression suite | 41 tests passing |

Full warehouse retrieval pilot သည် ပြီးဆုံးသော production feature မဟုတ်ပေ။ Upper-level combined warehouse storage/dispatch routes နှင့် နောက်ဆုံး performance optimizations များသည် live verification ထပ်မံလိုအပ်သည်။ ဤကိရိယာသည် industrial forklift ကို ထိန်းချုပ်ရန် မဟုတ်ဘဲ student simulation project တစ်ခုဖြစ်သည်။

## Verified warehouse demonstration ကို စတင်ပါ

Active source သည် [loading_dock_warehouse](loading_dock_warehouse) တွင် ရှိသည်။ Ubuntu 24.04 သို့မဟုတ် WSL2 ဖြင့် ROS 2 Jazzy၊ Gazebo Harmonic၊ ROS/Gazebo bridge၊ Nav2၊ SLAM Toolbox၊ RViz နှင့် Python 3 ကို အသုံးပြုပါ။ သင့် ROS installation အတွက် သင့်လျော်သော additional dependencies များကို ထပ်မံတင်သွင်းပါ ([warehouse setup guide](loading_dock_warehouse/README.md) ကို ကြည့်ပါ)။

### Requirements

- Ubuntu 24.04 (native သို့မဟုတ် WSL2)၊ ROS 2 Jazzy နှင့် Gazebo Harmonic။
- ROS/Gazebo bridge၊ Nav2၊ SLAM Toolbox၊ RViz နှင့် Python 3။
- Python Pillow — camera streaming profiles နှင့် optional Windows phone relay အတွက်။
- Android 8.0 သို့မဟုတ် မြင့်သော version — optional companion app အတွက်။

ROS 2 Jazzy နှင့် Gazebo ကို ယခင်က တင်ထားပြီးသားဆိုပါက၊ additional ROS packages များနှင့် troubleshooting အတွက် [setup and operation guide](loading_dock_warehouse/README.md) ကို ကြည့်ပါ။

Repository ကို clone လုပ်ပြီး warehouse demonstration ကို စတင်ပါ:

```bash
git clone https://github.com/TheEdTech/Autonomous-Warehouse-Simulation.git
cd Autonomous-Warehouse-Simulation/loading_dock_warehouse
source /opt/ros/jazzy/setup.bash
python3 auto_pick_and_place.py --forklift v2 --web --v2-fast-cruise --camera-quality compact
```

Readiness message ပြီးပါက **http://localhost:8765** ကို ဖွင့်ပါ။ Box 3 → Back row → Rack 4 → Level 1 → Slot 2 ကို ရွေးချယ်ပါ။ Pickup၊ transport၊ physical shelf placement နှင့် parking ကို သတိပြုပါ။ Compact mode သည် web/phone cameras နှစ်ခုလုံးကို လုပ်ဆောင်စေပြီး RViz ၏ duplicate camera displays များကို performance အတွက် disabled ထားသည်။ Original V1 mode ကိုလည်း ထပ်မံ ထိန်းသိမ်းထားသည်။

### Approved V2 simulation speed settings

| Function | Command limit |
| --- | ---: |
| Nav2 empty cruise | 0.88 m/s |
| Nav2 loaded cruise | 0.60 m/s |
| Turning | 0.48 rad/s |
| Loaded precision approach | 0.20 m/s |
| Empty repositioning | 0.26 m/s |
| Shelf insertion / withdrawal | 0.13 m/s |
| Loaded lift / lower | 0.25 / 0.30 m/s |

Obstacle regulation နှင့် Gazebo real-time factor အပေါ်မူတည်၍ actual speeds ကွဲပြားနိုင်သည်။ Higher-resolution camera profiles များကို capable hardware များအတွက် ထပ်မံသုံးနိုင်သည်။

### Test shelf retrieval

Levels 1 မှ 4 အထိ တစ်ခုချင်းစီကို isolated Gazebo world တွင် စမ်းသပ်ပါ:

```bash
python3 run_forklift_v2_lift_test.py --retrieve-level 1
```

**Experimental** combined Store/Retrieve pilot အတွက်:

```bash
python3 auto_pick_and_place.py --forklift v2 --web --v2-fast-cruise --retrieval --camera-quality compact
```

Stage details၊ known limitations နှင့် troubleshooting အတွက် [V2 test guide](loading_dock_warehouse/FORKLIFT_V2_PREVIEW.md) ကို ကြည့်ပါ။ `--retrieval` ကို ဖယ်ရှားလိုက်လျှင် verified storage demonstration ကို သုံးနိုင်သည်။

### Android / phone interface

Windows တွင် ထပ်မံ PowerShell terminal တစ်ခုကို repository ၏ `loading_dock_warehouse` directory တွင် ဖွင့်ပါ:

```powershell
python -m pip install Pillow
python warehouse_phone.py
```

Terminal တွင် printed ဖြစ်နေသော address နှင့် operator code ကို သုံး၍ တူညီသော Wi-Fi network ပေါ်တွင် connect လုပ်ပါ။ Existing Android companion သည် တူညီသော dashboard ကို load လုပ်သည်၊ ၎င်း၏ [source](loading_dock_warehouse/android) နှင့် [existing development APK](app/Warehouse_Control_Android.apk) တို့ ပါဝင်သည်။ Connection နှင့် build အချက်များအတွက် [Android app guide](app/README.md) ကို ကြည့်ပါ။ Optional internet sharing (read-only guest viewers အတွက်) ကို warehouse guide တွင် ဖော်ပြထားသည်။

## Project structure

| Path | Purpose |
| --- | --- |
| `loading_dock_warehouse/warehouse_world.sdf` | Warehouse world နှင့် physical geometry |
| `loading_dock_warehouse/auto_pick_and_place.py` | Main mission နှင့် simulation launcher |
| `loading_dock_warehouse/warehouse_navigation.py` | Nav2 aisle navigation နှင့် feedback |
| `loading_dock_warehouse/build_forklift_v2_lift_test.py` | V2 forklift model builder |
| `loading_dock_warehouse/run_forklift_v2_lift_test.py` | Isolated placement နှင့် retrieval trials |
| `loading_dock_warehouse/warehouse_retrieval.py` | Experimental shelf နှင့် dispatch integration |
| `loading_dock_warehouse/warehouse_dashboard/` | Responsive mission control နှင့် live cameras |
| `loading_dock_warehouse/warehouse_phone.py` | Windows phone relay |
| `loading_dock_warehouse/test_*.py` | Offline regression tests |
| [`docs/`](docs) | Architecture နှင့် project documentation |
| [`app/`](app) | Android companion APK နှင့် connection guide |
| [`archive/`](archive) | Development-history overview |

Offline tests ကို `loading_dock_warehouse` မှ စမ်းသပ်ပါ:

```bash
python3 -m unittest discover -p 'test*.py' -v
```

## Documentation

- [Warehouse setup and operation](loading_dock_warehouse/README.md)
- [Forklift V2 design and staged tests](loading_dock_warehouse/FORKLIFT_V2_PREVIEW.md)
- [System architecture](docs/ARCHITECTURE.md)
- [Android companion app](app/README.md)
- [Development history](archive/README.md)

## Demo and license

အထက် warehouse layout preview တွင် actual earlier warehouse geometry ကို ပြထားသည်။ Project demonstration ကို သီးသန့် shared အဖြစ် စီစဉ်ထားပြီး raw recordings တို့ သည် source repository ၏ တစ်စိတ်တစ်ပိုင်းမဟုတ်ပါ။

ဤ project သည် [MIT License](LICENSE) ကို အသုံးပြုသည်။ Third-party components တို့သည် ၎င်းတို့၏ original license notices များကို ထိန်းသိမ်းထားပြီး၊ `loading_dock_warehouse/qrcodegen.py` ရှိ Project Nayuki QR code generator သည် ထဲမှ တစ်ခုဖြစ်သည်။

Earlier experiments များကို development-history overview တွင် ဖော်ပြထားသည်။ Multi-forklift fleet management နှင့် persistent inventory သည် နောင်အတွက် လုပ်ဆောင်ရန် အလုပ်များဖြစ်သည်။
