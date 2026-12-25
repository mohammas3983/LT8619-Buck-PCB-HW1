<div dir="rtl">

<div align="center">
  <img src="docs/banner.svg" alt="طراحی و تحلیل PCB مبدل LT8619EDD" width="100%" />
  <br/><br/>
  <a href="#نتایج-بررسی-قوانین-طراحی-drc"><img alt="DRC" src="https://img.shields.io/badge/Clearance%20%26%20Shorts-0%20Errors-34d399?style=for-the-badge" /></a>
  <p><a href="README.md">English Documentation</a> | <strong>نسخه فارسی</strong></p>
</div>

---
## فهرست مطالب

- [خلاصه مدیریتی](#خلاصه-مدیریتی)
- [معماری و روند طراحی](#معماری-و-روند-طراحی)
- [نتایج بررسی قوانین طراحی (DRC)](#نتایج-بررسی-قوانین-طراحی-drc)
- [فهرست فایل‌ها (SHA-256)](#فهرست-فایل‌ها-sha-256)

## خلاصه مدیریتی

پروژه **LT8619-Buck-PCB-HW1** (`HW1.PrjPcb`) شامل طراحی شماتیک، کتابخانه اختصاصی `LT8619EDD#PBF.SchLib`، چیدمان برد `HW1.PcbDoc`، گزارش DRC و تحلیل شبکه توزیع توان (PDN) با Keysight PowerAnalyzer است.

## معماری و روند طراحی

<div align="center">
  <img src="docs/architecture.svg" alt="روند طراحی LT8619EDD" width="100%" />
</div>

## نتایج بررسی قوانین طراحی (DRC)

برگرفته از فایل `Project Outputs for HW1/Design Rule Check - HW1.drc`:

- **Clearance Constraint (`0.1mm`)**: ۰ خطا
- **Short-Circuit Constraint**: ۰ خطا
- **Un-Routed Net Constraint**: ۰ خطا
- **Width Constraint (`0.2mm` تا `1mm`)**: ۰ خطا
- **Hole Size & Hole-to-Hole**: ۰ خطا
- **Solder Mask Sliver (`0.254mm`)**: هشدارهای مربوط به پایه‌های ظریف `IC1` (`0.085mm–0.13mm`) و `C9–C12` (`0.25mm`)

## فهرست فایل‌ها (SHA-256)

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

## مجوز و نویسنده

منتشرشده تحت [مجوز MIT](LICENSE).

**محمدصادق قاسمی** — مهندسی برق و کامپیوتر، دانشگاه صنعتی اصفهان (IUT) — [@mohammas3983](https://github.com/mohammas3983)

</div>
