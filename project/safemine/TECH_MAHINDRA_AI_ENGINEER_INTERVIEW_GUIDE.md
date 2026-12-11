# SafeMine (MineGuard Pro) — Senior AI Engineer Interview Preparation Guide (Tech Mahindra)

> **Role Context:** AI Engineer — Tech Mahindra  
> **Project:** SafeMine / MineGuard Pro — Real-Time Underground Mine Safety, Telemetry, AI Risk-Scoring & Dynamic Evacuation System  
> **Purpose:** Complete architectural breakdown, 1-minute pitch, HLD/LLD diagrams, engineering bottlenecks & code-level fixes, deep-dive interviewer grilling Q&A, and technical glossary — grounded directly in the project codebase.

---

## 1. Resume Bullet Points (Your Anchors)

1. *Engineered an IoT safety system integrating ESP32 microcontrollers with gas, temperature, pressure, motion, and impact sensors to detect hazards in real time within underground mining environments.*
2. *Designed a LoRa mesh communication network achieving reliable long-range data transmission (100m+ per node) without internet dependency, enabling continuous worker monitoring in connectivity-dead zones.*
3. *Built a real-time telemetry pipeline (ESP32, MQTT, HTTP, Node.js) streaming sensor data every 3 seconds and implemented an AI-based risk-scoring model to trigger proactive safety alerts before hazard thresholds were breached.*
4. *Implemented a dynamic evacuation-routing system using Dijkstra's Algorithm to compute the safest real-time evacuation path based on live hazard conditions and worker positions, recalculating routes as conditions changed.*

---

## 2. The 1-Minute Interview Pitch (Memorize & Adapt)

> *"My project is **SafeMine**, an edge-to-cloud underground mine safety and AI risk-intelligence platform designed for GPS- and internet-denied environments.*
>
> *On the edge, each miner wears an **ESP32-based smart helmet** integrating gas (MQ-2), temperature/humidity (DHT11), barometric pressure (BMP180), and 3-axis accelerometer/impact (MPU6050) sensors, streaming telemetry every **3 seconds**. Underground, nodes communicate over a **LoRa anchor-repeater network** (100m+ per hop without internet) into an embedded **Aedes MQTT broker** and a **Node.js/Express** backend, which persists time-series telemetry in **SQLite** and pushes live state over **WebSockets** to a command dashboard.*
>
> *What makes the system unique is its **proactive, multi-layered intelligence**:*
> 1. *Instead of naive static thresholds, we built a **sensor-fusion risk-scoring engine** (`calcOptimizedRisk`) that combines non-linear gas/O₂ penalties, compound hazard multipliers, device health (battery/RSSI), and physics-inspired O₂ depletion modeling to issue **early-warning MQTT downlinks** to the worker's buzzer before critical thresholds are crossed — backed by a 100K-row multi-agent synthetic dataset (`MineAgent`) and an LLM safety copilot (Groq Llama 3.3 / Claude) with live telemetry RAG.*
> 2. *When danger escalates, our **dynamic Dijkstra evacuation router** (`dijkstraEvacRoute`) recomputes the safest path across tunnel junctions to exits or refuge chambers in real time by injecting live geofence hazard penalties and worker-congestion weights directly onto graph edges.*
> 3. *Finally, we engineered **fault tolerance** — dual helmet + wristband fallback (`degraded_mode`), sensor stuck/jump fault detection, and alert throttling — so noisy underground hardware doesn't trigger false evacuations."*

*(Delivery time: ~55–65 seconds at a steady, confident pace.)*

---

## 3. Complete System Architecture & Technology Justification

### 3.1 End-to-End Architecture Overview

| Layer | Files in Repo | Technology Used | Why Chosen |
| :--- | :--- | :--- | :--- |
| **1. Edge Wearable Node** | `ESP32.ino`, `ESP32.info` | **ESP32**, DHT11, MQ-2 (ADC), BMP180 (I2C), MPU6050 (I2C), Buzzer | Dual-core MCU with built-in Wi-Fi/BLE, rich GPIO/ADC/I2C, low cost, and enough compute to run on-device O₂ estimation, fall/impact windowing, and local buzzer alerts even if connectivity drops. |
| **2. Underground Network & Transport** | `Backend/lora-gateway.js`, `Backend/server.js` | **LoRaWAN / Anchor Repeaters**, **Aedes MQTT Broker** (`:1883`), **HTTP POST** (`/api/telemetry`) | Sub-GHz LoRa penetrates rock/tunnels 100m+ per hop without internet. **MQTT** provides lightweight pub/sub (`mineguard/helmet/#`, `mineguard/anchor/#`) and bidirectional **QoS 1 downlinks** (`mineguard/helmet/{id}/downlink`). HTTP `/api/telemetry` allows direct ESP32 Wi-Fi bench testing into the exact same pipeline. |
| **3. Ingestion, Validation & Persistence** | `Backend/server.js`, `Backend/db.js` | **Node.js + Express**, **`sql.js` (WASM SQLite)** | Event-driven non-blocking I/O handles concurrent 3s telemetry streams + WebSocket broadcasts cleanly. `sql.js` runs pure-JS/WASM SQLite with zero C++ native build issues across environments while persisting to `mineguard.db`. |
| **4. AI, Physics & Optimization Engine** | `Backend/optimizer.js`, `Backend/o2Calculation.js`, `Backend/server.js`, `Dataset/*.csv` | **Multi-Criteria Risk Fusion**, **Physics O₂ Model**, **Dijkstra Routing**, **Groq (Llama-3.3-70B) / Claude**, **100K Multi-Agent Datasets** | Combines deterministic low-latency safety math (millisecond execution) with multi-agent offline validation data and an LLM copilot injected with live SQLite mine state (RAG). |
| **5. Real-Time Command Dashboard** | `index.html`, `underground-tracker.html`, `frontend/app.js`, `frontend/admin-dashboard.js` | **WebSockets (`ws`)**, Vanilla JS/HTML/CSS | Sub-second push updates (`WORKER_UPDATE`, `NEW_ALERT`, `OPTIMIZATION_UPDATE`, `ESCALATION_STAGE`) without browser polling overhead. |

