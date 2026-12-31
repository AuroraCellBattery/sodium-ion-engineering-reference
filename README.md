# AuroraCell® Sodium-Ion Engineering Reference (Europe)

Open technical reference tables, lower cut-off usable-energy datasets, and commissioning checklists for **AuroraCell Ltd.** sodium-ion storage systems and 12 V European DIN starter batteries.

- **Website:** https://aurora-cell.com (Deutsch: https://aurora-cell.com/de/)
- **Interactive 48 V Inverter & Usable-Energy Calculator:**
  - English: https://aurora-cell.com/battery-calculator/?lang=en
  - Deutsch: https://aurora-cell.com/battery-calculator/?lang=de
- **48 V Inverter Compatibility Guides:**
  - English: https://aurora-cell.com/ress-inverter-compatibility/
  - Deutsch: https://aurora-cell.com/de/wechselrichter-kompatibilitaet/
- **Sodium-Ion vs. LFP Engineering & 20-Year TCO Comparison:**
  - English: https://aurora-cell.com/sodium-ion-vs-lfp/
  - Deutsch (*Salzbatterie vs. LFP*): https://aurora-cell.com/de/ratgeber/salzbatterie-vs-lfp/
- **European Field Installations & Validation References:**
  - English: https://aurora-cell.com/projects/
  - Deutsch: https://aurora-cell.com/de/projekte/
- **NaStart 12 V DIN H5–H9 Starter Batteries (B2B / Distribution):**
  - English: https://aurora-cell.com/rt-portfolio/12v-sodium-ion-batteries/
  - Deutsch: https://aurora-cell.com/de/12v-batterien/

## Why Inverter Lower Cut-Off Voltage Matters for 48 V Sodium-Ion Storage

Unlike LFP batteries with a flat discharge plateau, 16S sodium-ion packs (such as the **AuroraCell® RESS 48V 200Ah · 9.3 kWh nominal / 9.28 kWh rated**) operate across a wider DC voltage window (`32.0–54.4 V`). If a 48 V hybrid inverter enforces a higher low-voltage DC cut-off (for example `40 V`, `42 V`, or `~44 V` instead of `32 V`), the inverter stops discharging earlier and leaves usable capacity in reserve.

### RESS 48V 200Ah Reference DC Usable Energy by Lower Cut-Off Voltage (1 Pack)

Machine-readable CSV: [`data/ress-cutoff-usable-energy.csv`](data/ress-cutoff-usable-energy.csv)

| Lower Cut-Off (V) | Reference Usable DC Energy (kWh) | Share of Rated 9.28 kWh | Remaining Reserve (kWh) |
| ---: | ---: | ---: | ---: |
| 32 V | 9.28 kWh | 100.0% | 0.00 kWh |
| 34 V | 9.10 kWh | 98.1% | 0.18 kWh |
| 36 V | 8.90 kWh | 95.9% | 0.38 kWh |
| 38 V | 8.65 kWh | 93.2% | 0.63 kWh |
| 40 V | 8.35 kWh | 90.0% | 0.93 kWh |
| 42 V | 8.00 kWh | 86.2% | 1.28 kWh |

*Note: Approximate battery-side DC planning figures only. Ambient temperature, discharge current, DC cable losses, BMS reserve, and inverter efficiency affect delivered AC energy. Always validate exact inverter firmware, lower cut-off limits, and BMS communication before commissioning.*

## Documented European 48 V Inverter Matrix

Machine-readable CSV: [`data/inverter-cutoff-examples.csv`](data/inverter-cutoff-examples.csv)
Engineering commissioning notes: [`guides/victron-deye-sinexcel-48v-notes.md`](guides/victron-deye-sinexcel-48v-notes.md)

