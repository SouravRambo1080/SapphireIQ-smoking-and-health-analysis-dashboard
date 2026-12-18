# Smoking and Health Analysis Dashboard

**Student:** Ricky | **Tool used:** Microsoft Power BI (with Excel companion workbook)

## 1. Project overview
This dashboard analyzes patient-level smoking habits, diagnosed organ categories, health conditions, and key clinical indicators (blood pressure and cholesterol) across a cohort of 10,000 patients. Built for the Sapphire IQ management team, it monitors core KPIs, compares organ-wise health conditions, and explores patterns across age groups, gender, and regions. This report is designed for educational and exploratory analysis only and does not establish medical diagnoses or prove causation.

## 2. Dataset
- **Source file:** `data/Smoking_Health_Analysis.csv` (original, unedited)
- **Cleaned / enriched workbook:** `data/cleaned_data.xlsx`
- **Size:** 10,000 unique patient records (`PT00001`–`PT10000`), 15 original columns
- **Date range (`Diagnosis_Date`):** Historical and scheduled diagnosis records across 2,071 distinct dates (2021–2026)
- **Project objectives covered:**
  1. Overall patient health KPIs (Total Patients, Current Smokers, Recorded Organ Category, Recorded Health Condition)
  2. Derived fields (`Age_Group`, `BP_Risk_Category`, `Pack_Years`, `Smoking_Exposure_Tier`)
  3. Smoking patterns and health indicators (average cigarettes/day by status, organ-wise condition breakdown, smoking status mix, average cholesterol by BP risk category)
  4. Patient demographics and exposure patterns (current smokers across age groups, recorded conditions across estimated pack-year exposure levels)

## 3. Data preparation
- **Checks done:** Verified 0 missing values across all 15 columns, 10,000 distinct `Patient_ID` values (no duplicates), and consistent numeric/date data types (`Age`, `Cigarettes_Per_Day`, `Years_Smoking`, `Total_Cholesterol_mg_dL`, `Systolic_BP_mmHg`, `Diastolic_BP_mmHg`, `BMI`, `Resting_Heart_Rate_bpm`). The original CSV in `data/` was kept completely untouched.
- **Fields created:**
  - `Age_Group`: `18-29`, `30-44`, `45-59`, `60+` (plus `Age Group Sort` for proper axis ordering)
  - `BP_Risk_Category`: `High` (Systolic ≥ 140 or Diastolic ≥ 90), `Elevated` (Systolic 120–139 or Diastolic 80–89), `Lower Range` (all others)
  - `Pack_Years`: `(Cigarettes_Per_Day / 20) * Years_Smoking`
  - `Smoking_Exposure_Tier`: `0 (None / Non-Smoking)`, `Low (<10 Pack-Years)`, `Moderate (10-19.9 Pack-Years)`, `High (20+ Pack-Years)`
  - `Has_Recorded_Organ` / `Has_Recorded_Condition`: Binary flags (`Yes`/`No`) for quick KPI filtering
- **How unrecorded/non-diagnosed records were treated:** Patients labeled `No Recorded Organ Condition` (2,773; 27.73%) and `No Diagnosed Condition` (4,228; 42.28%) were retained in the denominator for total cohort metrics and excluded only from active-condition counts so rates reflect the full 10,000-patient population accurately.

## 4. KPI definitions
All KPI measures are linked dynamically to `Enriched_Data`:

- **Total Patients** = `DISTINCTCOUNT(Enriched_Data[Patient_ID])` → **10,000** (100.00%)
- **Current Smokers** = `CALCULATE([Total Patients], Enriched_Data[Smoking_Status] = "Current Smoker")` → **3,015** (**30.15%**)
- **Former Smokers** = `CALCULATE([Total Patients], Enriched_Data[Smoking_Status] = "Former Smoker")` → **2,722** (**27.22%**)
- **Never Smoked** = `CALCULATE([Total Patients], Enriched_Data[Smoking_Status] = "Never Smoked")` → **4,263** (**42.63%**)
- **Recorded Organ Patients** = `CALCULATE([Total Patients], Enriched_Data[Diagnosed_Organ] <> "No Recorded Organ Condition")` → **7,227** (**72.27%**)
- **Recorded Condition Patients** = `CALCULATE([Total Patients], Enriched_Data[Health_Condition] <> "No Diagnosed Condition")` → **5,772** (**57.72%**)
- **Avg Cigarettes Per Day** = `AVERAGE(Enriched_Data[Cigarettes_Per_Day])` → **17.11** among Current Smokers (median 15.0; range 1–45)
- **Avg Total Cholesterol** = `AVERAGE(Enriched_Data[Total_Cholesterol_mg_dL])` → **195.35 mg/dL** (Lower Range BP), **197.18 mg/dL** (Elevated BP), **197.87 mg/dL** (High BP)

