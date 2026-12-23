# Healthcare-Data-Cleaning-Analysis 
# Healthcare Data Cleaning & Analysis
Synthetic data only; no real patient records.

## Cleaning steps
- Removed 42 exact duplicate rows (2,002 to 1,960).
- Standardised gender, diagnosis and medicine names (Heart disease grouped with Coronary artery disease).
- Converted all dates to one format.
- Blanked 5 impossible ages, 5 negative doses, 3 zero doses (not ORS) and 4 discharge dates before admission.
- Filled 6 departments from the diagnosis and set 6 blank payers to "Unknown".
- Left missing ages blank.

## Summary
The clean data has 1,960 patients. The most common diseases are Type 2 diabetes (269), Hypertension (250), Gastroenteritis (164), Pneumonia (163) and Fracture (162). The most used medicines are Paracetamol (209), Amlodipine (132), Telmisartan (118), Azithromycin (111) and Ceftriaxone (103). The average age is 42.1 years. Females average 42.3 years and males 41.9 years. Inconsistent spellings and mixed date formats were the most widespread problems.
