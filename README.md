# hr-job-change-eda-
EDA: factors associated with data science candidates' job change intention (Python, pandas, seaborn)
# HR Analytics: Nomzodlar nima uchun ish almashtirmoqchi? (EDA)
*HR Analytics: Why Do Candidates Want to Change Jobs? (EDA)*

🇺🇿 [O'zbekcha](#ozbekcha) | 🇬🇧 [English](#english)

---

## O'zbekcha

**Savol:** Data science o'quv dasturiga yozilgan nomzodlarning ish almashtirishni istashiga qaysi omillar bog'liq?

**Ma'lumot:** 19 109 nomzod (dublikatlar tozalangandan keyin), 14 ustun. Manba: [Kaggle: HR Analytics, Job Change of Data Scientists](https://www.kaggle.com/datasets/arashnic/hr-analytics-job-change-of-data-scientists)

**Asboblar:** Python, pandas, matplotlib, seaborn

### Asosiy topilmalar

- Kompaniya haqida ma'lumot kiritmagan nomzodlarning ~40% i ish almashtirmoqchi (umumiy ko'rsatkich ~25%)
- Kunduzgi o'qiyotganlarda 38%, o'qimayotganlarda 21%
- Sohaga tegishli tajribasi yo'qlarda 34%, borlarda 21.5%
- Shahar rivojlanish indeksi past bo'lgan sari ish almashtirmoqchilar ulushi ortadi (korrelyatsiya -0.34)
- O'quv soatlari (`training_hours`) target bilan deyarli bog'liq emas

### Nimalar qilindi

- Dublikat va yetishmayotgan qiymatlar (NaN) tahlili, NaN ning target bilan bog'liqligini aniqlash
- Outlier'larni IQR usuli bilan topish va saqlash haqida qaror
- Feature ↔ target tahlili (grafiklar va xulosalar)
- Korrelyatsiya tahlili
- Yakuniy xulosa va modellashtirishga tavsiyalar

### Fayllar

- `hr_job_change_eda.ipynb`: asosiy notebook
- `data/`: dataset

---

## English

**Question:** Which factors are associated with the intention of data science program candidates to change jobs?

**Data:** 19,109 candidates (after removing duplicates), 14 columns. Source: [Kaggle: HR Analytics, Job Change of Data Scientists](https://www.kaggle.com/datasets/arashnic/hr-analytics-job-change-of-data-scientists)

**Tools:** Python, pandas, matplotlib, seaborn

### Key Findings

- About 40% of candidates who left company information blank want to change jobs (overall rate: ~25%)
- 38% of full-time students want to change jobs vs. 21% of those not enrolled
- 34% of candidates without relevant experience want to change jobs vs. 21.5% of those with experience
- The lower the city development index, the higher the share of candidates who want to change jobs (correlation: -0.34)
- `training_hours` shows almost no relationship with the target

### What Was Done

- Duplicate and missing value (NaN) analysis, including the finding that missingness itself is related to the target
- Outlier detection with the IQR method and a decision to keep them
- Feature vs. target analysis (charts and conclusions)
- Correlation analysis
- Final conclusion and recommendations for modeling

### Files

- `hr_job_change_eda.ipynb`: main notebook
- `data/`: dataset      