### 3.2 Important Architectural Nuance (Be Honest & Sharp in the Interview)
In this repository, **two ingestion paths converge into the same `handleHelmetUpdate(workerId, packet)` pipeline** in `Backend/server.js`:
- **Bench Hardware Path (`ESP32.ino`)**: Posts JSON every `3000 ms` over Wi-Fi `HTTPClient` to `POST /api/telemetry` for rapid lab prototyping with physical sensors.
- **Underground LoRa/MQTT Path (`Backend/lora-gateway.js` + `aedes`)**: Publishes 12 helmets + 10 anchor repeater nodes (`ANC-001`..`ANC-010`) every `3000 ms` / `15000 ms` to the embedded Aedes MQTT broker on port `1883`.

**How to frame this:** *"We decoupled the transport layer from the telemetry processing pipeline. On the physical bench, the ESP32 streams via Wi-Fi HTTP to `/api/telemetry`, while our LoRa gateway topology streams via MQTT (`mineguard/helmet/#`). Both normalize into `handleHelmetUpdate()`, so swapping Wi-Fi for a physical SX1278 LoRa module at the gateway requires zero changes to risk scoring, routing, or dashboard logic."*

---

## 4. High-Level Design (HLD) & Low-Level Design (LLD)

### 4.1 High-Level Design (HLD)

```mermaid
flowchart TD
    subgraph Edge["Underground Edge Layer"]
        ESP["ESP32 Smart Helmet\n(MQ-2, DHT11, BMP180, MPU6050, Buzzer)"]
        WB["Smart Wristband\n(Motion, Battery, Manual SOS)"]
        ANC["LoRa Anchor Repeaters\n(ANC-001 .. ANC-010)"]
    end

    subgraph Transport["Communication & Ingestion Layer"]
        HTTP["Express REST API\nPOST /api/telemetry & /api/wristband"]
        MQTT["Embedded Aedes MQTT Broker (:1883)\nTopics: helmet/#, wristband/#, anchor/#"]
        DOWN["MQTT Downlink (QoS 1)\nmineguard/helmet/{id}/downlink"]
    end

    subgraph Core["Backend Processing & Intelligence (Node.js)"]
        PIPE["handleHelmetUpdate()\nSanitize, Clamp, Streak Checks"]
        RISK["Risk & Fusion Engine\ncalcRisk() + checkSensorFusion() + o2Calculation"]
        OPT["Background Optimizer (every 30s)\ncalcOptimizedRisk(), dijkstraEvacRoute(),\noptimizeVentilation(), predictFatigue()"]
        ESC["Escalation & Alerting\ncheckSafetyThresholds(), startEscalation(),\nSMS/Call Notify"]
        LLM["AI Copilot (POST /api/chat)\nLive DB Context -> Groq Llama 3.3 / Claude"]
        DB[("SQLite (sql.js)\nmineguard.db")]
    end

    subgraph UI["Control Room Dashboard"]
        WS["WebSocket Server (ws :3001)"]
        DASH["Operator & Admin Dashboards\n(index.html, underground-tracker.html)"]
    end

    ESP -->|"Wi-Fi HTTP POST (3s)"| HTTP
    ESP -.->|"LoRa Sub-GHz (100m+ hops)"| ANC
    ANC -->|"LoRa Gateway Bridge"| MQTT
    WB -->|"HTTP / MQTT"| MQTT
    HTTP --> PIPE
    MQTT --> PIPE
    PIPE --> RISK
    RISK --> ESC
    RISK --> DB
    ESC -->|"Early Warning / Evacuate"| DOWN
    DOWN -.-> ESP
    DB --> OPT
    OPT --> DB
    OPT --> WS
    RISK --> WS
    ESC --> WS
    DB --> LLM
    WS --> DASH
    DASH <-->|"REST + /api/chat"| HTTP
```

### 4.2 Low-Level Design (LLD) — Code Execution Flow

