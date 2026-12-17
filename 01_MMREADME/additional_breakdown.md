# Stack Breakdown — ပရောဂျက်ကြည်လင်စွာ ခွဲခြမ်းစိတ်ဖြာ

ဤမျက်နှာစာသည် ပရောဂျက်တစ်ခုလုံးကို layer-by-layer ခွဲခြမ်းစိတ်ဖြာထားခြင်းဖြစ်သည်။ **Mermaid diagrams** ဖြင့် architecture၊ mission flow နှင့် connection များကို ဖော်ပြထားသည်။

---

## ၁။ High-level architecture (စုစည်းပုံ)

```mermaid
flowchart TB
    subgraph UI["Interface layer"]
        Browser[Browser — http://127.0.0.1:8765]
        Android[Android companion app]
        Phone[Windows phone relay :8766]
        Viewer[Guest viewers — optional internet tunnel]
    end

    subgraph Control["Control layer — Python mission orchestrator"]
        Trial[WarehouseTrial / Trial — main mission loop]
        Nav[warehouse_navigation — Nav2 wrapper]
        Supp[warehouse_support — motion commands]
        Dock[warehouse_docking — waypoint plans]
        Route[warehouse_route — route + speeds]
    end

    subgraph Navigation["Navigation layer — ROS 2 Nav2 + SLAM"]
        SLAM[SLAM Toolbox — online async mapping]
        Planner[nav2_planner — GridBased A*]
        Controller[nav2_controller — Regulated Pure Pursuit]
        Behaviors[nav2_behaviors]
        BT[nav2_bt_navigator — warehouse_replan.xml]
        CostmapGlobal[global_costmap]
        CostmapLocal[local_costmap]
    end

    subgraph Simulation["Simulation layer — Gazebo Harmonic"]
        World[warehouse_world.sdf]
        Plugins[diff-drive · joint-position-controller · sensors · pose publishers]
        Forklift[warehouse_forklift (V2)]
    end

    Browser --> Dashboard[warehouse_web — Dashboard / REST API]
    Android --> Phone
    Browser --> Phone
    Phone --> Dashboard
    Viewer --> Dashboard
    Dashboard --> UIcontrol[/main process: Dashboard.run --> Trial]

    Trial --> Nav
    Nav --> Nav2Action["NavigateToPose action → Nav2 stack"]
    Trial --> Supp
    Supp --> Dock
    Supp --> Route

    Nav2Action --> Planner
    Planner --> CostmapGlobal
    Controller --> CostmapLocal
    Controller --> Nav2CMD["/warehouse/nav2_cmd_vel"]
    SLAM --> Map[/map]
    Map --> RViz

    Nav2CMD --> Trial
    Nav2CMD --> Supp

    Supp --> Commands["/forklift/cmd_vel + /lift_cmd (+ mast_cmd)"]
    Commands --> Plugins

    Plugins --> Forklift

    Sensors["/scan · /forklift/odom · joint states · TF pose"] --> Trial
    Sensors --> SLAM
    Sensors --> CostmapGlobal
    Sensors --> CostmapLocal

    RViz[RViz2 — /map, costmaps, path, markers, TF] --> Visualizer
    Dashboard -. JPEG streams .-> Browser
    Dashboard -. JPEG streams .-> Android
```

---

## ၂။ Mission အဆင့် (step-by-step) flow

```mermaid
sequenceDiagram
    participant B as Browser
    participant D as Dashboard / Trial
    participant N as Nav2
    participant G as Gazebo

    B->>D: POST /api/mission {station, rack, level, slot}
    D->>N: navigate to pickup approach point
    N-->>D: drive along aisle (live costmap guarded)
    D->>D: align + pickup (lift + support checks)
    D->>N: navigate to shelf approach
    N-->>D: drive loaded (0.60 m/s cruise)
    D->>D: align, place load, return to parking bay
    D->>B: update /api/state (complete)
```

---

## ၃။ Module-by-module breakdown

