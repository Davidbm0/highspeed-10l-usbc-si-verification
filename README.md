# 10-Layer 5 Gbps USB-C Signal Integrity, TDR & IBIS-AMI Verification Study

> **Full pre-layout to post-layout High-Speed Signal Integrity workflow** for a **10-layer FR-4 PCB (`1.542 mm`)** carrying **USB 3.1 Gen1 SuperSpeed (`5 Gbps`, Nyquist `2.5 GHz`, `UI = 200 ps`)** and **USB 2.0 (`480 Mbps`)** through a Type-C receptacle, AC-coupling caps, high-speed mux/switch (`CBTU02044`), and `0.8 mm`-pitch BGA SoC.

---

## 1. Engineering Problem Solved

High-speed `5 Gbps` USB Type-C links on dense 10-layer boards routinely pass frequency-domain insertion loss (`SDD21`) while **failing time-domain eye-height masks or TDR impedance limits** due to subtle physical discontinuities:
* Incorrect internal stripline trace widths (a naive analytical estimate on asymmetric striplines can drop `Zdiff` by 50%).
* Unmatched reference-plane antipads on inner power layers (`PWR_1`) causing severe capacitive TDR dips (`70.5 Ω`).
* Long through-hole via stubs on upper internal layers (`L1 → L3`, `1.255 mm` stub) vs. deep layers (`L1 → L8`, `0.227 mm` stub).
* Passive-CTLE attenuation stacking on top of TX de-emphasis (`FFE`), closing the receiver eye even when `SDD21` has `+3.9 dB` margin.

This study documents both **Phase 1 (Pre-Layout Stackup, Impedance, Via & Channel Budget Directives)** and **Phase 2 (Post-Layout Forensic IPC-2581/ODB++ Audit, TDR Defect Isolation, IBIS-AMI Eye Verification, and `V1I1 → V1I2` Remediation)**.

---

## 2. 10-Layer PCB Stackup & Controlled Differential Impedance (`90 Ω ±10%`)

Stackup definitions ready for Cadence Sigrity & Allegro are included in [`stackup/`](stackup/):
* [`stackup/stackup_10l.spd`](stackup/stackup_10l.spd) (Sigrity PowerSI / Topology)
* [`stackup/stackup_10l.tech`](stackup/stackup_10l.tech) (Allegro Cross-Section Technology)
* Total pressed thickness: **`1.492 mm`** copper + dielectric (**`1.542 mm`** with `25 µm` solder mask, $D_k = 3.5$); core $D_k = 4.1\text{–}4.2$, prepreg $D_k = 4.0$, $D_f = 0.02$ @ `1 GHz`.

| Layer | Type | Cu Thickness | Reference Planes (`h_up / h_dn`) | Optimal `90 Ω` (`W / s`) | 2D TEM `Zdiff` | Delay (`ps/mm`) | Loss @ `2.5 GHz` | Routing Role |
| :--- | :---: | :---: | :--- | :---: | :---: | :---: | :---: | :--- |
| **L1 TOP** | Microstrip | `46 µm` (`1 oz+`) | `L2 GND_1` (`— / 70 µm`) | **`0.100 / 0.150 mm`** | **`91.5 Ω`** | `5.69` | `~0.75 dB/in` | **Primary TX (`0` vias)** |
| **L10 BOT** | Microstrip | `46 µm` (`1 oz+`) | `L9 GND_4` (`70 µm / —`) | **`0.100 / 0.150 mm`** | **`91.5 Ω`** | `5.69` | `~0.75 dB/in` | **Primary RX (`0 mm` stub)** |
| **L8 SIG_3** | Asym. Stripline | `35 µm` (`1 oz`) | `L7 GND_3 / L9 GND_4` (`137 / 76 µm`) | **`0.075 / 0.200 mm`** | **`90.0 Ω`** | `6.72` | `1.02 dB/in` | **Best Stripline (`0.23 mm` stub)** |
| **L3 SIG_1** | Asym. Stripline | `35 µm` (`1 oz`) | `L2 GND_1 / L4 GND_2` (`76 / 137 µm`) | `0.075 / 0.200 mm` | `90.0 Ω` | `6.72` | `1.02 dB/in` | Avoid for Gen1+ (`1.26 mm` stub) |
| **L5 SIG_2** | Asym. Stripline | `35 µm` (`1 oz`) | `L4 GND_2 / L6 PWR_1` (`152 / 250 µm`) | `0.142 / 0.200 mm` | `89.2 Ω` | `6.77` | `0.66 dB/in` | USB 2.0 / Control only (`PWR_1` ref) |

