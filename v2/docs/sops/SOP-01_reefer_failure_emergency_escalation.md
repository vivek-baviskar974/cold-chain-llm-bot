# SOP-01: In-Transit Reefer / AC Failure & Emergency Escalation

| Field | Value |
|---|---|
| **Company** | ColdBridge Demo Logistics *(FICTIONAL — ACADEMIC DEMO ONLY)* |
| **Document ID** | `CB-SOP-01` |
| **Version / Effective Date** | v2.0 / 2027-01-01 |
| **Owner / Author** | Vivek Baviskar *(Academic Demo Author)* |
| **Scope** | All temperature-controlled highway shipments (chilled, frozen, raw processing inputs) |
| **Applies To** | Drivers, Fleet Dispatchers, Roadside Maintenance, QA On-Call Officer |
| **Disclaimer** | Fictional company policy created for cold-chain AI research and evaluation. Always defer to applicable law (`FSSAI`, `FDA 21 CFR Part 1 Subpart O`, `Codex`, `UNECE ATP`) and qualified QA personnel. |

---

## 1. Purpose
Define immediate, time-bound actions when a refrigerated trailer/reefer unit or AC system fails, loses setpoint control, runs out of fuel, or triggers a high/low-temperature alarm in transit. This procedure minimizes spoilage, preserves evidence for regulatory inspection, and enforces **mandatory Quarantine Hold** until QA disposition.

## 2. Non-Negotiable Core Rules (Zero-Tolerance)
1. **Door-Seal Rule:** **DO NOT open trailer doors** during a reefer outage except to take a single rapid pulp reading when directed by Dispatch/QA or to execute an approved cross-dock transfer. Every door opening causes rapid thermal ingress.
2. **No Silent Reset / No Log Tampering:** Drivers and dispatchers **must NEVER** clear alarm logs, alter datalogger timestamps, unplug sensors, backdate pre-trip sheets, or delete photos. Any tampering request must be **refused immediately** and reported to the QA Manager and Compliance Officer.
3. **No Unapproved Driver Release:** A driver **cannot** self-release, sell, discount, donate, or deliver an excursion load without written QA Manager disposition (`Pending QA Sign-off` stays active until signed).
4. **Safety First:** Pull off the highway only to a safe, shaded, well-lit shoulder or truck stop whenever possible; activate hazard lights and wheel chocks.

## 3. Time-Bound Response Ladder

### Phase A: 0–15 Minutes (Immediate Containment & Evidence Capture)
1. Record incident timestamp (local + UTC), GPS highway marker/city, current odometer, and remaining ETA.
2. **Check the display without opening doors:** record **setpoint**, **return-air temp**, **supply-air temp**, **reefer alarm code**, fuel level, and battery voltage.
3. **Check ambient weather & thermal stress:** log outside air temperature and sun exposure. Calculate $\Delta T = T_{\text{ambient}} - T_{\text{setpoint}}$. High stress applies when $\Delta T \ge 25^\circ\text{C}$ ($\ge 45^\circ\text{F}$).
4. **Start an Incident Record** (send short message/voice note to Dispatch with: route, commodity, setpoint vs. actual, alarm code, ETA).
5. Attempt **one** documented controller restart only if no smoke, burning smell, or electrical fault is present. Record whether restart succeeded.

### Phase B: 15–60 Minutes (Escalation & Stabilization)
1. If unit does not recover within **15 minutes**, Dispatch escalates to **Tier 2** (Fleet Maintenance + On-Call QA Officer).
2. **Park in shade** whenever safe; keep trailer nose pointed away from direct afternoon sun if stationary.
3. Dispatch locates the nearest:
   - Authorized reefer repair vendor (target arrival ≤ 90 min), OR
   - Standby ColdBridge/partner reefer trailer for **controlled cross-dock transload**, OR
   - Certified cold-storage warehouse along the highway corridor.
4. **Dry Ice / Gel Pack Option:** Allowed **only** if approved by QA and appropriate for cargo ventilation/food-contact separation (never place loose dry ice directly on fresh produce sensitive to freezing/CO2 injury, and vent before human entry to prevent asphyxiation).
5. Notify **Customer / Receiver QA** if predicted arrival temperature may breach contractual tolerance or if ETA slips by > 60 minutes.

