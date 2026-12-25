<div align="center">
  <img src="docs/banner.svg" alt="LT8619EDD Synchronous Buck PCB (HW1)" width="100%" />
  <br/><br/>
  <a href="#drc-verification-summary"><img alt="DRC" src="https://img.shields.io/badge/Clearance%20%26%20Shorts-0%20Errors-34d399?style=for-the-badge" /></a>
  <a href="#architecture"><img alt="Altium" src="https://img.shields.io/badge/Altium%20%2B%20Keysight%20PDN-0ea5e9?style=for-the-badge" /></a>
  <a href="#license--author"><img alt="License" src="https://img.shields.io/badge/License-MIT-a78bfa?style=for-the-badge" /></a>
  <p><strong>English</strong> | <a href="README.fa.md">نسخه فارسی (مستندات کامل)</a></p>
</div>

---
## Table of Contents

- [Executive Summary & Problem Statement](#executive-summary--problem-statement)
- [Architecture](#architecture)
- [DRC Verification Summary](#drc-verification-summary)
- [File Inventory (SHA-256)](#file-inventory-sha-256)
- [License & Author](#license--author)

## Executive Summary & Problem Statement

**LT8619-Buck-PCB-HW1** (`HW1.PrjPcb`) is an Altium Designer PCB coursework project (`HSP_40230073`) featuring a custom schematic symbol library (`LT8619EDD#PBF.SchLib`), schematic (`HW1.SchDoc`), PCB layout (`HW1.PcbDoc`), Design Rule Check reports, and Keysight Power Analyzer PDN simulation files (`PowerAnalyzerByKeysight_Output/`).

## Architecture

<div align="center">
  <img src="docs/architecture.svg" alt="LT8619EDD Buck PCB Flow" width="100%" />
</div>

```mermaid
flowchart LR
    Lib["LT8619EDD#PBF.SchLib"] --> Sch["HW1.SchDoc"]
    Sch -->|"ECO"| PCB["HW1.PcbDoc"]
    PCB --> DRC["Design Rule Check (HW1.drc)"]
    PCB --> PDN["Keysight PowerAnalyzer"]
```

## DRC Verification Summary

Extracted directly from `Project Outputs for HW1/Design Rule Check - HW1.drc`:

| DRC Rule | Constraint | Violations |
| :--- | :--- | ---: |
| Clearance Constraint | `Gap = 0.1mm` (All) | **0** |
| Short-Circuit Constraint | `Allowed = No` (All) | **0** |
| Un-Routed Net Constraint | `(All)` | **0** |
| Width Constraint | `Min = 0.2mm`, `Max = 1mm`, `Preferred = 0.254mm` | **0** |
| Routing Topology Rule | `Shortest` | **0** |
| Power Plane Connect Rule | `Expansion = 0.508mm`, `Air Gap = 0.254mm`, `4 Entries` | **0** |
| Hole Size & Hole-to-Hole | `0.025mm–2.54mm`, `Gap = 0.254mm` | **0** |
| Minimum Solder Mask Sliver | `Gap = 0.254mm` | Sliver warnings on fine-pitch `IC1` (`0.085mm–0.13mm`) & `C9–C12` (`0.25mm`) |

## File Inventory (SHA-256)

| File | Size (Bytes) | SHA-256 (8-char) |
| :--- | ---: | :---: |
| `.gitignore` | 600 | `33088d94` |
| `docs/architecture.svg` | 2,944 | `b97437eb` |
| `docs/banner.svg` | 3,249 | `e18aa973` |
| `HW1.PcbDoc` | 1,773,568 | `40421542` |
| `HW1.PrjPcb` | 34,404 | `cfd992b2` |
| `HW1.PrjPcbStructure` | 59 | `3c7c6a06` |
| `HW1.SchDoc` | 200,192 | `559cae1a` |
| `HW12.pdnaK` | 1,715 | `04b011eb` |
| `LICENSE` | 1,116 | `e2ac7042` |
| `LT8619EDD#PBF.SchLib` | 4,096 | `41021376` |
| `PowerAnalyzerByKeysight_Output/HW1/HW1/.progress` | 20 | `c225a2b7` |
| `PowerAnalyzerByKeysight_Output/HW1/HW1/design.DC.electric.cti` | 7,717 | `a5c65fea` |
| `PowerAnalyzerByKeysight_Output/HW1/HW1/design.DC.json` | 2,877 | `7bf9d34d` |
| `PowerAnalyzerByKeysight_Output/HW1/HW1/design.DC.opt` | 1,956 | `51e41742` |
| `PowerAnalyzerByKeysight_Output/HW1/HW1/design.DC.ovm` | 1,293,868 | `9007f363` |
| `PowerAnalyzerByKeysight_Output/HW1/HW1/design.DC.sta` | 2,468 | `eab5c793` |
| `PowerAnalyzerByKeysight_Output/HW1/HW1/design.DC.sti` | 1,660 | `f188fd09` |
| `PowerAnalyzerByKeysight_Output/HW1/HW1/design.ovm` | 1,850,729 | `07d2836a` |
| `PowerAnalyzerByKeysight_Output/HW1/HW1/design.ovm.instmsg` | 5,599 | `5d8b841a` |
| `PowerAnalyzerByKeysight_Output/HW1/HW1/design.ovm.pinmsg` | 2,534 | `d96352ed` |
| `PowerAnalyzerByKeysight_Output/HW1/HW1/design.sti` | 1,152 | `b3342d2e` |
| `PowerAnalyzerByKeysight_Output/HW1/HW1/design_ser.xml` | 266,583 | `0b806ee7` |
| `PowerAnalyzerByKeysight_Output/HW1/HW1/options.xml` | 19,128 | `0a0a49ef` |
| `Project Outputs for HW1/Design Rule Check - HW1.drc` | 52,739 | `dea27ae0` |
| `Project Outputs for HW1/Design Rule Check - HW1.html` | 206,300 | `4346895d` |

---

## License & Author

Licensed under the [MIT License](LICENSE).

**MohammadSadegh Ghasemi** — Electrical & Computer Engineering, Isfahan University of Technology (IUT) — [@mohammas3983](https://github.com/mohammas3983)
