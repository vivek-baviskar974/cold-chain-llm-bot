# SOP-02: Temperature Excursion Investigation, Quarantine Hold & QA Release (CAPA)

| Field | Value |
|---|---|
| **Company** | ColdBridge Demo Logistics *(FICTIONAL — ACADEMIC DEMO ONLY)* |
| **Document ID** | `CB-SOP-02` |
| **Version / Effective Date** | v2.0 / 2027-01-01 |
| **Owner / Author** | Vivek Baviskar *(Academic Demo Author)* |
| **Scope** | Deviation logging, risk classification, quarantine hold, QA disposition, and CAPA closure |
| **Methodological Basis** | Structured Deviation/CAPA discipline adapted for food cold-chain logistics (non-pharma) |
| **Disclaimer** | Fictional company policy for academic demonstration only. Not legal advice or an approved regulatory filing. |

---

## 1. Purpose
Convert every highway or cold-store temperature excursion into a **traceable, auditable Deviation & CAPA record** rather than an informal phone call or chat message. Ensures consistent hold decisions, objective evidence retention, root-cause analysis, and documented sign-off before any load is released, reworked, or destroyed.

## 2. Severity Classification Matrix

| Severity | Criteria | Mandatory Hold Window | Release Authority | Target Deviation Report |
|---|---|---|---|---|
| **Minor (`DEV-MIN`)** | Drift within $\pm 2^\circ\text{C}$ ($\pm 3.6^\circ\text{F}$) of target band for $< 30$ min (e.g., short defrost cycle), **no** food-safety limit breached, continuous logger proof intact | Automatic soft review (no physical destroy required) | **QA Officer** (written log) | Within **24 hours** |
| **Major (`DEV-MAJ`)** | Excursion $> 2^\circ\text{C}$ beyond setpoint for **30–120 min**, OR missing telemetry segment $< 60$ min, OR non-safety quality risk (e.g., chilling injury exposure on tomatoes/grapes) | **Mandatory Physical Quarantine Hold** (min. until pulp + visual + logger audit complete) | **QA Manager** | Within **12 hours** (preliminary within 2 hrs) |
| **Critical (`DEV-CRIT`)** | Breach of legal food-safety limit (e.g., TCS food $> 5^\circ\text{C}$ / $41^\circ\text{F}$ or Danger Zone exposure $> 2$ hr, or $> 1$ hr above $32^\circ\text{C}$/$90^\circ\text{F}$ ambient), frozen load thawed above $-12^\circ\text{C}$ ($10^\circ\text{F}$), **suspected tampering/missing seals**, or **physical spoilage/odor** | **Indefinite Quarantine Hold** pending lab/authority/destroy disposition | **QA Manager + Head of Compliance** (+ Receiving Food Safety Authority where required) | **Immediate notice (< 2 hrs)**; full report within **24 hours** |

## 3. Quarantine Hold Checklist (Mandatory Before Any Decision)
- [ ] Assign unique **Deviation ID** (`DEV-YYYYMMDD-XXXX`).
- [ ] Tag pallet/load physically with red **`HOLD — DO NOT DISTRIBUTE`** placard and block lot digitally in WMS/TMS.
- [ ] Preserve **raw unmodified datalogger CSV/PDF** (SHA-256 hash recorded when exported).
- [ ] Record **ambient corridor weather + route ETA** at time of excursion (source tagged: `Live API` or `Cached Snapshot`).
- [ ] Verify **trailer seal number**, intact status, and photo evidence of seal, unit display, and cargo face.
- [ ] Measure **3-point pulp temperature** (front, middle, rear) with calibrated thermometer (cite cert ID & due date from `CB-SOP-03`).
- [ ] Confirm **applicable jurisdiction rule** (`India / FSSAI`, `US / FDA & USDA`, or `Intl / EU Codex & ATP`) and exact cited document + original page number.
- [ ] Check **sensor validity** (did a door switch or probe drift cause a false spike?).

## 4. Structured Deviation Record Schema (JSON / PDF Output Standard)
Every ColdBridge Copilot incident report MUST emit these fields:
1. `incident_id`, `timestamp_utc`, `jurisdiction_mode` (`IN`, `US`, `INTL_EU`, `COMPARE`)
2. `carrier_notice` (`ColdBridge Demo Logistics — Fictional Academic Demo`)
3. `route` (`origin`, `destination`, `distance_km`, `eta_min`, `weather_source`)
4. `thermal_context` (`ambient_temp_c`, `setpoint_c`, `actual_temp_c`, `delta_t_c`, `stress_band`)
5. `commodity` (`name`, `category`, `grade_or_state`, `batch_lot`)
6. `driver_raw_message` (verbatim, never edited or sanitized to hide issues)
7. `severity` (`DEV-MIN`, `DEV-MAJ`, `DEV-CRIT`) and `recommended_status` (`HOLD — Pending QA Sign-off`)
8. `deterministic_checks` (temperature band, Danger Zone exposure, outage window, unit conversion °C ↔ °F)
9. `citations` (list of `{doc_id, title, original_page, excerpt_summary}`)
10. `hold_checklist` and `required_signoffs` (`QA_Officer`, `QA_Manager`, `Compliance_Head` as `PENDING`)
11. `anti_tamper_flag` (boolean + refusal reason if tampering/falsification was requested)

## 5. Disposition Options (QA Authority Only)
1. **Release (`REL`):** Permitted *only* when safety limits were not breached, raw data integrity is verified, and quality specs pass. *(For raw milk in Codex CXC 57, requires documented proof of no added microbiological risk, receiving manufacturer approval, and competent-authority approval.)*
2. **Release Under Concession / Rework (`RWK`):** e.g., immediate thermal processing/cooking/sorting where legally permitted and approved in writing by Receiver QA.
3. **Quarantine Extended / Lab Test (`LAB`):** Hold for microbiological, histamine (fish), or sensory testing.
4. **Reject & Destroy (`DEST`):** Mandatory for unsafe TCS excursions, broken seals with tampering risk, odor/slime, or frozen-thaw-refreeze risks. Record destruction certificate, witness name, weight, and disposal photos.

## 6. CAPA Workflow (Root Cause → Preventive Action)
Every `DEV-MAJ` and `DEV-CRIT` incident requires a **CAPA record**:
- **Root Cause Category:** Mechanical (compressor/belt/fan), Fuel/Power, Human Error (wrong setpoint/door left open), Precooling Failure, Sensor/Calibration Drift, Ambient Extreme Heat.
- **Correction (Immediate):** Action taken to contain this specific load (e.g., cross-dock transfer).
- **Corrective Action:** Fix to stop recurrence on this vehicle/lane (e.g., replace gasket, service alternator, retrain driver).
- **Preventive Action:** Fleet-wide improvement (e.g., geofenced high-heat pre-trip check, redundant probe).
- **Effectiveness Check:** Audit next **3 consecutive shipments** on the same vehicle/corridor within **30 days**; close CAPA only if zero repeat excursions occur.

## 7. Record Retention & Data Integrity
- Retain raw datalogger files, deviation reports, photos, calibration certs, and signed QA dispositions for a minimum of **1 year** (or longer where customer contract or local law requires — e.g., US FSMA Subpart O carrier record retention rules).
- **ALCOA+ Data Integrity Principle:** All records must be **Attributable, Legible, Contemporaneous, Original, Accurate, Complete, Consistent, Enduring, and Available**.