```mermaid
flowchart TD
    A["ESP32.ino loop() [every 3000ms]"] --> B["Read DHT11 (temp, hum)\nMQ-2 ADC (gas -> ch4 = gas/10000)\nBMP180 (pressure hPa)\nMPU6050 (ax, ay, az -> motion, shock, tilt)"]
    B --> C{"Impact Check:\nshock > 3.0g & tilt z < 0.3?\nThen !motion within 5000ms?"}
    C -->|"Yes"| D["fall = 1, alert = true\nTrigger BUZZER (1s)"]
    C -->|"No"| E["On-device O2 estimate:\ncalculateOxygenLevel(12, ch4)"]
    D --> E
    E --> F["Build JSON & POST /api/telemetry\n(or MQTT mineguard/helmet/{id})"]

    F --> G["server.js: Normalize fields\nrealHardwareWorkers.set(id, now)"]
    G --> H["handleHelmetUpdate(workerId, p)"]
    H --> I["Dynamic O2 Fallback:\nif p.o2 null -> calculateOxygenLevel(cnt, ch4)"]
    I --> J["Update Raw Streak Counters:\nch4ZeroStreak, ch4MaxStreak,\nch4JumpStreak, tempJumpStreak"]
    J --> K{"Out-of-Range?\nCH4 0..5, CO 0..500,\nO2 0..25, Temp -20..80"}
    K -->|"Yes"| L["Push SENSOR_FAILURE fault\nclampFallback() to last valid DB value"]
    K -->|"No"| M["Use validated reading"]
    L --> N["calcRisk(sanitized) -> score [0..10]\ngetStatus() -> emergency/critical/warning/online"]
    M --> N

    N --> O["SQLite UPSERT workers +\nINSERT telemetry + upsertDevice('helmet')"]
    O --> P["checkSafetyThresholds(worker):\n- Early-warning MQTT downlinks\n- 60s TTL deduplicated alerts\n- checkSensorFusion() (30s throttle)\n- startEscalation() if risk >= 6"]
    P --> Q["broadcast('WORKER_UPDATE') via WebSocket"]

    R["Timer (every 30s): runAndCacheOptimization()"] --> S["calcOptimizedRisk(w)\n(log gas, exp O2, compound bonus, bat, RSSI)"]
    S --> T["For workers with risk >= 5:\ndijkstraEvacRoute(w.x, w.y, workers, geofences)"]
    T --> U["Build TUNNEL_GRAPH edges:\nweight = dist + hazardPenalty(+500) + congestion(+15/worker)"]
    U --> V["Select min-cost target in {SURFACE, REFUGE-1, REFUGE-2}\nReconstruct path -> broadcast('OPTIMIZATION_UPDATE')"]
```

---

## 5. Bottlenecks & Problems Faced (and Exact Code-Level Solutions)

When an interviewer asks *"What went wrong during development, and how did you fix it?"*, give these concrete, code-backed examples:

| # | Bottleneck / Problem | Impact Before Fix | How We Solved It in Code |
| :--- | :--- | :--- | :--- |
| **1** | **No physical O₂ sensor on the ESP32 helmet** (was hardcoded to `20.9%`) | O₂ always appeared safe (`20.9%`) even during methane leaks or high worker density in unventilated tunnels. | Created `Backend/o2Calculation.js` (`calculateOxygenLevel(workerCount, gasLevel)`) and mirrored it in `ESP32.ino` (`O2_BASELINE - workerDrop - gasDrop + noise`). `server.js` uses real sensor values first and falls back to `_dynamicO2` when absent. |
| **2** | **Dummy simulator overwriting live ESP32 packets** | With `DUMMY_MODE=true`, `dummy-engine.js` updated all 12 workers every 3s, clobbering real hardware readings for `MNR-001`. | Implemented `realHardwareWorkers` TTL map (`REAL_HW_TTL_MS = 10000` ms) and `isRealHardwareWorker(id)` in `server.js`. Any HTTP `/api/telemetry` packet stamps the worker ID so the dummy engine skips it while hardware is alive. |
| **3** | **Alert flooding & DB/SMS spam every 3 seconds** | A persistent gas leak inserted duplicate alerts every 3s, flooding SQLite, WebSockets, and Twilio/SMS notifications. | Added multi-tier throttling in `checkSafetyThresholds()` & `server.js`: `ALERT_TTL_MS = 60000` ms per `${w.id}::${level}::${title}`, 30s throttle on `checkSensorFusion()`, 120s cooldown on `startEscalation()`, and 300s cooldown on `notifyAdmin()`. |
| **4** | **Single-point failure when helmet drops offline** | If a miner's helmet lost power or was damaged in a collapse, the system immediately lost all visibility. | Added dual-device **Helmet + Smart Wristband** tracking (`handleWristbandUpdate()`, `checkDeviceHealth()`). If the helmet goes offline > `15s` while the wristband is alive, the worker enters `degraded_mode` using `calcWristbandRisk()`. If *both* drop > `15s`, it triggers a `DEVICE_OFFLINE` emergency. |
| **5** | **Spurious alarms from cold-boot / noisy sensors** | BMP180's initial reading compared against default `1013 hPa` triggered false `PRESSURE_DROP` alerts; sudden MQ-2 voltage spikes triggered false gas emergencies. | Added `firstReading` guard in `ESP32.ino` to baseline `prevPressure`; required 2-stage confirmation for falls (`shock > 3.0g && tilt < 0.3` + `!motion` within `5000ms`); added server-side range clamping (`clampFallback`) and jump/stuck streaks (`ch4JumpStreak`, `ch4ZeroStreak`) before `calcRisk()` runs. |
| **6** | **Native SQLite C++ build failures across machines** | `sqlite3` / `better-sqlite3` native bindings frequently fail to compile on Windows / restricted environments. | Replaced native bindings with pure-JS/WASM `sql.js` in `Backend/db.js`, running in-memory queries with automatic disk serialization to `mineguard.db`. |
| **7** | **UI blocking from heavy optimization on every packet** | Running multi-worker Dijkstra, ventilation, distribution, and fatigue optimization on every 3s packet adds unnecessary CPU work as fleet size grows. | Separated **fast-path ingestion** (`calcRisk` per 3s packet) from **macro optimization** (`runAndCacheOptimization` running on a `30s` interval via `OPTIMIZATION_INTERVAL` and exposed on-demand via `/api/optimization/evacuation/:workerId`). |

