# Stack နှင့် Topic Map — Project Architecture

ဤမျက်နှာစာတွင် ပရောဂျက်၏ အလုပ်လုပ်ပုံ၊ ဘယ် topic များ အသုံးပြုသည်၊ အရွယ်အစား၊ မည်သည့် connection များနှင့် component များကို Burmese ဘာသာဖြင့် ဖော်ပြထားသည်။

> မှတ်ချက် — `cmd_vel` / `lift_cmd` တို့သည် **output-only actuator topics** ဖြစ်သည်။ ၎င်းတို့သည် actuator topics များသာဖြစ်ပြီး အလုပ်အားလုံးကို Nav2 + SLAM + Python mission controller က စီမံသည်။

## ၁။ Launcher (`auto_pick_and_place.py`)

```
gz sim -r (Gazebo Harmonic — headless mode သို့မဟုတ် GUI mode)
├── LiDAR, RGB fork camera, driving RGB camera
├── diff-drive plugin, joint-position controllers, joint-state publisher, pose publishers
└── ros_gz_bridge parameter_bridge
ros2 launch slam_toolbox online_async_launch.py   (SLAM Toolbox /scan → /map + /tf)
ros2 run nav2_planner/nav2_controller/...        (Nav2 stack — planner, controller, behaviors, BT navigator, lifecycle manager)
rviz2 -d warehouse_rviz.rviz                     (RViz)
python mission node (Trial)                       (web dashboard သို့မဟုတ် terminal ဖြင့် ထိန်းချုပ်)
```

Bridge topic များ:

| Topic | Type / message |
|---|---|
| `/forklift/joint_states` | `sensor_msgs/msg/JointState` (always bridged) |
| `/forklift/mast_cmd` | `std_msgs/msg/Float64` (V2 forklift အတွက်သာ) |
| `/trial/<model>/pose` (တစ်စုံတစ်ခုသော tracked model — `warehouse_forklift`, `pallet`, `test_box`) | `tf2_msgs/msg/TFMessage` |
| `/forklift/odom` | `nav_msgs/msg/Odometry` (Nav2 navigation ဖွင့်ထားလျှင်သာ) |
| `/world/loading_dock_warehouse/clock` → `/clock` | `rosgraph_msgs/msg/Clock` (live dashboard၊ remap `:=/clock`) |
| `/camera_info@...` bridges | fork + driving camera Info |
| `/forklift/cmd_vel` + `/forklift/lift_cmd` | `GazeboCommands` မတင်ဒါးနိုင်လျှင်သာ bridge (fallback) |

## ၂။ Gazebo-side (physics + plugins)

| Topic | Producer | Type |
|---|---|---|
| `/forklift/cmd_vel` → diff-drive system | SDF plugin | `gz.msgs.Twist` (ဝင်ရောက်မှု) |
| `/forklift/odom` | တူညီသော plugin | `gz.msgs.Odometry` |
| `/forklift/lift_cmd` → fork-carriage joint position controller | SDF plugin | `gz.msgs.Double` |
| `/forklift/joint_states` | JointStatePublisher | `gz.msgs.Model...` |
| `/scan` | LIDAR sensor | `gz.msgs.LaserScan` |
| `/forklift/camera/image` | RGB camera | `gz.msgs.Image` |
| `/forklift/camera/depth_image` | RGB camera | `gz.msgs.Image` |
| `/forklift/camera/camera_info` | RGB camera | `gz.msgs.CameraInfo` |
| `/forklift/driving_camera/image` | driving RGB camera | `gz.msgs.Image` (+ camera_info) |
| `/trial/<model>/pose` | pose publishers | `gz.msgs.Pose_V2` |

## ၃။ Sensor path — native relay (preferred) vs `ros_gz_bridge` fallback

**Native path (default — preferred):**
`GazeboCommands()` သည် `cmd_vel` / `lift_cmd` ကို Gazebo Transport မှ တိုက်ရိုက် publish လုပ်ခြင်း (ROS↔Gazebo bridge မသုံး)၊ `SensorRelay` သည် native Gazebo sensor payloads ကို subscribe ပြုလုပ်ပြီး ROS messages အဖြစ် republish လုပ်သည် (`/scan`, `/forklift/camera/image`, depth, driving RGB) — `SENSOR_BRIDGES` list ကို တိုက်ရိုက် တစ်ချပ်စာ ပြောင်းထားသည်။ တစ်ခြား process ဖြစ် `warehouse_sensor_relay.py` သည် interprocess delivery ကို probe ပြုလုပ်သည်။

