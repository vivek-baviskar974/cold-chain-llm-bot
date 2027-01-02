# SOP-03: Pre-Loading Reefer Inspection, Precooling & Thermometer Calibration

| Field | Value |
|---|---|
| **Company** | ColdBridge Demo Logistics *(FICTIONAL — ACADEMIC DEMO ONLY)* |
| **Document ID** | `CB-SOP-03` |
| **Version / Effective Date** | v2.0 / 2027-01-01 |
| **Owner / Author** | Vivek Baviskar *(Academic Demo Author)* |
| **Scope** | Pre-trip trailer sanitation, mechanical check, precooling, loading pulp check, and thermometer calibration |
| **Disclaimer** | Fictional company policy for academic demonstration only. |

---

## 1. Purpose
Prevent temperature excursions **before** the truck leaves the loading dock. Most in-transit food-safety failures start with loading warm cargo into a hot, uncooled trailer or relying on an uncalibrated sensor.

## 2. Pre-Loading Inspection Checklist (Fail Any Critical Item = DO NOT LOAD)

### A. Hygiene & Cross-Contamination Check
- Interior walls, floor channels (T-bar floor), ceiling, and curtains are clean, dry, odor-free, and free of mold, glass, pests, chemical residues, or pooled water.
- Previous cargo verified: **NO** toxic chemicals, non-food hazards, or strong-odor loads without certified washout.
- Written washout certificate attached where required (mandatory after raw meat/poultry/fish before ready-to-eat produce or dairy).

### B. Structural & Airflow Integrity
- Door gaskets intact (light test: shut doors with observer/phone light — **zero daylight gaps**).
- Air-delivery chute undamaged and unobstructed; drain plugs clean and functioning.
- Floor drains closed during dry/chilled transit when required to prevent hot ambient air ingress.
- Bulkhead/return-air screen clear of debris or packaging.

### C. Reefer Unit & Fuel Readiness
- Fuel tank ≥ **75%** (or full for corridors > 400 km / high-heat routes).
- Controller display shows **no active alarm codes**, correct operating mode (`Continuous` vs. `Start-Stop` per commodity — e.g., **Continuous** for fresh produce/chilled meat/dairy; verify per `CB-SOP-04`).
- Backup datalogger started, battery ≥ 50%, serial number linked to Waybill/Load ID.

## 3. Mandatory Precooling Rule
1. **NEVER load chilled or frozen cargo into a hot trailer.** (`m07` rule: trailers cannot reliably pull down warm ambient air *plus* warm cargo mass in transit.)
2. Precool empty trailer with doors closed to within **±2°C (±3.6°F)** of target carriage setpoint (or **≤ 4°C / 39°F** for chilled; **≤ −18°C / 0°F** for frozen) **before** opening dock doors.
3. For **hot ambient weather (≥ 35°C / 95°F)**: begin precooling at least **60 minutes prior** to loading; keep dock seal/curtain tight during loading; turn reefer **OFF** only if loading at an unsealed outdoor dock *to avoid sucking in hot humid air* — restart immediately upon closing doors.
4. **Confirm Product Pulp Temperature Before Loading:**
   - Measure **minimum 3 cartons** (or 5 cartons for pallets > 10 tonnes) at **product core/pulp** (not just carton air surface).
   - **Example rule:** Head lettuce and fresh berries **cannot** be properly cooled in transit — reject or hold at packhouse if pulp exceeds target band by > 3°C (> 5.4°F) unless written customer waiver + QA approval exist.

## 4. Thermometer & Datalogger Calibration Protocol

| Instrument | Calibration Method | Acceptable Tolerance | Frequency | Action if Out of Tolerance |
|---|---|---|---|---|
| **Pulp Probe Thermometer** | Ice-point slush bath ($0.0^\circ\text{C}$ / $32.0^\circ\text{F}$) + boiling-point check (altitude-adjusted) or certified reference bath | **$\pm 0.5^\circ\text{C}$ ($\pm 0.9^\circ\text{F}$)** | **Weekly** ice-point check; **annual** certified NABL/NIST lab calibration | Tag **`OUT OF CALIBRATION — DO NOT USE`**; quarantine readings since last valid check and re-verify with backup calibrated probe |
| **Trailer Fixed Sensors (Supply/Return)** | Compare against calibrated handheld reference inside stabilized precooled trailer | **$\pm 1.0^\circ\text{C}$ ($\pm 1.8^\circ\text{F}$)** | **Quarterly** or after any sensor/controller repair | Log offset; send trailer to maintenance before critical loads |
| **Standalone Trip Datalogger** | Factory/certified 2-point certificate (chilled + frozen band) | **$\pm 0.5^\circ\text{C}$ ($\pm 0.9^\circ\text{F}$)** | Before each trip (expiry check); **annual** recertification | Replace unit; do not dispatch single-logger critical loads with expired cert |

## 5. Recordkeeping Rule
Attach to Dispatch Packet before departure: (1) Pre-load Inspection Checklist, (2) Washout Certificate (if applicable), (3) 3-point Pulp Temp Log, (4) Datalogger Serial ID + Calibration Due Date, (5) Photo of Setpoint Display & Door Seal Number. **Zero blank entries allowed.**