---

## 6. Deep-Dive Technical Interview Q&A (Senior Interviewer Grilling)

### Q1: What is the "AI-based risk-scoring model"? What inputs, what output, and what training data?

**How a Senior Interviewer Evaluates This:** They want to see if you actually understand the math, features, outputs, and limits of your model—not buzzwords. Be crystal clear that the system uses a **hybrid multi-tier intelligence architecture**:

1. **Real-Time Edge/Fast-Path Scorer (`calcRisk` in `Backend/server.js`)**:
   - Runs synchronously on every 3-second packet for sub-millisecond alerting.
   - Outputs a clamped risk score `0.0 – 10.0` and status (`online`, `stationary`, `warning` ≥ 4, `critical` ≥ 7, `emergency` on panic/fall).
2. **Non-Linear Multi-Criteria Sensor Fusion Model (`calcOptimizedRisk` in `Backend/optimizer.js`)**:
   - **Inputs (10 telemetry & reliability features):**
     - Gas: `ch4` (%), `co` (ppm), or combined `flammableGas`
     - Oxygen: `o2` (%)
     - Thermal: `temp` (°C)
     - Biometrics & Kinematics: `heart_rate` (bpm), `motion` (0/1), `fall` (0/1), `panic` (0/1)
     - Telemetry Reliability: `battery` (%), `rssi` (dBm)
   - **Mathematical Formulation (Non-Linear + Compound Fusion):**
     - **Logarithmic Gas Scaling:** `min(4.0, ln(1 + fg) * 0.72)` — captures rapid initial hazard rise without exploding on spikes.
     - **Exponential O₂ Depletion Penalty:** `min(3.0, exp((20.9 - o2) * 1.2) * 0.3)` — small drops from 20.9% matter little, but dropping below 19.5% → 18.0% grows exponentially dangerous.
     - **Thermal & Cardiac Stress:** linear penalty above `32°C` (`+0.15/°C`, max `1.5`), tachycardia `hr > 100` (`+0.03/bpm`, max `1.5`), bradycardia `hr < 50` (`+1.5`).
     - **Emergency Multipliers:** `panic (+4.0)`, `fall (+3.5)`, `!motion (+1.2)`.
     - **Compound Hazard Bonus (Sensor Fusion):** If ≥ 2 independent hazards co-occur (`fg > 50`, `o2 < 19.8`, `temp > 35`), adds `compoundCount * 0.8` because gas + heat + low O₂ creates an explosion/asphyxiation risk greater than the sum of parts.
     - **Reliability Penalties:** Low battery (`<15% → +1.0`, `<30% → +0.4`) and weak LoRa RSSI (`<-90 dBm → +0.5`) raise risk because telemetry blind spots are hazardous.
   - **Output:** Clamped score `0.00 – 10.00` used to rank workers, compute mine-wide `safetyScore = (1 - globalRisk/10) * 100`, and trigger proactive downlinks (`ch4 >= 0.4`, `co >= 20`, `o2 < 20.2`) *before* critical OSHA/MSHA limits (`1.0% CH₄`, `50 ppm CO`, `18.0% O₂`) are breached.
3. **Multi-Agent Offline Dataset & Predictive Extensions (`Dataset/MineAgent_*_100K.csv`, `predictFatigue`, `POST /api/chat`)**:
   - The `Dataset/` folder holds **6 synchronized 100,000-row datasets** modeling a hierarchical Multi-Agent System: **Gas Agent**, **Motion Agent**, **Impact Agent**, and **Environmental Agent** (each outputting a `0–100` agent score & label), aggregated by an **Orchestrator Agent** (`orchestrator_risk_score` `0–100` and 4 classes: `SAFE`, `CAUTION`, `HIGH_RISK`, `CRITICAL`) and routed by an **Evacuation Agent**.
   - **Predictive Fatigue (`predictFatigue`):** Estimates hours underground from battery drain (`(100 - bat)/100 * 8`), combining heart rate elevation, late-shift immobility (`hours > 2 && motion == 0`), and environmental risk into a `0–10` fatigue score.
   - **Generative AI Copilot (`POST /api/chat`):** Injects live SQLite worker stats, geofence breaches, and 1-hour alerts as RAG context into **Groq (`llama-3.3-70b-versatile`)** with **Claude (`claude-sonnet-4-20250514`)** fallback.

