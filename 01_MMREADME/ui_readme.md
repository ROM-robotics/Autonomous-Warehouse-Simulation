# ဝဲဘုန်းဒ် Dashboard (Web UI) ရှင်းလင်းချက်နှင့် အသုံးပြုပုံ

**Warehouse Control Dashboard** သည် browser အခြေခံ mission control interface ဖြစ်ပြီး Ubuntu/WSL ရှိ simulation နှင့် ချိတ်ဆက်၍ Forklift ကို ထိန်းချုပ်စေသည်။ ဤစာမျက်နှာသည် အဓိကရနုပညာများ (UI elements) နှင့် အသုံးပြုပုံကို Burmese ဘာသာဖြင့် ရှင်းပြသည်။

---

## ၁။ Dashboard ကို စတင်ဖွင့်ခြင်း

Ubuntu 24.04 သို့မဟုတ် WSL2 တွင် ROS 2 Jazzy နှင့် Gazebo Harmonic ကို source လုပ်ပြီး အောက်ပါ command ကို ပြေးပါ:

```bash
source /opt/ros/jazzy/setup.bash
python3 auto_pick_and_place.py --web --fast
```

(V2 forklift အတွက် အကြံပြုသည့် command):

```bash
source /opt/ros/jazzy/setup.bash
python3 auto_pick_and_place.py --forklift v2 --web --v2-fast-cruise --camera-quality compact
```

Simulation ရောက်ရှိပြီး **ready** state ဖြစ်ပါက **http://localhost:8765** ကို browser ဖြင့် ဖွင့်ပါ။ Dashboard သည် local computer ပေါ်၌ပဲ လက်ခံသော requests သာ ချုပ်ဆိုသည် (localhost only)။

---

## ၂။ Dashboard Layout အစိတ်အပိုင်းများ

### ၂.၁။ အပေါ်ပိုင်း Header
- **Warehouse Control** — dashboard title နှင့် brand လက္ခဏာ။
- **Forklift 01** — ယူနစ်နာမည် (unit name)။
- **Status pill** — စက်ရုပ် (forklift) ၏ အခြေအနေ: Connecting / Starting / Ready / Running / Queued / Complete / Error စသည်တို့။
- **Share live view** — guests များအား live camera များကို view ခွင့်ပြုရန် ခလုတ် (operator ခွင့်ချက်သာ)။

### ၂.၂။ Live Cameras (Live cameras)
- **Driving camera** — mast ဘေး post တွင် တပ်ထားသော RGB  driving view (forward view)။
- **Fork camera** — fork carriage ပေါ်ရှိ fork/load view (pallet နှင့် box ကို မြင်နိုင်သည်)။
- မျက်နှာပြင်အပေါ်တွင် profile ကို ပြသသည် (Economy / Compact / Balanced / HD / HD60 စသည်) — profile သည် camera resolution နှင့် frame rate target ကို ဆုံးဖြတ်သည်။

### ၂.၃။ Mission Progress (Mission progress)
mission တရားဝင် လမ်းကြောင်းကို ပေးထားပုံ:
1. **Pickup** — Box ကို ယူခြင်း။
2. **Travel** — rack/shelf သို့ သယ်ဆောင်ခြင်း။
3. **Place** — shelf ပေါ်တွင် ထားခြင်း။
4. **Park** — parking bay သို့ ပြန်သွားခြင်း။

မြင်တွေ့ရသည့် mission detail text (ဥပမာ "Navigating to Box 3") ဖြင့် တိုးတက်မှုကို အမြဲ သိနိုင်သည်။

### ၂.၄။ Dispatch Section (mission ရွေးချယ်ရေး)
**Mission Type (Store / Retrieve)** — V2 retrieval mode တွင်ရှိသည်။
- **Store Box** — box တစ်ခုကို rack shelf ပေါ်၌ ထားရန်။
- **Retrieve Box** — သိမ်းထားသော pallet/carton ကို ယူ၍ dispatch bay သို့ သယ်ဆောင်ရန်။

**Choose a box** (pickup picker)
- Top-down pickup map ပေါ်ရှိ numbered bays (Box 1–6) ကို နှိပ်၍ ရွေးချယ်သည်။
- Box numbers သည် Gazebo မှ floor bays များနှင့် ကိုက်ညီသည်။
- Used/unavailable boxes များကို နှိပ်၍ မရပါ။

**Choose a shelf slot** (shelf picker)
- **Front** / **Back** row switch (Front rack X=11.5 m, Back rack X=16.2 m)။
- Numbered racks ကို နှိပ်၍ rack နှင့် Level များကို ရွေးချယ်သည်။
- Slot table တွင် Level တစ်ခုစီစီအတွက် Slot 1/2/3 ထည့်နိုင်သည်။ Occupied/unreachable slot များကို disabled စေသည်။