* **Etch Tolerance Verification (`L1/L10`, Cadence Trace Editor):** Sensitivity `dZdiff/dW = -383 Ω/mm` → standard `±10 µm` etch keeps `Zdiff` within **`87.9–95.5 Ω`** (well inside `81–99 Ω`).
* **Via Geometry (`0.8 mm` BGA Compatible):** `Ø0.20 mm` drill / `Ø0.40 mm` pad / **`Ø0.90 mm` shared oval antipad** across all inner planes + NFP removal + **2× symmetric GND stitching vias** (`≤ 0.50 mm`) → keeps via `Z_via,diff ≈ 90 Ω` instead of dipping to `48 Ω`.

---

## 3. Phase 1 — Pre-Layout Channel Budget & Via Engineering

| 10-Layer Impedance & Attenuation Sweep | End-to-End Touchstone Cascade (`@ 2.5 GHz`) |
| :---: | :---: |
| ![Impedance and Loss](assets/01_impedance_and_loss_all_layers.png) | ![Touchstone Channel Budget](assets/02_touchstone_channel_budget.png) |

| Via Stub Quarter-Wave Notch & Antipad Optimization |
| :---: |
| ![Via Stub & Antipad Analysis](assets/03_via_stub_and_antipad_analysis.png) |

* **Device Sub-Channel (`J1 + AC Caps + 10 mm + Switch IC + 45 mm + Vias` @ `2.5 GHz`):** **`-2.56 dB`** (`L1`) / **`-2.66 dB`** (`L10`) / **`-3.15 dB`** (`L8`) vs. **`-6.50 dB`** USB 3.1 Device Limit (**`+3.35` to `+3.94 dB` margin**).
* **End-to-End Channel (incl. `-12.67 dB` Host+Cable):** **`-15.23 dB`** (`L1`) to **`-15.83 dB`** (`L8`) vs. **`-20.00 dB`** Total Limit (**`+4.17` to `+4.77 dB` margin**).
* **Intra-Pair Skew Directive:** `ΔL ≤ 0.15 mm` (`≤ 0.85–1.0 ps`) keeps differential-to-common mode conversion **`|SCD21| ≤ -41.9 dB`** at `2.5 GHz`.

---

## 4. Phase 2 — Post-Layout Forensic Audit, TDR & IBIS-AMI Verification

Automated IPC-2581 / ODB++ extraction audited `27` components and `124` vias (`28` USB signal vias + `96` GND stitching vias) on baseline layout **`V1I1`**:

| Domain | Measured (`V1I1` Worst Lane) | Spec Limit | Status |
| :--- | :---: | :---: | :---: |
| **Device Insertion Loss (`SDD21 @ 2.5 GHz`)** | **`-3.46 dB`** (`TX2`) | `≥ -6.50 dB` | PASS (`+3.04 dB`) |
| **End-to-End Loss (`SDD21 @ 2.5 GHz`)** | **`-16.09 dB`** (`TX2`) | `≥ -20.00 dB` | PASS (`+3.91 dB`) |
| **Return Loss (`SDD11 @ 2.5 GHz`)** | `-11.17 dB` (`-5.0 dB` @ `5.3 GHz`) | `≤ -10.0 dB` | MARGINAL |
| **Stripline Trunk Crosstalk (`DDNEXT / DDFEXT`)** | **`-65.6 dB` / `-78.9 dB`** | `≤ -40 dB` | PASS |
| **TDR Continuity (`35 ps` rise time)** | **`70.5 Ω` capacitive dip** (`TX1`) | `81–99 Ω` (`±10%`) | **FAIL** |
| **IBIS-AMI Eye Width & Jitter (`5 Gbps`, PRBS15)** | **`EW = 137.5–143.8 ps`**, `Tj = 0.42–0.45 UI` | `EW ≥ 68 ps`, `Tj ≤ 0.66 UI` | PASS |
| **IBIS-AMI Eye Height (`1.0 Vpp` TX, passive CTLE)** | **`59.3 mV` (`V1I1`) → `66.8 mV` (`V1I2`)** *(No-EQ: `0 mV`)* | `≥ 100 mV` | **ROOT-CAUSED** |

