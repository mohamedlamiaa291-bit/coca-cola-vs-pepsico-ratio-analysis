# Coca-Cola vs PepsiCo: Same ROE, Opposite Engines

## كوكاكولا مقابل بيبسيكو: العائد نفسه، بمحرّكات متعاكسة

![Profitability, FY2025: very different margins, similar ROE](images/profitability.png)

![Liquidity and leverage, FY2025: PepsiCo carries far more leverage](images/liquidity_leverage.png)

A financial ratio analysis of two listed companies, built from their **real, published FY2025 Form 10-K filings** (SEC). Everything is done in Excel with live formulas, no code needed.

تحليل نسب مالية لشركتين مدرجتين، مبني على **قوائمهما الحقيقية المنشورة (تقرير 10-K للسنة المالية 2025)** لدى هيئة الأوراق المالية الأمريكية. التحليل كله في Excel بمعادلات حية.

**Dataset on Kaggle:** https://www.kaggle.com/datasets/lamiaamohamed2026/coca-cola-vs-pepsico-financials-and-ratios

## Files / الملفات

| File | Description / الوصف |
|---|---|
| `Coca-Cola_vs_PepsiCo_Ratio_Analysis.xlsx` | Summary, source data, 20 ratios, DuPont, common-size, checks / ملخص وبيانات المصدر و20 نسبة وتحليل دوبونت وقوائم نسبية وفحوص |
| `financial_statements.csv` | 74 rows: income statement and balance sheet lines in USD millions (tidy format) / بنود القوائم المالية بصيغة منظمة |
| `ratios.csv` | 70 rows: 20 ratios per company and year / النسب المالية لكل شركة وسنة |
| `Ratio_Analysis_Report_EN_AR.pdf` | 5-page bilingual report / تقرير ثنائي اللغة من 5 صفحات |
| `images/` | Charts / الرسوم |
| `LICENSE` | CC BY 4.0 |

## Key findings (FY2025) / أهم النتائج

**Same ROE, different routes**
- ROE: 40.7% (Coca-Cola) vs 40.4% (PepsiCo).
- Coca-Cola: net margin 27.3% x asset turnover 0.46 x equity multiplier 3.26.
- PepsiCo: net margin 8.8% x asset turnover 0.87 x equity multiplier 5.26.

**العائد نفسه بطرق مختلفة**
- العائد على حقوق الملكية: 40.7% لكوكاكولا مقابل 40.4% لبيبسيكو.
- كوكاكولا تعتمد على الهامش، وبيبسيكو على دوران الأصول والرافعة المالية.

**Margins**
- Operating margin: 28.7% vs 12.2% (PepsiCo 14.4% excluding the intangible impairment).

**الهوامش**
- هامش التشغيل: 28.7% مقابل 12.2% (14.4% لبيبسيكو بدون انخفاض قيمة الأصول غير الملموسة).

**Leverage and liquidity**
- Total liabilities / total equity: 2.06x vs 4.23x.
- Current ratio: 1.46x (1.21x excluding held-for-sale assets) vs 0.85x.

**الرافعة والسيولة**
- إجمالي الالتزامات / إجمالي حقوق الملكية: 2.06x مقابل 4.23x.
- نسبة التداول: 1.46x (1.21x بدون الأصول المحتفظ بها للبيع) مقابل 0.85x.

**One-offs**
- PepsiCo's 2025 net income fell 14%, mainly on a $2.0bn intangible impairment and higher interest.
- Coca-Cola's 2024 base was depressed by large other operating charges.

**أحداث غير متكررة**
- انخفض صافي دخل بيبسيكو في 2025 بنسبة 14% بسبب انخفاض قيمة أصول غير ملموسة بنحو 2.0 مليار دولار وارتفاع الفوائد.
- كانت قاعدة 2024 لكوكاكولا منخفضة بسبب أعباء تشغيلية أخرى كبيرة.

## Method and sources / المنهج والمصادر

- Ratios use year-end balances. Coca-Cola total liabilities are derived (total assets minus total equity).
- The equity multiplier uses parent-company equity, so it differs slightly from 1 + total liabilities / total equity (which includes non-controlling interests).
- PepsiCo FY2024 interest expense (1,606) comes from an XBRL-based data site and reconciles to the reported net interest of 919.

النسب محسوبة على أرصدة نهاية السنة. إجمالي التزامات كوكاكولا مشتق (الأصول ناقص حقوق الملكية). مضاعف حقوق الملكية محسوب على حقوق مساهمي الشركة الأم.

Primary sources:
- Coca-Cola FY2025 10-K: https://www.sec.gov/Archives/edgar/data/21344/000162828026010047/ko-20251231.htm
- PepsiCo FY2025 10-K: https://www.sec.gov/Archives/edgar/data/77476/000007747626000007/pep-20251227.htm

## Disclaimer / إخلاء مسؤولية

Educational analysis of public filings, not investment advice. Please verify figures against the original filings. Licensed under CC BY 4.0: please credit the author, Lamiaa Mohamed.

تحليل تعليمي لملفات منشورة، وليس نصيحة استثمارية. يرجى مراجعة الأرقام مع الملفات الأصلية.