| Module | File | Role |
|---|---|---|
| World launcher | `auto_pick_and_place.py` | CLI args, world build/launch, bridge wiring, SLAM/Nav2/RViz process spawning, dashboard integration |
| Mission loop (Trial) | `warehouse_support.py` + `auto_pick_and_place.py` | cmd_vel / lift_cmd publishing, joint states + TF pose subscriptions, motion/lift loop, sensors verification |
| Nav2 wrapper | `warehouse_navigation.py` | `NavigateToPose` goal sending, costmap monitoring, footprint polymorphism (empty/loaded), cruise speed limits, stall/deviation checks |
| Waypoint planners | `warehouse_docking.py` + `warehouse_route.py` | staging poses, turn/travel commands, plan mixing (pickup → shelf → return), safety clearance grids |
| Sensor bridge (native) | `warehouse_sensor_relay.py` | Native Gazebo sensor payload → ROS messages; fallback probe for external delivery |
| Sensor definitions | `warehouse_sensors.py` | Sensor list, positions, topics, `SENSOR_BRIDGES` |
| Reference layout map | `warehouse_map.py` | Builds OccupancyGrid for RViz (`/warehouse/layout_map`) and Nav2 static layer (`/warehouse/navigation_map`) |
| Visualization | `warehouse_visualizer.py` | `/tf`, `/tf_static`, planned path (`/warehouse/planned_path`), current goal (`/warehouse/current_goal`), 3D markers (`/warehouse/markers`) |
| Dashboard server | `warehouse_web.py` | REST API + MJPEG streams, mission queue, status updates |
| Camera encoder | `warehouse_video.py` | Latest-frame JPEG pipeline (Web + native drive) — never queues history |
| Phone relay | `warehouse_phone.py` | Wi-Fi/internet bridge to the dashboard (port 8766) |
| Camera profiles / speed profiles | `warehouse_video.py`, `warehouse_speed.py` | economy→hd60 camera presets; STANDARD / FAST / BOOST / TURBO / V2_FAST_CRUISE cruise limits |
| SLAM / Nav2 configs | `warehouse_slam.yaml`, `warehouse_navigation.yaml`, `warehouse_costmap.yaml`, `warehouse_replan.xml` | solvers, plugins, costmaps, footprints, recovery node, static layer topic |
| V2 forklift builders | `build_forklift_v2_*.py`, `forklift_v2_*.sdf` | V2 model SDF/OCLS, mast + carriage joint controllers, lift test worlds |
| Tests | `test_*.py` (9 files) | Offline regression suite — 41 tests |

---

## ၄။ Command & feedback flow (single control loop)

```mermaid
flowchart LR
    A[Nav2 controller] -->|/warehouse/nav2_cmd_vel| B[Trial node]
    B -->|/forklift/cmd_vel| C[Gazebo diff-drive]
    D[SLAM map /map] --> E[global planner]
    F[LiDAR /scan] --> G[costmaps]
    G --> H[footprint guards]
    H --> B
    C -->|/forklift/odom, joint_states, TF pose| I[Trial allocations + RViz + dashboard]
    B -->|/warehouse/planned_path, markers, goals| J[RViz2 / Web]
```

---

## ၅။ Data flow (Mission chain)

```mermaid
stateDiagram-v2
    [*] --> Ready : dashboard ready (ready message)
    Ready --> PickupApproach : POST /api/mission accepted
    PickupApproach --> Align : arrive
    Align --> Pickup : geometry + support check
    Pickup --> TravelShelf : load secured
    TravelShelf --> Place : arrived at shelf approach
    Place --> Return : load placed and verified
    Return --> Parked : returned to parking bay
    Parked --> Complete : update /api/state
    Complete --> [*]
    PickupApproach --> Fail : stall / stale costmap / goal rejected
    Pickup --> Fail : lift/support timeout
    Place --> Fail : placement check failed
    Fail --> Stopped : motion stopped, error reported
    Stopped --> [*]
```

---

## ၆။ Key engineering choices (why)

| Area | Choice | Why |
|---|---|---|
| Motion safety | Costmap freshness + footprint re-publish on every empty↔loaded switch | Prevent driving through racks when the pallet is carried |
| Navigation | Nav2 planner/controller (A* + Regulated Pure Pursuit) rather than hand-coded waypoint following | Robust obstacle handling in aisles |
| Handling | Direct waypoint plans without teleportation — wheels/mast only | Physical pallet lift & placement verified in live tests |
| Sensor relay | Native Gazebo Transport + ROS publishers (not just `ros_gz_bridge`) | Lower latency, fewer layers, reliable feedback loops |
| Dashboard | Localhost-only HTTP + Android/phone relay with token registration | No internet exposure; optional guest sharing strictly read-only |
| Offline tests | 9 regression test files (41 tests) runnable without the full stack | Safety net without live simulation overhead |

---

## ၇။ Recommended reading order

1. `docs/ARCHITECTURE.md` — overall mermaid + component table
2. `auto_pick_and_place.py` — full mission pipeline (arguments → world launch → loop)
3. `warehouse_support.py` — the `Trial` class (publish/subscribe/motion loop)
4. `warehouse_navigation.py` — Nav2 wrapper, footprints, goal sending
5. `warehouse_docking.py` / `warehouse_route.py` — staging plans and safety clearances
6. `warehouse_sensors.py` + `warehouse_sensor_relay.py` — sensor definitions and native bridge
7. `warehouse_map.py` / `warehouse_visualizer.py` — reference map + RViz scene publishing
8. `warehouse_web.py` + `warehouse_phone.py` — dashboard + phone relay
9. `warehouse_slam.yaml` / `warehouse_navigation.yaml` / `warehouse_costmap.yaml` / `warehouse_replan.xml` — Nav2 stack config
10. `README.md` / `FORKLIFT_V2_PREVIEW.md` — verified results & V2 design notes