| Post-Layout S-Parameters & Stripline Trunk Crosstalk | Post-Layout TDR Profile (`70.5 Ω` Defect → `V1I2` Fix) |
| :---: | :---: |
| ![Post-Layout S-Params](assets/04_postlayout_s_params_crosstalk.png) | ![Post-Layout TDR](assets/05_postlayout_tdr_defects.png) |

| Forensic Layout X-Ray (Connector/Switch Zone A & Trunk Zone B) | IBIS-AMI Receiver Eye Diagrams (`16,000` PRBS15 UIs) |
| :---: | :---: |
| ![Layout Forensics](assets/06_layout_forensics_zones.png) | ![IBIS-AMI Eyes](assets/07_ibis_ami_eye_diagrams.png) |

---

## 5. Five Concrete Post-Layout Defects Identified & Fixed (`V1I1 → V1I2`)

1. **[CRITICAL — TDR & Return Loss] Undersized `PWR_1` (`L6`) Antipad:** While `GND_1..4` used proper `0.90 × 1.50 mm` shared oval antipads, `PWR_1` only had `Ø0.45/0.50 mm` clearance (`25 µm` gap around the via pad!), creating `~0.12 pF` shunt capacitance and the **`70.5 Ω` TDR dip**. Matching `PWR_1` antipads restores TDR inside `81–99 Ω` and improves `SDD11` by `4–6 dB` above `4 GHz`.
2. **[HIGH — Impedance Margin] Stripline Over-Width on `L8 SIG_3`:** Routed `W = 0.089 mm` yielded `85.2 Ω` (only `4.2 Ω` above lower limit). Narrowing to **`W = 0.075 mm`** re-centers `Zdiff` to **`90.0 Ω`**.
3. **[HIGH — Stub & Skew] Reroute `USB1_TX1` off `L5 SIG_2`:** Eliminates the `0.85 mm` via stub (`43.8 GHz`) and compensates the `0.591 mm` (`3.4 ps`) pre-capacitor skew locally between `J1` and `C1/C2`.
4. **[MEDIUM — Crosstalk Margin] Spread `28.6 mm` `SIG_3` Trunk (`0.43 → 1.20 mm`):** Drops `DDNEXT` from `-65.6 dB` to **`< -140 dB`** at zero board-area cost.
5. **[MEDIUM — USB 2.0 Return Path] Simplify `USB1_D` & Add GND Stitching Via at `J1`:** Eliminates 4-layer zig-zag (`1.22 mm` stub) and reduces GND return via distance from `1.54 mm` to `≤ 0.60 mm`.
6. **[EQUALIZATION ROOT CAUSE]:** Sweeping all 16 presets of the receiver IBIS-AMI model proved it implements a **passive-normalized CTLE with zero active VGA gain** (`-6.0 dB` DC / `-1.4 dB` @ `2.5 GHz`), stacking on TX FFE (`-8.0 dB`) to cap a `1.0 Vpp` swing at `~67 mV` inner opening; full `100 mV` mask clearance requires combining `V1I2` fixes + HVLP copper (`Rq ≤ 0.5 µm`) with `1.2 Vpp` TX swing or `+3 to +6 dB` active VGA gain.

---

## 6. Licensing & Redistribution Note

To respect third-party vendor IP and licensing terms, **proprietary layout databases (`.cvg` / ODB++), vendor Touchstone models (`.s4p` / `.s12p`), and compiled IBIS-AMI `.dll` binaries are intentionally excluded** from this public repository. Included here are the original 10-layer Cadence/Sigrity stackup templates (`stackup/`), methodology, and verification outputs (`assets/`).

---

*Engineered by **David Pocol** — High-Speed PCB Signal Integrity & Power Integrity Engineer.*