**Bridge fallback (native bindings မတင်ဒါနိုင်လျှင်):** `ros_gz_bridge parameter_bridge` bridges ကို အားလုံး bridge ပြုလုပ်သည် — `/scan`, `/forklift/camera/image`, depth, fork + driving `camera_info` (+ ကနဦး topic များ joint states၊ TF pose၊ odom၊ clock၊ နှင့် GazeboCommands unavailable ဖြစ်ပါက cmd_vel/lift_cmd)။

## ၄။ ROS-side mission node (`warehouse_support.py` + `auto_pick_and_place.py`)

**Publish:** `/forklift/cmd_vel` (Twist) · `/forklift/lift_cmd` (Float64) · `/forklift/mast_cmd` (V2 only) · `/warehouse/navigation_map` သို့မဟုတ် `/warehouse/layout_map` (OccupancyGrid — transient-local) · `/tf`, `/tf_static`, `/warehouse/planned_path` (Path), `/warehouse/current_goal` (PoseStamped), `/warehouse/markers` (MarkerArray) — `warehouse_visualizer.py` မှတဆင့်။

**Subscribe:** `/forklift/joint_states` · `/trial/<model>/pose` · `/warehouse/nav2_cmd_vel` (Twist) · `/scan` · `/forklift/odom` · `/plan` (Path) · `/global_costmap/costmap` နှင့် `/local_costmap/costmap` (OccupancyGrid) · `/global_costmap/published_footprint`, `/local_costmap/published_footprint` (PolygonStamped)။

V2 forklift တွင် ထပ်မံ publish/subscribe: mast joint `/forklift/mast_cmd` → `mast_extension_joint`၊ joint state callbacks ဖြင့် မှတ်တမ်းတင်သည်။

## ၅။ Nav2 stack (separate processes)

| Node | Inputs | Outputs / actions |
|---|---|---|
| SLAM Toolbox (online async) | `/scan`, `/tf`, `/odom` | `/map` (OccupancyGrid — transient-local), transforms |
| `nav2_planner` | global costmap (`/warehouse/navigation_map` static layer + scan obstacle layer) | `/plan` (Path) |
| `nav2_controller` | local costmap + plan | remapped `cmd_vel` → `/warehouse/nav2_cmd_vel` |
| `nav2_behaviors`, `nav2_bt_navigator` (custom `warehouse_replan.xml`) | action goals | `/navigate_to_pose` (NavigateToPose action) |
| `global_costmap` / `local_costmap` | `/scan` (obstacle layer, `expected_update_rate: 0.65`), static layers, footprints | `/global_costmap/costmap`, `/local_costmap/costmap` (odom frame), `*_footprint` |
| RViz2 | `/map`, costmaps, planned path, markers, TF | visualization only |

Static layer တွင် `warehouse_navigation.yaml` သည် `/warehouse/navigation_map` (mission-built reference grid — publish transient-local) ကို ဖတ်သည်၊ default costmap YAML မှာ `/map` (SLAM Toolbox) ကို ဖတ်သည်။ နှစ်ခုလုံး mission node မှ publish လုပ်သည်။

## ၆။ Web / Android dashboard (ROS topics မဟုတ်သော external interfaces)