> **Interviewer Pro-Tip:** *"Why didn't you deploy a deep neural network directly on the ESP32?"*  
> **Answer:** In life-safety industrial IoT, **explainability, deterministic worst-case latency, and regulatory auditability (MSHA/OSHA)** matter more than black-box accuracy. An explicit non-linear fusion equation runs in microseconds, never hallucinates, and lets safety officers see the exact contribution of CH₄, O₂, or RSSI—while our 100K-row multi-agent dataset provides the foundation for training supervised classifiers (e.g., XGBoost / Random Forest / quantized TFLite) in the next deployment phase.

---

### Q2: You can't get real underground mining data, so how did you train or validate it?

1. **Physics-Informed & Regulatory Synthetic Data (`Dataset/MineAgent_*_100K.csv`)**:
   - Generated **100,000 time-stepped rows** across **8 realistic underground scenarios**: `normal`, `gas`, `impact`, `no_motion`, `pressure_drop`, `temperature`, `low_o2`, and `multi_hazard`.
   - Grounded parameter bounds and class boundaries in mining safety standards (**MSHA, MINER Act 2006, OSHA**: CH₄ explosive limit > 1.0%, CO toxic > 50 ppm, O₂ danger < 18.0% / warning < 19.5%).
2. **Physics-Based O₂ Coupling (`o2Calculation.js`)**:
   - Instead of random walks, O₂ depletion is coupled to respiration (`0.12% * workerCount`, capped at `2.5%`) and flammable gas displacement (`1.2 * gas%`, capped at `4.0%`).
3. **Fault & Emergency Scenario Injection (`lora-gateway.js`, `POST /api/simulate/event`)**:
   - Validated end-to-end latency, alert escalation (Warning → 10s Critical → 20s Panic), and rerouting by injecting gradual Zone C methane leaks (`+0.04% CH₄`, `+2.5 ppm CO` per tick), sudden falls, fires, and low-O₂ events.
4. **Physical Bench Hardware Validation (`ESP32.ino` + `esp32_simulator.js`)**:
   - Validated real sensor noise, ADC-to-CH₄ scaling, BMP180 pressure drops, and MPU6050 3G impact + tilt + no-motion windows using live ESP32 hardware over Wi-Fi/HTTP.
5. **Sim-to-Real Production Plan (Shows Seniority):**
   - Acknowledge the sim-to-real gap: real mines have humidity cross-sensitivity on electrochemical/MQ sensors and multipath RF attenuation. In production, you bridge this via **chamber calibration curves** for MQ sensors, **domain randomization** during synthetic training, and **shadow-mode logging** alongside certified MSHA handheld meters before enabling autonomous triggers.

---

### Q3: Explain Dijkstra's Algorithm and its complexity. Why not A*? How do you handle dynamic edge weights?

#### 1. How Dijkstra Works in `Backend/optimizer.js` (`dijkstraEvacRoute`)
- **Graph Construction:** `TUNNEL_GRAPH` defines **9 nodes** (`SURFACE` exit, 6 tunnel junctions `J-SHAFT`, `J-T2`..`J-T6`, and 2 refuge chambers `REFUGE-1`, `REFUGE-2`), connected by 9 bidirectional edges in `TUNNEL_EDGES`.
- **Dynamic Start Node:** A virtual `WORKER` node is connected to the nearest Euclidean tunnel node (`nearestNode`, `nearestDist`).
- **Relaxation Loop:** Initializes `dist['WORKER'] = 0`, all others `Infinity`. Pops the unvisited node with minimum tentative distance, relaxes all neighbor edges `(alt = dist[u] + weight)`, and records `prev[v] = u`.
- **Target Selection:** Evaluates all nodes with `type === 'exit' || type === 'refuge'`, picks the lowest-cost reachable target, and reconstructs the path via `prev[]`.

#### 2. Time & Space Complexity
- **Theoretical (with Binary Min-Heap):** $O((V + E) \log V)$ time and $O(V + E)$ space, where $V$ = tunnel junctions and $E$ = tunnel segments.
- **Actual Code Implementation Note:** In `optimizer.js`, the priority queue is an array sorted via `queue.sort((a, b) => a.d - b.d)` on each pop, giving $O(E \log E)$ / $O(V^2 \log V)$ worst-case. For our 9-node mine graph, this executes in `< 0.1 ms`; for a 10,000-node mega-mine, replacing the array sort with a **Binary Min-Heap** (or Fibonacci heap) restores $O((V + E) \log V)$.

#### 3. Why Dijkstra Instead of A*?
1. **Multi-Destination Evacuation (Multiple Valid Safe Targets):**
   - In a mine emergency, you don't know ahead of time whether the worker should go to `SURFACE`, `REFUGE-1`, or `REFUGE-2`—especially if a fire blocks the main shaft.
   - **Dijkstra** computes shortest paths from the worker to **every** exit and refuge chamber in a **single pass**. Standard **A\*** requires a specific goal $g$ for its heuristic $h(n, g)$ (running A\* $K$ times for $K$ exits or using a multi-target minimum heuristic).
