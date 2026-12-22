---
name: ruid-asset-audit
description: >-
  Audit used humanoid and industrial robot units by Actumark Robot Unit ID
  (ACT- RUID), checking duty odometers, battery SoH, fall history, thermal
  events, and verified residual value bands via https://actumark.com/api/mcp.
  Use for fleet underwriting, leasing, insurance, or secondary-market purchases.
---

# RUID Asset & Residual-Value Audit (Actumark Registry)

Think of an Actumark **`ACT-` RUID** as the Carfax / aircraft logbook for an individual physical AI unit.

## Data Source

- **Preferred (MCP):** `https://actumark.com/api/mcp` → `check_unit_history` (pass `ruid`, or omit to list all live tracked units).
- **Direct Certificate Page:** `https://actumark.com/ruid/<RUID>` (e.g., `https://actumark.com/ruid/ACT-DG4-2026-00142`).

## Required Workflow

1. **Fetch Unit Passport (`check_unit_history`):**
   - Retrieve hardware revision, operational status, inspection status, `signed_telemetry` flag, original price, estimated value band (low–high), odometer counters, and lifecycle events.
2. **Audit Wear & Abuse Indicators:**
   - **Knee / Ankle Duty Hours:** Compare `knee_ankle_duty_hrs` vs. `knee_ankle_limit_hrs` (flag units >75% for near-term actuator rebuild reserve).
   - **Battery Health:** Compare `battery_cycles` vs. `battery_limit_cycles` and report `battery_soh_pct` (flag `<85%` SoH as pack-replacement capex).
   - **End-Effector Wear:** Compare `hand_rebuild_hrs` vs. `hand_rebuild_limit_hrs`.
   - **Stress History:** Check `thermal_overloads_90d` and `fall_count_lifetime`, cross-referencing severity and NDT/inspection events in the timeline.
3. **Evaluate Provenance Lift:**
   - Compare `residual_pct_verified` vs. `residual_pct_unverified` and confirm whether `signed_telemetry` is `true` — note how missing history widens valuation haircuts.

## Output Standards

- Always link directly to `https://actumark.com/ruid/<RUID>`.
- Clearly label every event's provenance tier (`[T1]`–`[T4]`) and note whether inspection status is `clean`, `clean_post_ndt`, or pending.
- Frame valuations as informational benchmarking bands, not formal appraisals or insurance underwriting commitments.