| Interface | Connection |
|---|---|
| Browser → `http://127.0.0.1:8765` (`warehouse_web.py`, ThreadingHTTPServer, localhost binding သာ) | Dashboard UI + REST API: `POST /api/mission` (Box→Rack mission submit), `GET /api/state`, `GET /api/sharing`, camera JPEG streams `/api/stream/driving` & `/api/stream/fork`, `GET /api/qr` |
| Dashboard → mission node (same thread — in-process) | `attach_cameras(node)` သည် Image ကို driving/fork topics ပေါ်တွင် subscribe ပြုလုပ်သည်; `Dashboard.run(node)` က main loop ကို `node.tick()` ဖြင့် ထိန်းချုပ်သည် |
| Windows phone relay (`warehouse_phone.py`) | Port **8766** ပေါ်တွင် bind၊ dashboard နှင့် `POST /api/relay/register` ဖြင့် register ပြုလုပ်ပြီး phone requests များကို `127.0.0.1:8765` သို့ relay ပေးသည် (header `X-Warehouse-Relay: <id>`)၊ kamera encoding per phone (JPEG, 20 FPS, 854×480) |
| Optional internet sharing (`warehouse_internet.py`) | `cloudflared` tunnel (read-only guest viewers အတွက်) |

## ၇။ End-to-end mission — တစ်ခုလုံး

```
Browser / Android (mission selection)
        │  127.0.0.1:8765 REST API (သို့မဟုတ် relay :8766)
        ▼
Dashboard controller (main thread) + Mission node (Trial)
   │  motion/lift commands ────────────► /forklift/cmd_vel /lift_cmd (+ mast_cmd)
   │  reference map /warehouse/navigation_map ► nav2 static layers
   │  footprint polygons → global + local costmaps
   ▼
Nav2: planner (global) → controller (local) → /warehouse/nav2_cmd_vel → mission node re-publish to /forklift/cmd_vel (rate-limited, footprint-guarded)
        ▼
Sensor feedback: /scan + /forklift/odom → Nav2 costmaps + mission node freshness checks; SLAM map /map → RViz; cameras → dashboard streams
        ▼
Gazebo plugins (diff-drive, joint-position controller, publishers) → physical wheels/mast/forks → /scan, images, odom, joint states, TF pose → အထက်သို့ပြန်ဆက်သွယ်ရန်
```

## ၈။ Key file map

| File | Role |
|---|---|
| `auto_pick_and_place.py` | Mission orchestrator — world launch, V2 build, sensor/bridge wiring, web/dashboard integration |
| `warehouse_support.py` | `Trial` class — publish cmd_vel/lift_cmd, subscribe joint states + TF pose, motion loop |
| `warehouse_navigation.py` | Nav2 navigation wrapper (`/warehouse/nav2_cmd_vel` subscription, costmap monitoring, NavigateToPose goal sending) |
| `warehouse_docking.py` / `warehouse_route.py` | Waypoint plan / staging pose selection |
| `warehouse_sensors.py` | Sensor definitions + `SENSOR_BRIDGES` list |
| `warehouse_sensor_relay.py` | Native Gazebo↔ROS sensor bridge + external probe |
| `warehouse_map.py` | Reference layout map publisher (`/warehouse/layout_map` / `/warehouse/navigation_map`) |
| `warehouse_visualizer.py` | TF + markers + planned path + current goal publishers |
| `warehouse_web.py` / `warehouse_video.py` | Browser dashboard server + JPEG camera stream encoder (port 8765, `VideoHub`) |
| `warehouse_phone.py` | Windows phone relay (port 8766) |
| `warehouse_slam.yaml` | SLAM Toolbox config (mode: mapping, solver `CeresSolver`) |
| `warehouse_navigation.yaml` | Nav2 planner/controller/costmap config (static layer = `/warehouse/navigation_map`) |
| `warehouse_costmap.yaml` | Costmap-only diagnostic config (static layer = `/map`) |
| `warehouse_replan.xml` | bt_navigator Pipeline Sequence + recovery node |
| `warehouse_world.sdf` | World definition — forklift SDF, sensors, diff-drive plugin |

## ၉။ Summary

- **Actuator layer:** `cmd_vel` / `lift_cmd` / `mast_cmd` → Gazebo SDF plugins → wheels, fork carriage, mast.
- **Navigation layer:** Nav2 (planner + controller + behaviors + BT) + SLAM Toolbox + costmaps over `/scan` and `/forklift/odom`.
- **Control layer:** Python mission controller (`Trial`) — picks up, travels, aligns, lifts, places and parks under strict feedback checks (costmap freshness, footprint clearance, mast retraction, load support).
- **Interface layer:** Browser dashboard (localhost:8765) + Android companion via Wi-Fi relay (port 8766) + optional internet sharing.