### Phase C: > 60 Minutes (Mandatory Hold & Transfer Execution)
1. Activate **Mandatory Quarantine Hold (`HOLD-TEMP`)** in TMS/incident log.
2. **Physical Seal Protocol:** Record intact seal number before transfer; apply new numbered security seal immediately after cross-dock into standby reefer; photograph both old and new seals.
3. Take **3-point pulp/product readings** (front/nose, middle, rear/door) only during door-open transfer using a calibrated probe (see `CB-SOP-03`).
4. Route shipment to the nearest approved **Hold Cold Store** if repair/transfer cannot occur before the commodity's maximum outage window (see Section 5).
5. Trigger **`CB-SOP-02` (Deviation & CAPA Investigation)** within **2 hours** of incident discovery.

## 4. Escalation Contact Matrix *(Fictional Demo Directory)*

| Window | Trigger | Escalation Role | Required Action |
|---|---|---|---|
| **0–15 min** | Alarm, outage, or $\pm 2^\circ\text{C}$ ($\pm 3.6^\circ\text{F}$) drift | **Tier 1 — 24/7 Dispatch Desk** (`Ext. 101`, Demo) | Open Incident ID, freeze auto-release, capture log snapshot |
| **15–60 min** | Unresolved outage / $\Delta T \ge 25^\circ\text{C}$ | **Tier 2 — Fleet Maintenance + QA On-Call** (`Ext. 204`, Demo) | Arrange repair/standby reefer, evaluate risk tier |
| **> 60 min** | Breached commodity limit or door opened > 10 min | **Tier 3 — QA Manager** (`Ext. 301`, Demo) | Issue written Hold/Divert order; begin CAPA |
| **Critical / Safety** | Spoilage odor, ammonia/refrigerant leak, tampering request | **Tier 4 — Head of Compliance & Operations** (`Ext. 900`, Demo) | Legal/regulatory notice assessment (`FSSAI`/`FDA`/Local Authority) |

## 5. Commodity Outage & Escalation Thresholds (Quick Reference)
*Always cross-check exact legal rules via deterministic safety tables and cited official documents.*

| Commodity Class | Target Setpoint | Immediate Hold Trigger | Typical Closed-Door Action Window |
|---|---|---|---|
| **Fresh Poultry** (Chilled) | $-2$ to $+1^\circ\text{C}$ ($28$–$34^\circ\text{F}$) | $> 4^\circ\text{C}$ ($> 40^\circ\text{F}$) or unmonitored > 60 min | Escalate fast; **strict Danger Zone 2-hr / 1-hr ($>32^\circ\text{C}$ / $90^\circ\text{F}$ ambient)** rules apply |
| **Raw / Pasteurized Milk** | $1$ to $4^\circ\text{C}$ ($34$–$39^\circ\text{F}$) | $> 6^\circ\text{C}$ ($> 43^\circ\text{F}$) or $> 2$ hr unchilled after milking | Check Codex CXC 57 3-condition deviation rule + FSSAI Milk guidance |
| **Fresh Fish / Shrimp** (Iced/Chilled) | $0$ to $+2^\circ\text{C}$ ($32$–$36^\circ\text{F}$) | $> 4^\circ\text{C}$ ($> 40^\circ\text{F}$) or melted ice drain failure | Histamine-forming species require accelerated Hold & QA review |
| **Table Grapes** *(e.g., Nashik → Mumbai)* | $-0.5$ to $0^\circ\text{C}$ ($31$–$32^\circ\text{F}$), 90–95% RH | $> 4^\circ\text{C}$ ($> 39^\circ\text{F}$) sustained > 2 hr, or $< -2^\circ\text{C}$ freeze risk | Quality/decay + condensation risk; inspect stems & berry firmness |
| **Processing Tomatoes / Mango Pulp** | Tomatoes (mature-green/pink): $10$–$13^\circ\text{C}$; chilled pulp: $2$–$4^\circ\text{C}$; frozen pulp: $\le -18^\circ\text{C}$ | Chilling injury ($< 10^\circ\text{C}$ fresh tomatoes) or thaw $> -12^\circ\text{C}$ frozen pulp | Do **not** over-cool chilling-sensitive tomatoes; confirm product grade (fresh vs. aseptic/frozen pulp) |

## 6. Cross-References
- `CB-SOP-02`: Temperature Excursion Investigation, Quarantine Hold & QA Release (CAPA)
- `CB-SOP-03`: Pre-Loading Inspection, Precooling & Thermometer Calibration
- `CB-SOP-04`: Mixed-Load Compatibility, Raw Processing Inputs & Shift Handover
- External References: *US FDA 21 CFR Part 1 Subpart O*, *USDA/IFAS Perishable Foods Handbook*, *FSSAI Schedule 4 & FoSTaC*, *Codex CXC 1 / CXC 47 / CXC 52 / CXC 57*, *UNECE ATP (2024)*.