**Choose dispatch bay** (retrieve mode တွင်သာ)
- South dispatch area မှ D1 / D2 / D3 ကို ရွေးချယ်သည်။
- Occupied dispatch bays များကို အသုံးမပြုနိုင်ပါ။

**Action button**
- **Start mission** — ရွေးချယ်ထားသော box/rack/slot/dispatch အရ job ကို queue လုပ်သည် (forklift ဆော့နေချိန်တွင်သာ လက်ခံ)။
- Selection text နှင့် error message တို့သည် status အေပြားအား ပြသသည်။

---

## ၃။ သုံးစွဲပုံ (Workflow)

Store mission:
1. Browser တွင် **Live cameras** ကို စစ်ဆေးပါ — driving နှင့် fork feeds များ ပေါ်နေပါက simulation မှ camera data ရောက်ရှိသည်။
2. **Choose a box** — နံပါတ်မွန်းသော bay တစ်ခုကို ရွေးချယ်ပါ (ဥပမာ Box 3)။
3. **Choose a shelf slot** — Front/Back row ကို ပြောင်း၊ numbered rack ကိုရွေး၊ Level နှင့် Slot ကို နှိပ်ပါ။
4. **Start mission** ကို နှိပ်ပါ။
5. Mission progress bar ဖြင့် Pickup → Travel → Place → Park ပုံတူကြည့်ပါ။
6. Placement verified ပြီးပါက station နှင့် shelf slot status တို့ကို အလိုအလျောက် ပြောင်းပြသည် — စက်ရုံအဆင့် (inventory) သည် စစ်ဆေးထားသည့် mission အတွင်း တိုးသွားသည်။ အခြား mission ကို ထပ်ပို့နိုင်သည်။
7. Ctrl+C နှိပ်၍ run ကို ရပ်ပါ။ Simulation restart ဖြင့် inventory မူလ (original) သို့ ပြန်သွားသည်။

Retrieve mission (experimental):
1. Mission type တွင် **Retrieve Box** ကို နှိပ်ပါ။
2. သိမ်းထားသော box/rack/level/slot ကို ရွေးချယ်ပါ။
3. Dispatch bay (D1–D3) ကို ရွေးချယ်ပါ။
4. **Start mission** နှိပ်၍ dispatch သို့ သယ်ဆောင်ခြင်း process ကို ကြည့်ပါ။

---

## ၄။ Share Live View (Guest viewer မျက်နှာပြင်)

Operator dashboard မှ **Share live view** ခလုတ်နှိပ်ပါ — ပြောင်းပြသည့် share panel တွင် လုပ်ဆောင်နိုင်သည်:

- **Connection** — **Same Wi-Fi network** (local Wi-Fi) သို့မဟုတ် **Internet (any network) · HTTPS** (cloudflared quick tunnel ဖြင့်) ရွေးချယ်။ Internet mode သည် ဖွားထားသော Windows relay တွင် cloudflared တပ်ထүүлပြီးမှသာ လက်ခံသည်။
- **Invitation valid for** — 1–240 minutes ရွေးချယ်။
- **Create QR code** — QR code နှင့် guest link ကို ထုတ်ပေးသည်။ Guests သည် ၎င်းတို့၏ phone ဖြင့် QR ကို scan ပြုလုပ်၍ အမိန့်ခွင့်မလိုဘဲ live cameras နှင့် mission progress သာ ကြည့်နိုင်သည် (read-only)။
- **Connected devices** — operators နှင့် guests များ၏ device type နှင့် status ကို ပြသသည်။ guest တစ်ဦးချင်းကို disconnect လုပ်၍ session ရပ်နိုင်သည်။ QR code revoke သို့မဟုတ် replace လုပ်ပါက အားလုံးသော guest session များကို ရပ်ခံသည်။
- **Revoke link** — Invitation ပြီးခြင်း (revoke) တွင် link/QR နှင့် သက်ဆိုင်သော viewer session အားလုံးကို ရပ်သည်။

Guests သည် mission ပေးပို့ခြင်း၊ shelf selection သို့မဟုတ် invitation management မလုပ်နိုင်ပါ။

---

## ၅။ Phone / Android Relay

### Phone browser relay (Windows PowerShell)
1. Ubuntu တွင် dashboard run ထားပါ (`python3 auto_pick_and_place.py --web --fast`)။
2. Windows PowerShell တွင် `python warehouse_phone.py` ကို ပြေးပါ (camera mode ရွေးနိုင်သည်: `--camera-mode smooth` / `hd` / `stream`)။
3. Phone ကို တစ်ခုသော trusted Wi-Fi ပေါ်၌ ထားပြီး URL ကို open ပြုလုပ်။ username `forklift`နှင့် password (PowerShell မှ ထုတ်ပြသသည်) ဖြင့် login လုပ်ပါ။ **Dispatch** သို့မဟုတ် **Cameras** ကို ရွေး၍ အသုံးပြု။