| Inverter Model | Reference Cut-Off | 1-Pack DC Reference | Field / Calculator Reference |
| :--- | ---: | ---: | :--- |
| **Sinexcel Isuna D12K-TL** (3-phase LV hybrid) | 32 V | 9.28 kWh | Live 2 × RESS (18.6 kWh) installation in Germany & 4 × RESS bench test · [Projects](https://aurora-cell.com/projects/) |
| **Victron MultiPlus-II 48/10000/140-100 230 V** | 38 V | 8.65 kWh | Live 1 × RESS + MPPT installation in the Netherlands · [Projects](https://aurora-cell.com/projects/) |
| **Deye SUN-12K-SG05LP3-EU-SM2** & **SUN-14K/16K/20K-SG05LP3** | 40 V | 8.35 kWh | Live installations in Denmark (12K, M10, 3.1 °C unheated carport), Netherlands (14K/16K, M8, anonymized) & Austria (20K, M8) · [EN Calculator](https://aurora-cell.com/battery-calculator/?lang=en&inverter=deye-sun-12k-sg05lp3-eu-sm2) · [DE Rechner](https://aurora-cell.com/battery-calculator/?lang=de&inverter=deye-sun-12k-sg05lp3-eu-sm2) |
| **Growatt SPH 3000TL BL-UP** | 42 V | 8.00 kWh | Calculator planning reference · [Calculator](https://aurora-cell.com/battery-calculator/?lang=en) |
| **Solis 48 V LV Hybrid** (S6 family, model & firmware dependent) | ~44 V (observed) | < 8.00 kWh* | Communication verified; larger DC reserve above ~44 V than 32–40 V platforms—check whether the trade-off fits your retrofit or site. Separate 370-cycle South China endurance unit recorded 99.6% SoH on a Solis 48 V setup · [Discuss Solis](https://aurora-cell.com/contact/?interest=ress&models=Solis%2048V) |

*\*Below the approved 42 V reference (8.00 kWh DC/pack); exact usable capacity depends on inverter model, firmware and settings. A field installation documents one verified configuration and does not imply blanket approval across all inverter models or firmware revisions.*

## European Field Commissioning Footprint (`DE · AT · NL · DK`)

- **Germany — Sinexcel Isuna D12K-TL:** 2 × RESS (18.6 kWh) parallel residential installation · [German reference](https://aurora-cell.com/projects/)
- **Denmark — Deye SUN-12K-SG05LP3-EU-SM2:** 1 × RESS (9.3 kWh) unheated carport (`3.1 °C`, closed-loop CAN Mode 00 / PYLON) · [Danish reference](https://aurora-cell.com/projects/)
- **Netherlands — Victron MultiPlus-II 48/10000/140-100:** 1 × RESS (9.3 kWh) + MPPT solar charge controller · [Dutch reference](https://aurora-cell.com/projects/)
- **Netherlands — Deye SUN-14K / 16K (anonymized):** Live three-phase residential commissioning (M8 DC stud family, private customer site)
- **Austria — Deye SUN-20K (anonymized):** Live three-phase commissioning (M8 DC stud family; site photos & video scheduled for early 2027)

*Additional residential and commercial installations operate across Europe under customer privacy or NDA. Anonymized commissioning references are available for qualified installers on request.*

## NaStart 12 V European DIN Starter Battery Dataset (H5–H9)

Machine-readable CSV: [`data/nastart-12v-din-h5-h9.csv`](data/nastart-12v-din-h5-h9.csv)

Five standardised European DIN sizes (`H5` through `H9`, `242–394 × 175 × 190 mm`, `30–75 Ah`, `700–1,000 A` CCA at −18 °C) built with high-power `46145` NFPP polyanion sodium-ion cells for automotive distributors, aftermarket wholesalers, fleet suppliers, and OEM partners.

- Official EN Brochure (PDF): https://aurora-cell.com/wp-content/uploads/2026/12/AuroraCell-NaStart-12V-Brochure-EN.pdf
- Official DE Brochure (PDF): https://aurora-cell.com/wp-content/uploads/2026/12/AuroraCell-NaStart-12V-Brochure-DE.pdf

## Repository Contents

- `data/ress-cutoff-usable-energy.csv` — Approved 32–42 V lower cut-off usable DC energy table for AuroraCell® RESS (1 pack).
- `data/inverter-cutoff-examples.csv` — Representative European 48 V inverter cut-off planning figures (Sinexcel, Victron, Deye, Growatt, Solis) and live calculator links.
- `data/nastart-12v-din-h5-h9.csv` — Complete European DIN H5–H9 starter battery specification dataset.
- `guides/victron-deye-sinexcel-48v-notes.md` — Practical electrical, temperature, terminal, and protection checklist for 48 V RESS commissioning.

## License & Attribution

Published by **AuroraCell Ltd.** under **Creative Commons Attribution 4.0 International (CC BY 4.0)**. Installers, system planners, researchers, and technical publications may reuse these CSV datasets and reference tables with attribution and a link to `https://aurora-cell.com`.

## Technical Contact & Official Profiles

- **Website:** https://aurora-cell.com (Deutsch: https://aurora-cell.com/de/)
- **Engineering & installer inquiries:** https://aurora-cell.com/contact/ (Deutsch: https://aurora-cell.com/de/kontakt/)
- **Email:** info@aurora-cell.com
- **LinkedIn:** https://www.linkedin.com/company/aurora-cell
- **Crunchbase:** https://www.crunchbase.com/organization/auroracell-ltd
- **ENF Solar / Storage:** https://de.enfsolar.com/auroracell
- **Europages:** https://www.europages.de/de/firma/auroracell-ltd-30000997