2. **Non-Euclidean Dynamic Edge Weights Break Heuristic Dominance:**
   - A\* speeds up search when edge weights correlate tightly with Euclidean distance $h(n)$. Here, a 100m tunnel passing through a hazard geofence gets a `+500` penalty, and a crowded corridor gets `+15` per worker. Because hazard penalties dominate geometry, Euclidean heuristics become poorly informed, causing A\* to explore almost as much of the graph as Dijkstra anyway—while Dijkstra guarantees exact global optimality across arbitrary non-negative dynamic weights.
   - *(Bonus Insight: In `Dataset/MineAgent_Evacuation_Agent_100K.csv`, we actually log `g_cost`, `h_cost`, and `f_cost` for single-target heuristic benchmarking alongside Dijkstra in production.)*

#### 4. Handling Dynamic Edge Weights
Every time `dijkstraEvacRoute(workerX, workerY, workers, geofences)` runs (on-demand or every 30s), edge weights are recomputed live:
$$\text{weight}(u, v) = \text{baseDist}(u, v) + \text{hazardPenalty}(u, v) + \text{congestion}(u, v)$$
- **Hazard Penalty (`+500`):** Computes edge midpoint $(m_x, m_y)$ and checks Euclidean distance to every active `hazard` or `machinery` geofence center `(gf.cx, gf.cy)`. If `gd < gf.radius`, `+500` is added, forcing Dijkstra to route around hazardous tunnels unless no other path exists.
- **Congestion Penalty (`+15` per worker):** Projects every worker's position `(w.x, w.y)` onto the edge line segment using clamped dot-product projection $t \in [0, 1]$. Any worker within `30` units of the segment adds `+15`, preventing stampedes/bottlenecks in narrow tunnels.

---

### Q4: Why LoRa and MQTT? What are the trade-offs against Wi-Fi or Bluetooth?

| Dimension | LoRa (Sub-GHz CSS) | Wi-Fi (2.4 / 5 GHz) | Bluetooth / BLE (2.4 GHz) |
| :--- | :--- | :--- | :--- |
| **Range (Underground)** | **100m+ per hop** (km+ surface line-of-sight) via Chirp Spread Spectrum | **15–40m**; severe attenuation through rock, concrete, dust, moisture | **10–30m**; strictly short-range personal area network |
| **Power Consumption** | **Very Low** (battery lasts full 8h+ shifts easily) | **High** (rapidly drains wearable battery) | **Low** (good for wrist-to-helmet or proximity anchors) |
| **Bandwidth / Payload** | **Low** (~0.3–27 kbps, small JSON/binary packets) | **High** (Mbps; suitable for video/HTTP) | **Moderate** (up to ~1–2 Mbps) |
| **Infrastructure / Internet** | **Zero internet needed**; anchor repeaters relay to local gateway | Needs dense access points + power/backhaul cabling | Needs dense BLE beacons along every tunnel |
| **Best Role in SafeMine** | **Long-range tunnel telemetry backbone** (helmets → anchors → gateway) | **Bench prototyping & surface control-room LAN** | **Short-range wristband/proximity anchor pairing** |

#### Why MQTT (Aedes) Instead of Pure HTTP?
1. **Tiny Wire Overhead:** MQTT's fixed header is just **2 bytes**, vs hundreds of bytes of HTTP headers every 3 seconds—crucial for low-bandwidth LoRa gateways.
2. **Pub/Sub Decoupling:** Gateways publish to `mineguard/helmet/{id}` and `mineguard/anchor/{id}`; backend subscribes via wildcard `mineguard/helmet/#`. Adding new sensors or gateways requires zero server URL changes.
3. **Tiered QoS & Bidirectional Downlinks:** Telemetry streams use **QoS 0** (fire-and-forget every 3s—if one drops, the next arrives in 3s), while critical commands (`sendNodeDownlink` → `EVACUATE IMMEDIATELY`, `early-warning`) use **QoS 1** (at-least-once delivery with `PUBACK`).

---

### Q5: How do you deal with sensor noise, packet loss, and false alarms?

Our codebase handles reliability at **both the Edge (`ESP32.ino`) and Backend (`Backend/server.js`)**:

1. **Sensor Noise & Glitch Filtering:**
   - **Cold-Boot Pressure Guard:** `ESP32.ino` uses a `firstReading` flag so the initial BMP180 sample sets `prevPressure` rather than triggering a false `PRESSURE_DROP` against `1013`.
   - **Server-Side Range Validation & Clamping (`handleHelmetUpdate`):** Raw values outside physical bounds (`CH4` not in `0..5%`, `CO` not in `0..500 ppm`, `O₂` not in `0..25%`, `Temp` not in `-20..80°C`) are intercepted *before* `calcRisk()`. Instead of firing a fake emergency, `clampFallback()` substitutes the worker's last valid DB reading and logs a maintenance fault (`SENSOR_FAILURE`).
   - **Jump & Stuck Streak Counters:** Tracks `ch4ZeroStreak`, `ch4MaxStreak`, `ch4JumpStreak` (`Δ >= 1.0%`), and `tempJumpStreak` (`Δ >= 15°C`). Repeated impossible jumps (≥ 2–3 packets) or stuck-at-zero sensors (≥ 5–10 packets) raise a maintenance fault rather than an evacuation alarm.

