# ISO 2768 & ISO 286 CNC Machining Tolerance Reference (CSV / JSON)

Open, machine-readable engineering lookup tables for **ISO 2768-1 general linear tolerances (`f`, `m`, `c`, `v`)**, **ISO 286-2 hole & shaft limits and fits (`H7/g6`, `H7/h6`, `H7/k6`, `H7/m6`, `H7/p6`)**, and **CNC surface roughness (`Ra µm` / `µin`)**—curated by the engineering team at **[VANTECH CNC](https://vantechcncproducts.com/)** (Suzhou, China).

> **Interactive Browser Calculators (Free, No Login, Ad-Free):**
> - [ISO 286 Limits & Fits Calculator (H7/g6, H7/h6, H7/p6)](https://vantechcncproducts.com/iso-286-limits-fits-calculator/)
> - [ISO 2768 Tolerance & Surface Roughness (Ra) Calculator](https://vantechcncproducts.com/iso-2768-surface-roughness-calculator/)
> - [Free Local-File 3D CNC Part Viewer (STEP / STL)](https://vantechcncproducts.com/3d-cnc-viewer/)

---

## Files Included

| File | Description |
| :--- | :--- |
| `iso_2768_tolerances.csv` | Linear nominal ranges (`0.5 mm` to `4000 mm`) across classes `f` (fine), `m` (medium), `c` (coarse), and `v` (very coarse). |
| `iso_286_fits.csv` | Common CNC machining hole (`H7`, `H8`) and shaft (`g6`, `h6`, `k6`, `m6`, `p6`) micron deviations (`1 mm` to `120 mm`). |
| `iso_2768_286_reference.json` | Combined structured JSON dataset for CAD scripts, DFM checkers, and mechanical engineering tools. |

---

## Quick CNC Engineering Reference

### 1. ISO 2768-1 Linear Tolerances (mm)
| Nominal Length Range (mm) | `f` (Fine) | `m` (Medium — CNC Standard) | `c` (Coarse) | `v` (Very Coarse) |
| :--- | :---: | :---: | :---: | :---: |
| `0.5 – 3` | ±0.05 | ±0.10 | ±0.20 | — |
| `> 3 – 6` | ±0.05 | ±0.10 | ±0.30 | ±0.50 |
| `> 6 – 30` | ±0.10 | ±0.20 | ±0.50 | ±1.00 |
| `> 30 – 120` | ±0.15 | ±0.30 | ±0.80 | ±1.50 |
| `> 120 – 400` | ±0.20 | ±0.50 | ±1.20 | ±2.50 |
| `> 400 – 1000` | ±0.30 | ±0.80 | ±2.00 | ±4.00 |

### 2. Practical CNC Surface Roughness (`Ra`) & Anodizing Allowance Notes
- **Ra 3.2 µm (125 µin):** Standard rough/general milled profiles.
- **Ra 1.6 µm (63 µin):** Default precision CNC milled mating faces, mounting plates, and brackets.
- **Ra 0.8 µm (32 µin):** O-ring sealing grooves, sliding datum rails, bearing seats, and optical contact pads.
- **Anodizing Warning:** Type II anodizing builds ~8–15 µm per surface (~8–16 µm diameter shrink on holes); Type III hardcoat builds ~25–50 µm per surface. Always mask `H7` dowel bores and fine threads before anodizing.

---

## Complete Engineering Design Guides
- [CNC Machining Tolerances & Inspection Guide](https://vantechcncproducts.com/cnc-machining-tolerances-inspection-guide/)
- [CNC Mounting Plate Design Guide (6061-T651 vs. MIC-6 & Flatness)](https://vantechcncproducts.com/cnc-mounting-plate-design-guide/)
- [CNC Aluminum Anodizing & Surface Finishing Guide](https://vantechcncproducts.com/cnc-aluminum-anodizing-surface-finishing-guide/)
- [Custom CNC Machined Brackets Design Guide](https://vantechcncproducts.com/custom-cnc-machined-brackets-design-guide/)
- [Custom CNC Machined Housings & Enclosures Design Guide](https://vantechcncproducts.com/custom-cnc-machined-housings-enclosures-guide/)
- [CNC Machining Materials & Process Selection Guide](https://vantechcncproducts.com/cnc-machining-materials-process-selection-guide/)

---

## About the Maintainer
Maintained by **[VANTECH CNC (Suzhou Vantech Metal Products Co., Ltd.)](https://vantechcncproducts.com/)** — direct precision CNC machining factory in Suzhou, China (20 in-house CNC machines, 2,000 m² workshop, founded 2012, ±0.01 mm metals / ±0.02 mm PEEK, No MOQ, 24h DFM review, 3–7 business day sample delivery).

## License
MIT License — free to use in CAD plugins, internal DFM checklists, and open-source engineering calculators.


## Companion Engineering & CAD Guides

- [STL to STEP File Conversion for CNC (±0.01 mm Guide)](https://vantechcncproducts.com/stl-to-step-file-cnc-machining-guide/) — Practical FreeCAD, Fusion 360, and SolidWorks workflow to fix faceted bores and 25.4x unit-scale errors before CNC machining.
- [Clear Anodized Aluminum CNC Guide (Type II & Type III)](https://vantechcncproducts.com/clear-anodized-aluminum-cnc-parts-guide/) — Film thickness buildup allowances, 6061 vs. 7075 appearance, and H7 bore masking rules.
