# Power BI Report Layout & Build Blueprint
**Project:** Sapphire IQ — Smoking and Health Analysis Dashboard  
**Canvas Size:** 16:9 (1280 × 720 px or 1600 × 900 px)  
**Theme Palette:** Healthcare Teal (`#0F766E`), Deep Navy (`#0F172A`), Slate Gray (`#475569`), Coral Alert (`#DC2626`), Soft Background (`#F8FAFC`)

---

## Step 1: Data Modeling & Sort Order Setup
1. Import `Smoking_Health_Analysis.csv` into Power BI Desktop.
2. Create the 7 calculated columns from `SapphireIQ_Smoking_Health_DAX.txt`.
3. Set custom **Sort by Column** rules in **Data View** so visuals appear in logical clinical order instead of alphabetical order:
   - Select `Age Group` → **Column tools → Sort by column** → `Age Group Sort`
   - Select `BP Risk Category` → **Column tools → Sort by column** → `BP Risk Sort`
   - Select `Smoking Exposure Level` → **Column tools → Sort by column** → `Smoking Exposure Sort`

---

## Step 2: Page 1 — Executive Overview & Smoking Indicators
* **Header Banner (Top 0–65 px):**  
  - Title: `SAPPHIRE IQ | Smoking & Health Analysis Dashboard`  
  - Subtitle: `Exploratory Patient Health Indicators, Organ Conditions & Demographic Patterns (N = 10,000)`
* **Left Slicer Panel (Width ~190 px):**  
  - Slicer 1: `Region` (Tile / Dropdown)  
  - Slicer 2: `Gender` (Tile)  
  - Slicer 3: `Age Group` (Vertical List)  
  - Slicer 4: `Smoking_Status` (Vertical List)  
  - Add a **Clear All Slicers** button at the bottom of the panel.
* **Top KPI Row (4 Cards — Objective 1):**  
  1. **Total Patients:** `[Total Patients]` (`10,000`)  
  2. **Current Smokers:** `[Current Smokers]` (`3,015` | `30.15%`)  
  3. **Recorded Organ Category:** `[Recorded Organ Patients]` (`7,227` | `72.27%`)  
  4. **Recorded Health Condition:** `[Recorded Condition Patients]` (`5,772` | `57.72%`)
* **Main Visual Grid (2 × 2 Layout — Objectives 3 & 4):**  
  - **Top-Left (Donut Chart):** *Patient Distribution by Smoking Status* (`Smoking_Status` vs. `[Total Patients]`)  
  - **Top-Right (Clustered Column Chart):** *Average Cigarettes/Day by Smoking Status* (`Smoking_Status` vs. `[Avg Cigarettes Per Day]`)  
  - **Bottom-Left (Clustered Bar Chart):** *Current Smokers by Age Group* (`Age Group` vs. `[Current Smokers]`, sorted `18-29` to `60+`)  
  - **Bottom-Right (Clustered Column Chart):** *Average Cholesterol (mg/dL) by BP Risk Category* (`BP Risk Category` vs. `[Avg Total Cholesterol]`, sorted `Lower Range` → `Elevated` → `High`)

---

## Step 3: Page 2 — Organ Conditions & Smoking Exposure Deep-Dive
* **Keep the same Header & Slicer Panel** (sync slicers across both pages via **View → Sync slicers**).
* **Left Visual (Stacked Bar Chart / Matrix — Objective 3.2):**  
  - *Organ-Wise Health Condition Distribution*  
  - Axis: `Diagnosed_Organ` | Legend: `Health_Condition` | Values: `[Total Patients]`  
  - *(Optional filter: exclude `"No Diagnosed Condition"` on a secondary breakdown visual to highlight active diagnoses like COPD, Coronary Artery Disease, and Fatty Liver.)*
* **Right Visual (100% Stacked Column Chart — Objective 4.2):**  
  - *Health Condition Share Across Smoking Exposure Levels*  
  - X-Axis: `Smoking Exposure Level` | Legend: `Health_Condition` (or `Diagnosed_Organ`) | Y-Axis: `[Total Patients]`
* **Bottom Visual (Clustered Bar Chart — Regional & Gender Context):**  
  - *Recorded Health Condition Rate (`[Recorded Condition %]`) by Region & Gender*
* **Footer Disclaimer Note:**  
  - *"Note: Designed for educational and exploratory analysis only; does not establish medical diagnoses or causal proof."*