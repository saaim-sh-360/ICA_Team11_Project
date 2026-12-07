# Degrees Without Jobs? Youth Unemployment, Underemployment, and Digital Platform Work in Pakistan

**Course:** Introduction to Computer Applications  
**Group Members:** Saaim Shahzad[37180], Ahmed Burney[32725], Ghulam Murtaza[37176]. 

## Research Question
Are university-educated youth experiencing higher unemployment and underemployment rates than workers with lower education levels across Pakistan's provinces, and to what extent are young workers turning to digital platforms and the informal sector across urban versus rural areas?

## Dataset
**Source:** Pakistan Bureau of Statistics (PBS), Labour Force Survey (LFS) 2024-25. 
**Sample:** Filtered to 81,916 surveyed youth aged 15 to 29 (40,660 in the labor force and 36,043 employed).
**Cleaning:** Renamed coded PBS columns (`S5C11`, `S5C14a`, etc.) using the survey questionnaire, grouped education into 4 tiers, created ILO-standard labor force flags, and applied official PBS sample weights (`weight`).

## Key Findings
**Education vs. Unemployment:** Youth unemployment rises steadily with education, going from 7.1% (no formal education) to 19.8% (university degree). Underemployment also increases slightly from 2.1% to 2.9%.
**Provincial Gaps:** University graduate unemployment is highest in KP (23.5%) and Punjab (21.5%), compared to Sindh (13.0%) and Balochistan (9.5%).
**Urban vs. Rural Digital and Informal Work:** Urban young workers are nearly 3 times more likely to do digital platform work (5.6% vs. 1.9% in rural areas), while 55.4% of urban employed youth work in the unregistered informal sector (vs. 40.1% in rural areas).
**Predictive Model:** A Logistic Regression model predicting digital platform work from basic demographics and education scored 73.5% accuracy and 0.756 AUC on test data.

## Files in This Repository
* `TeamProjectDataset.ipynb` - Week 1 script for extracting the youth sample and renaming raw SPSS columns.
* `pakistan_youth_analysis.ipynb` - Week 2 script for data cleaning, weighted group tables, charts, and the logistic regression model.
* `pakistan_youth_clean.csv` - Initial extracted youth dataset (81,916 rows, 20 columns).
* `pakistan_youth_final_analysis.csv` - Final cleaned dataset with derived labor force, platform, and informal sector columns.
* `chart1_education.png`, `chart2_province_heatmap.png`, `chart3_urban_rural.png` - Saved visual charts.
* `Project_Report.docx` - Full written report summarizing our methods, findings, and recommendations.
* `Poster.pdf` - Final project poster.

## Use of Generative AI
Generative AI was used as a helper to simplify Python syntax (`pandas`, `matplotlib`, `seaborn`, and `scikit-learn`), explain how specific functions work, and refine the structure of our report and poster text. All code was run locally by our group, and every number and chart was checked directly against the PBS dataset.
