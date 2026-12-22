---
name: warehouse-fleet-roi
description: >-
  Model warehouse, intermodal yard, and cold-chain robotics ROI, shift
  throughput, infrastructure bottlenecks (5G AP dead zones, charger bays),
  supply-chain shocks, and MuJoCo rigid-body physics checks using Actumark's
  deterministic Fleet Foundry v3.0 simulator (https://actumark.com/api/mcp).
---

# Warehouse Fleet ROI & Shift Simulation (Fleet Foundry by Actumark)

Use Actumark's deterministic 16-hour warehouse simulator (`run_warehouse_sim`) alongside `estimate_tco` to evaluate real operating economics rather than lab pick-rate demos.

## Data Source

- **Preferred (MCP):** `https://actumark.com/api/mcp` (`estimate_tco`, `run_warehouse_sim`, and `get_physics_calibration`).
- **Interactive Visual UI (2D/3D + Rust/WASM):** `https://actumark.com/?tab=foundry` (`&view=3d&wasm=100` for 100-unit WASM campus)
- **Canonical Scenarios:** `dark_warehouse_01` (22°C tote fulfillment), `intermodal_yard_02` (26°C yard EV + cross-dock), `cold_chain_03` (-18°C freezer derating & frost friction).

## Required Workflow

1. **Baseline TCO (`estimate_tco`):**
   - Establish hourly human-wage baseline (`wageUsd`, `shiftsPerDay`, `tariffMultiplier`, `financingMode`).
2. **Baseline 16-Hr Shift Run (`run_warehouse_sim`):**
   - Run `hours: 16`, `apInstalled: false`, `extraChargerBays: 0`, `forceShock: false` (passing `rosterOverride: [{ platform_slug, unit_count, financing }]` if evaluating a custom mixed fleet).
   - **Check hardware capability gates first:** inspect `capability_warnings` and `unassigned_tasks`. If a robot fails payload or dexterity checks (e.g., Unitree G1 on heavy totes), call it out immediately instead of reporting misleading throughput.
3. **Infrastructure & Shock Sensitivity Runs:**
   - Re-run with **`apInstalled: true`** (+`$4,500` 5G AP to eliminate dead-zone VLA stalls).
   - Re-run with **`extraChargerBays: 1`** (+`$8,000` bay if chargers bottleneck uptime).
   - Re-run with **`forceShock: true`** to stress-test roller-screw shortage impacts (+45% parts cost, extended MTTR).
4. **Compare Side-by-Side:**
   - Present a compact table comparing **Cost / Tote** (vs. target `$0.42`), **Totes Completed**, **Totes Missed SLA**, **Wi-Fi Stalls**, **Thermal Events**, **Active Units**, and the deterministic FNV-1a **`replay_hash`** for every run.

5. **Optional Physics Verification (`get_physics_calibration`):**
   - Call `get_physics_calibration` (filter by `scenario_id` or `platform_slug`) to inspect real headless MuJoCo rigid-body verification deltas (floor normal load error, rack penetration `mm`, cold-chain rolling-resistance power delta, and MJCF SHA-256). Always label these outputs **`[T4_MUJOCO_CALIBRATED]` — sim-calibrated, NOT field `[T1]` telemetry.**

## Output Standards

- Always state the exact `rosterOverride` and flags used so anyone can reproduce the identical `replay_hash` on `https://actumark.com/?tab=foundry`.
- Highlight marginal ROI clearly (e.g., whether a `$4.5k` 5G AP pays back faster than adding another robot).
- Cite the Actumark snapshot ID and label simulated outputs as `[T4]` Modeled / Benchmark estimates.
