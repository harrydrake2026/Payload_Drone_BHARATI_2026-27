# Team Data, Coordinate & Configuration Interfaces (`INTERFACES.md`)

> **Status:** Agreed pre-M1 baseline for Autonomous Payload-Delivery Multirotor (Tracks 1, 2, and 3).  
> All scripts, log parsers, estimators, simulators, and flight-test pipelines must conform to these contracts before Milestone M1.

---

## 1. Units
* **Standard:** Strict **SI units** in all derived data, intermediate artifacts, and model files (`m`, `s`, `kg`, `rad`, `rad/s`, `m/s`, `m/s^2`, `N`, `N*m`, `kg*m^2`).
* **Column Naming Convention:** Every numeric column name in CSV/Parquet tables **must** carry its unit suffix:
  * Time: `t_s`
  * Angular rates: `gyr_x_rad_s`, `gyr_y_rad_s`, `gyr_z_rad_s`
  * Linear accelerations: `acc_x_m_s2`, `acc_y_m_s2`, `acc_z_m_s2`
  * Altitude / Position: `alt_m`, `pos_n_m`, `pos_e_m`, `pos_d_m`
  * Attitude: `roll_rad`, `pitch_rad`, `yaw_rad`
  * Normalized actuator commands (dimensionless): `mot_1_norm`, `act_roll_norm`

---

## 2. Time Base
* **Primary Monotonic Clock:** Every derived message file must include a single monotonic timestamp column `t_s` in seconds since flight-controller boot, converted directly from ArduPilot's microsecond timestamp (`TimeUS * 1e-6`).
* **UTC Timestamp:** Include `utc_iso` (ISO-8601 string) or `utc_epoch_s` where GPS/companion-computer wall time is available.
* **Alignment Rule:** **Never** align signals from different log messages (e.g., `IMU`, `ATT`, `RATE`, `GPS`) by row index. Always interpolate or resample explicitly against `t_s`.

---

## 3. Coordinate Frames
* **Flight-Controller / ArduPilot Derived Data:**
  * **Body Frame:** **FRD** (Forward, Right, Down)
  * **Local Navigation Frame:** **NED** (North, East, Down)
* **ROS / Companion-Computer Side:**
  * **Body Frame:** **FLU** (Forward, Left, Up) per **REP-103**
  * **Local Navigation Frame:** **ENU** (East, North, Up) per **REP-103**
* **Single Conversion Boundary (`H.4`):** Frame transformations between FRD/NED and FLU/ENU must occur in **one shared, unit-tested conversion module** (`H.4`). Do not scatter ad-hoc sign flips across analysis or control scripts.

---

## 4. Analysis Data Format & Flight Metadata
* **Tabular Data:** One file per flight and per message type:
  * **CSV (`.csv`):** For small/low-rate tables (e.g., `PARM`, `MSG`, `EV`, summary metrics).
  * **Parquet (`.parquet`):** For high-rate/large streams (e.g., `IMU`, `RATE`, `ATT`, `VIBE`, `RCOU`).
* **Flight Metadata Sidecar (`.json`):** Every extracted flight directory must include a `<flight_id>_meta.json` file (conforming to `schemas/flight_metadata.schema.json`) containing:
  * `aircraft_config` (e.g., `unloaded`, `payload_50pct`, `payload_100pct`)
  * `payload_mass_kg`
  * `firmware_version` (ArduPilot version + git commit hash)
  * `param_file_hash` (SHA-256 of the `.param` file loaded for that flight)
  * `date` (`YYYY-MM-DD`)
  * `pilot_notes`

---

## 5. Raw Log Naming Convention
All raw DataFlash binary logs must be renamed immediately upon download from the flight controller using:

```text
YYYYMMDD_aircraft_test-id_flight-n.bin
```

* **Example:** `20261215_atlas-v1_step-roll_flight-01.bin`
* Companion metadata sidecar: `20261215_atlas-v1_step-roll_flight-01_meta.json`

---

## 6. Parameter Files (`.param`)
* **Version Control:** Tracked in Git under `params/`.
* **Configuration Split:** Maintain separate, explicit `.param` files per airframe payload configuration:
  * `params/unloaded.param` (0% payload)
  * `params/payload_100pct.param` (full design payload; add `payload_50pct.param` if required for gain-scheduling validation)
* Every flight's metadata JSON must record the exact SHA-256 hash of the `.param` file active during the test.

---

## 7. Shared Aircraft Model Parameters (`models/aircraft_model.yaml`)
* **Ownership:** Owned and maintained by **Track 1** (Flight Control & Embedded Software), populated collaboratively with measurements from **Track 2** (Telemetry, Vibration & DSP) and **Track 3** (Sensors & Estimation).
* **Contents:** Nominal values and uncertainty bounds (`min`, `max` or `std`) in SI units for:
  * Mass (`m_kg`) — unloaded and loaded
  * Moments and products of inertia (`Jxx_kgm2`, `Jyy_kgm2`, `Jzz_kgm2`) — unloaded and loaded
  * Arm length (`arm_length_m`) and CG offsets (`cg_offset_m`)
  * Motor & propeller thrust/torque constants (`Ct_N_per_norm`, `Cq_Nm_per_norm`, hover throttle)
  * First-order actuator time constant (`tau_m_s`) and max torque/thrust saturation limits
  * Loop, filter, sensor, and ESC transport delays (`Td_total_s`)