## 5. Dashboard preview
![Executive Overview Dashboard](screenshots/dashboard.png)

![Top Conditions & Regional Mix](screenshots/dashboard_page2.png)

A printable multi-page PDF export is also available at `screenshots/dashboard.pdf`.

## 6. Key findings
1. **High proportion of active smokers and older cohort volume:** Out of 10,000 patients, **3,015 (30.15%)** are Current Smokers averaging **17.11 cigarettes/day**. The **60+** age group accounts for the largest share of current smokers (**1,124 patients; 37.28% of all smokers**), while the **45–59** group has the highest smoking rate within its cohort (**31.37%**).
2. **Respiratory and cardiovascular organs carry the largest burden:** **Lungs** represent the largest organ category with **2,792 patients (27.92%)** and the highest recorded condition rate (**70.06%**; 1,956 diagnosed), led by **COPD (717)**, **Reduced Lung Function (689)**, and **Asthma (550)**. **Heart** is second with **2,197 patients (21.97%)**, led by **Coronary Artery Disease (530)**.
3. **Blood pressure risk and cholesterol rise modestly together:** **75.00%** of patients fall into either **Elevated (50.53%; 5,053 patients)** or **High (24.47%; 2,447 patients)** BP risk categories. Average total cholesterol increases gradually from **195.35 mg/dL** (Lower Range BP) to **197.18 mg/dL** (Elevated) and **197.87 mg/dL** (High).
4. **Regional consistency with slight North peak:** Current smoking rates are fairly consistent across regions, ranging from **29.07%** (South) to **32.19%** (Central). The **North** region shows the highest recorded condition rate at **59.75%** (1,434 of 2,400 patients) and the highest regional average cholesterol (**198.17 mg/dL**).
5. **Pack-year exposure reflects exploratory synthetic patterns:** Recorded condition rates stay tightly clustered across exposure tiers (**57.84%** for 0 Pack-Years, **58.96%** for Low, **57.79%** for Moderate, and **53.95%** for High), while average cholesterol rises from **194.47 mg/dL** (0 Pack-Years) to **206.00 mg/dL** (High 20+ Pack-Years).

## 7. Recommendations
1. **Target smoking-cessation programs to ages 45–59 and 60+:** Because the 45–59 cohort has the highest smoking rate (**31.37%**) and 60+ holds the largest smoker count (**1,124**), focusing cessation outreach and respiratory screenings on patients aged 45+ addresses **60.99%** of all current smokers.
2. **Bundle blood pressure, lipid, and lung screenings:** With **75.00%** of patients in Elevated or High BP risk tiers and **Lungs + Heart** representing **49.89%** of all organ records, pairing routine BP checks with lipid panels and spirometry screenings can surface multi-system risk earlier.
3. **Prioritize respiratory clinics in the North and Central regions:** Allocate preventive education and COPD/asthma management capacity to the **North** (highest condition rate at **59.75%**) and **Central** (highest smoking rate at **32.19%**) regions.

## 8. How to use the dashboard
- Use the top slicers—**Region**, **Gender**, **Age_Group**, **Smoking_Status**, and **BP_Risk_Category**—to filter every KPI card and chart dynamically.
- **Page 1 (`dashboard.png`)** provides the executive KPI strip, smoking status mix, current smokers by age group, cholesterol by BP risk tier, organ volume with condition rates, and pack-year exposure breakdown.
- **Page 2 (`dashboard_page2.png`)** highlights the top 10 specific health conditions and regional smoking vs. condition comparisons.
- For Power BI Desktop users, open the `.pbix` file (or import `data/cleaned_data.xlsx`) to interact with all visuals and slicers locally.

## 9. Limitations
- This dataset is designed for **educational and exploratory analytics**; it does not establish clinical causation or replace medical diagnosis.
- Condition rates remain relatively flat across pack-year tiers (~54%–59%), suggesting synthetic or uniform sampling rather than a real-world dose-response curve.
- Former smokers have `0` recorded for current `Cigarettes_Per_Day`, so historical pack-years are not captured for that group.
- *(Note: Remember to place your finished local Power BI `.pbix` file inside `dashboard/` alongside `Smoking_Health_Dashboard.xlsx` before final submission.)*