2. **False Alarm Suppression:**
   - **Two-Stage Fall Confirmation (`ESP32.ino`):** Requires *both* high acceleration (`magnitude > 3.0g`) *and* orientation tilt (`z < 0.3`) to open a `5000 ms` `IMPACT_WINDOW`, and only confirms `impact = true` if `!motion` persists—preventing normal hard-hat knocks from triggering SOS.
   - **Alert Deduplication & Cooldowns:** `ALERT_TTL_MS = 60000 ms` prevents duplicate DB/UI alerts while a hazard persists; `checkSensorFusion` throttles at `30s`; `startEscalation` throttles at `120s` and cancels automatically (`cancelEscalation`) if `risk < 3`.

3. **Packet Loss & Disconnection Handling:**
   - **Heartbeat Watchdogs (`server.js`):** `checkSensorNoData()` flags `warning` at `10s` (`OFFLINE_WARN_SEC`) and `critical` at `30s` (`OFFLINE_CRIT_SEC`) without telemetry; auto-resolves in `sensor_faults` as soon as a valid packet returns.
   - **Dual-Device Redundancy (`checkDeviceHealth`):** If the helmet stops transmitting for `> 15s` (`DEVICE_OFFLINE_SEC`) while the wristband is still online, the worker degrades gracefully to `degraded_mode`. If both stop, `risk = 10` (`offline` emergency) triggers rescue alerts.
   - **Signal-Aware Risk Scoring:** `calcOptimizedRisk()` adds `+0.5` risk when `rssi < -90 dBm` and `+1.0` when `battery < 15%`, proactively flagging nodes likely to suffer packet loss.

---

## 7. Tech Mahindra AI Engineer — Bonus Rapid-Fire Questions

1. **Q: How would you upgrade `calcOptimizedRisk` to a learned ML model without losing safety guarantees?**
   - *Answer:* Train a gradient-boosted model (**XGBoost / LightGBM**) or lightweight **MLP** on the 100K `MineAgent` dataset (using temporal rolling features like 15s CH₄ slope `d(CH₄)/dt` and HR trend), export via **ONNX Runtime** in Node.js for `< 5 ms` inference, and wrap it in a **deterministic safety guardrail** (e.g., `finalRisk = max(mlRisk, hardSafetyRuleRisk)`) so critical physical thresholds can never be under-predicted.
2. **Q: Your SQLite database runs via `sql.js` in-memory and writes the whole DB to disk. What happens at 1,000+ miners?**
   - *Answer:* Full-file disk serialization becomes an I/O bottleneck. In production, I would split **hot state** into **Redis** (live worker positions & WebSocket pub/sub across horizontal Node.js instances) and **time-series telemetry** into **TimescaleDB / InfluxDB**, keeping **PostgreSQL** for relational metadata (`workers`, `alerts`, `geofences`).
3. **Q: How do you prevent LLM hallucinations in `POST /api/chat`?**
   - *Answer:* We inject exact live SQLite metrics (`LIVE MINE STATUS`, `HIGH-RISK WORKERS`, `GEOFENCE BREACHES`, last 1h `alerts`) directly into the system prompt (deterministic RAG) and constrain responses to actionable MSHA/MINER Act safety guidance, never letting the LLM directly alter database state or trigger evacuations without deterministic rule checks.

---

## 8. Important Project Terms & Definitions (Glossary)

### Hardware & Sensors
- **ESP32:** Low-cost, dual-core 32-bit microcontroller with integrated Wi-Fi and Bluetooth, used as the smart helmet's edge compute unit (`ESP32.ino`).
- **MQ-2 Sensor:** Metal-oxide semiconductor gas sensor connected to ESP32 ADC pin 34 (`0–4095` raw reading) to detect flammable gases (methane CH₄, LPG, smoke).
- **DHT11 Sensor:** Digital temperature and humidity sensor connected to GPIO 4 (`TEMP_LIMIT = 40°C`).
- **BMP180 (`Adafruit_BMP085`):** I2C barometric pressure sensor measuring atmospheric pressure in hectopascals (**hPa**) to detect sudden tunnel pressure drops (`> 20 hPa` or `< 900 hPa`) indicative of roof falls, blasts, or ventilation failure.
- **MPU6050:** I2C 6-axis MEMS IMU (3-axis accelerometer + gyroscope) used to compute motion delta, inactivity (`NO_MOTION_TIME = 600s`), and impact/fall detection (`> 3.0g` shock + tilt).
- **ADC (Analog-to-Digital Converter):** Hardware peripheral converting continuous analog voltage from the MQ-2 gas sensor into discrete 12-bit integer counts (`0–4095`).

