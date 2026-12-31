# 48 V Sodium-Ion Commissioning Notes: Victron, Deye, Sinexcel & Solis

Technical planning and commissioning checklist for **AuroraCell® RESS (48V 200Ah · 9.3 kWh nominal / 9.28 kWh rated)** paired with European 48 V hybrid and inverter/charger platforms.

- Live English guide: https://aurora-cell.com/ress-inverter-compatibility/
- Live German guide: https://aurora-cell.com/de/wechselrichter-kompatibilitaet/
- Interactive calculator: https://aurora-cell.com/battery-calculator/?lang=en

## 1. Operating Voltage & Inverter Cut-Off Selection

- **Pack operating window:** `32.0–54.4 V` (16S NCO sodium-ion, `46.4 V` nominal).
- **Never discharge below `32.0 V`** even when an inverter accepts a lower DC input (for example `30 V` on Sinexcel Isuna D-TL). The battery BMS lower limit governs system cut-off.
- **Account for inverter cut-off losses early in sizing:**
  - At `32 V` (e.g., Sinexcel Isuna D12K-TL): `9.28 kWh` DC reference per pack (`100.0%`)
  - At `38 V` (e.g., Victron MultiPlus-II reference): `8.65 kWh` DC (`93.2%`)
  - At `40 V` (e.g., Deye SUN-12K / 14K / 16K / 20K SG05LP3 reference): `8.35 kWh` DC (`90.0%`)
  - At `42 V` (e.g., Growatt SPH 3000TL BL-UP reference): `8.00 kWh` DC (`86.2%`)
- **Choosing between `32–40 V` and `~44 V` inverters (e.g., Solis 48 V):** Communication with Solis 48 V platforms works, and an observed cut-off near `44 V` (below the `42 V` / `8.00 kWh` reference) can still be a practical option for existing Solis retrofits or sites with sufficient capacity margin. Because more energy stays in reserve above `44 V` than at `32–40 V`, compare the usable energy trade-off before deciding.

## 2. Current & Cold-Weather Charging Boundaries

- **Continuous discharge:** Up to `100 A` per pack within the permitted operating range. Do not design continuous or one-minute load schedules around transient BMS protection thresholds.
- **Cold-weather charging discipline (cell temperature):**
  - Between `0 °C` and `+5 °C` cell temperature: limit charging current to `15–21 A` per pack (and keep a conservative buffer up to `+10 °C` where appropriate).
  - Above `+5 °C` reliably (ideally `+10 °C` to `+55 °C`, cell maximum `+60 °C`): up to `50 A` standard charge per pack.
  - Do not infer subzero cell charging from ambient or enclosure ratings; always follow BMS limits and verify active heating status for the exact delivered pack revision.

## 3. Mechanical Terminals, DC Protection & Parallel Banks

- **Standard factory DC leads:** AuroraCell® RESS packs ship with standard M8 ring-lug DC leads and pack-to-pack parallel jumpers. AuroraCell Ltd. does not supply custom inverter-specific cables.
- **Verify inverter DC stud size before site work:**
  - Models commonly using **M8** DC studs or M8 busbars (always verify exact model/revision): Victron MultiPlus / MultiPlus-II 48 V, Deye `14–20 kW` SG05LP3 (including live anonymized installations in the Netherlands and Austria), Growatt 48 V, SMA Sunny Island 48 V.
  - Models using **M10** DC studs (e.g., Deye `SUN-5/6/8/10/12K-SG05LP3-EU-SM2`, such as the live Denmark 12K installation): use a rated M8 DC busbar with separately sized local M10 inverter leads, or an installer-validated M10 termination. Never force or assume direct fit.
- **External DC protection required:** Each RESS pack contains **no internal main DC fuse or mechanical circuit breaker**. Parallel banks require matched DC path lengths, rated DC busbars, external DC overcurrent protection, disconnects, and local protective earth / equipotential bonding sized by a licensed installer to local electrical regulations (e.g., VDE / NEN 1010 / IEC 60364-5-54).

## 4. BMS Communication Verification

- **Reported live Deye SG05LP3 configuration:** Closed-loop CAN verified in Denmark (`3.1 °C` live battery temperature, zero alarms) using `BMS Lithium Batt`, `Lithium Mode 00 (PYLON / Pylontech CAN)`.
- **Do not assume universal pinouts or bitrates:** Always confirm exact pack revision, BMS firmware, inverter firmware, and communication cable mapping with AuroraCell engineering before commissioning a new inverter model or multi-pack bank.

## 5. European Field Commissioning Footprint & Support

Active European installations include featured references in Germany (Sinexcel Isuna D12K-TL), Denmark (Deye SUN-12K-SG05LP3-EU-SM2), and the Netherlands (Victron MultiPlus-II 48/10000/140-100), alongside anonymized live three-phase deployments in the Netherlands (Deye SUN-14K / 16K) and Austria (Deye SUN-20K, site media scheduled for early 2027), plus additional private and commercial sites under customer privacy or NDA.

Before quoting or commissioning a multi-pack residential or commercial project, send your target inverter model, firmware revision, pack count, and ambient temperature profile via https://aurora-cell.com/contact/ (or https://aurora-cell.com/de/kontakt/).