### Android app
`android/` folder ရှိ Kotlin/Java source ဖြင့် Android Studio တစ်ခု၌ build လုပ်ပြီး install စက်ရုပ်လှည့် view (warehouse control) လုပ်နိုင်သည်။ App ပုံပန်းနှင့် account same dashboard နှင့် ချိတ်ဆက်သည်။

### Internet guest viewing (optional)
Windows PowerShell တွင် cloudflared တပ်ထားခြင်းရှိမှ **Internet** option လက်ခံသည်:
```powershell
python warehouse_phone.py --internet
```
**INTERNET VIEWER READY** ပေါ်ပါက dashboard မှ Share live view နှင့် Internet (any network) · HTTPS ကို ရွေးချယ်၍ QR code ထုတ်ပေးသည်။ Guests သည် mobile data သို့မဟုတ် Wi-Fi ဖြင့်လည်း ကြည့်နိုင်သည်။ Guest cookie သည် Secure/HttpOnly (HTTPS invitation များ)။ Operator နှင့် internet guests သည် အထူးခွဲခြားထားသော local/internet မူရင်းအတိုင်း အလုပ်လုပ်သည်။

---

## ၆။ API Endpoints (developer အတွက်)

Dashboard သည် localhost only — အောက်ပါ routes များကို JSON ဖြင့် ပံ့ပိုးပေးသည်:

| Method | Path | ဖော်ပြချက် |
| --- | --- | --- |
| GET | `/api/state` | လက်ရှိ mission, camera feeds, station/rack/slot availability |
| GET | `/api/camera/driving` · `/api/camera/fork` | live camera frame (PNG/JPEG) |
| GET | `/api/share` | share state (relay available, devices, link, expiry) |
| GET | `/api/share/qr` | guest invitation QR code PNG |
| POST | `/api/mission` | new mission (store/retrieve) |
| POST | `/api/share/create` · `/api/share/revoke` · `/api/share/disconnect` | invitation management |
| GET | `/view/<token>` · `/viewer` | guest read-only viewer |
| GET | `/api/viewer/state` · `/api/viewer/camera/*` | guest viewer data (token required) |

---

## ၇။ အကြံပြုသည့် အသုံးပြုဆောင်ရွက်မှုနှင့် လုံခြုံရေး

- Dashboard ကို localhost မှသာ အသုံးပြုပါ — ထုတ်ဝေခြင်း/internet exposure မလုပ်ပါ။
- Wi-Fi relay နှင့် Internet tunnel သည် local HTTP / HTTPS မျှသာ ပံ့ပိုးပါ — trusted network နှင့် trusted viewer များသာ မျှဝေပါ။
- Guest invitation များသည် သတ်မှတ်ချိန် expiry နှင့် read-only permission ဖြင့် သတ်မှတ်ထားသည် — invitation revoke လုပ်ခြင်းသည် အားလုံးသော session များကို ရပ်နိုင်သည်။
- QR invitation များသည် cloudflared tunnel restart/close ဖြစ်ပါက invalidated ဖြစ်လိမ့်မည်။

---

## ၈။ Troubleshooting

| ပြဿနာ | အဖြေ |
| --- | --- |
| Dashboard ဖွင့်ရန် မပေါ်ခြင်း | Terminal တွင် `MOTION COMMANDS` / readiness တူဂါး (ready) ပါမှ browser ဖွင့်ပါ |
| Cameras waiting ဖြစ်ခြင်း | Gazebo နှင့် sensor relay များ လုံခြုံကြောင်းစစ်ဆေးပါ — `web_logs/gazebo_trial.log` တွင် FPS ကိုးကွယ်ထားသည် |
| Mission နှိပ်ပြီး သင့်အား ဝင်ရောက် မတက်ခြင်း | Simulation မှ `READY` သို့မဟုတ် `complete` state သာ mission submit လုပ်နိုင်သည် — busy state တွင် error ပြသောကြောင့် wait ပြုလုပ် |
| Guest view မမြင်ခြင်း | Relay local/internet scope status, QR validity, expiry စသည် ကို Share panel မှ စစ်ဆေးပါ |
| စာမျက်နှာ cache re-request | Browser refresh, cache disabled refresh (Ctrl+Shift+R) |

---

*ဤအချက်လက်ထည့်ချက်များသည် `warehouse_dashboard/index.html`၊ `dashboard.js`၊ `share.js`၊ `viewer.html`/`viewer.js` နှင့် `warehouse_web.py` ၏ source code ပေါ်တွင် အခြေခံထားသည်။*