### Networking & IoT Protocols
- **LoRa / LoRaWAN:** *Long Range* physical-layer radio modulation using **Chirp Spread Spectrum (CSS)** in sub-GHz ISM bands, enabling 100m+ per-hop penetration in underground tunnels without internet dependency.
- **Anchor Node (`ANC-001`..`ANC-010`):** Fixed underground repeater/beacon placed along mine tunnels (`T1–T6`) relaying wearable telemetry and tracking RSSI/SNR link quality.
- **RSSI (Received Signal Strength Indicator):** Measure of RF signal power in **dBm** (e.g., `-70 dBm` strong, `< -90 dBm` weak/unreliable).
- **SNR (Signal-to-Noise Ratio):** Ratio of useful radio signal power to background RF noise (logged in dB by anchor heartbeats).
- **MQTT (Message Queuing Telemetry Transport):** Lightweight pub/sub messaging protocol designed for constrained IoT devices; runs over TCP port `1883` via the embedded **Aedes** broker in `server.js`.
- **MQTT QoS (Quality of Service):** Delivery guarantee level — **QoS 0** (at most once, used for 3s telemetry) vs **QoS 1** (at least once, used for critical emergency downlinks).
- **Downlink:** Server-to-device command (`mineguard/helmet/{id}/downlink`) triggering early-warning or evacuation beeps on the worker's helmet.
- **WebSocket (`ws`):** Persistent full-duplex TCP connection on port `3001` pushing real-time server events (`WORKER_UPDATE`, `NEW_ALERT`, `OPTIMIZATION_UPDATE`) to the browser dashboard.

### AI, Sensor Fusion & Safety Modeling
- **Sensor Fusion:** Combining heterogeneous sensor streams (e.g., `CH₄ + CO`, `Temp + CO`, `O₂ + No Motion`, `Panic + CH₄`) to detect compound hazards that single-sensor thresholds miss.
- **Compound Hazard Multiplier:** Non-linear penalty in `calcOptimizedRisk()` adding `+0.8 * compoundCount` when two or more hazards occur simultaneously.
- **Physics-Inspired O₂ Depletion Model (`o2Calculation.js`):** Estimates oxygen percentage by subtracting worker respiration (`0.12% × count`) and flammable gas displacement (`1.2 × CH₄%`) from the `20.9%` atmospheric baseline.
- **Proactive Early Warning:** Triggering device alerts *before* critical thresholds are breached (e.g., `CH₄ >= 0.4%` before `1.0%` explosive limit; `CO >= 20 ppm` before `50 ppm`; `O₂ < 20.2%` before `18.0%`).
- **Multi-Stage Alert Escalation (`startEscalation`):** Automated state machine progressing from `Warning (0s)` → `Critical (10s)` → `Panic / Rescue Required (20s)` if risk remains high and unacknowledged.
- **Multi-Agent Risk Architecture (`MineAgent` Datasets):** Hierarchical design decomposing risk into specialized domain agents (**Gas, Motion, Impact, Environmental**) synthesized by an **Orchestrator Agent** and consumed by an **Evacuation Agent**.
- **RAG (Retrieval-Augmented Generation):** Injecting live SQLite telemetry, active alerts, and geofence breaches into the LLM prompt (`POST /api/chat`) so Groq/Claude grounds answers in real-time mine state.
- **Degraded Mode (`degraded_mode`):** Fault-tolerant operational state when the smart helmet goes offline but the secondary smart wristband remains connected.

### Graph Algorithms & Routing
- **Dijkstra's Algorithm:** Greedy single-source shortest-path algorithm for non-negative edge weights ($O((V+E)\log V)$ with a min-heap), computing optimal routes from a worker to all safe exits and refuge chambers.
- **A\* Search Algorithm:** Informed best-first graph search using $f(n) = g(n) + h(n)$ with an admissible heuristic $h(n)$ toward a single target goal.
- **Dynamic Edge Weighting:** Recomputing graph traversal costs on the fly as `baseDistance + hazardPenalty (+500) + congestionPenalty (+15/worker)`.
- **Geofence:** Virtual spatial boundary (`cx, cy, radius`) representing a hazard or machinery zone; intersecting edges receive heavy routing penalties.
- **Refuge Chamber / Muster Point:** Underground sealed safe haven (`REFUGE-1`, `REFUGE-2`) or `SURFACE` exit serving as valid terminal targets for evacuation routing.

### Mining Safety Standards Referenced
- **CH₄ (Methane):** Colorless, odorless explosive mine gas; warning at `0.5%`, critical/explosive hazard at `>= 1.0%` (LEL warning range).
- **CO (Carbon Monoxide):** Odorless toxic combustion/fire gas; warning at `25 ppm`, critical evacuation threshold at `>= 50 ppm`.
- **O₂ (Oxygen):** Normal air `20.9%`; `< 19.5%` triggers OSHA oxygen-deficiency warning, `< 18.0%` triggers `DANGER` alarm.
- **MSHA / MINER Act 2006 / ATEX:** US Mine Safety and Health Administration regulations, the Mine Improvement and New Emergency Response Act (mandating wireless two-way tracking/communication), and European ATEX directives for intrinsically safe equipment in explosive atmospheres.
