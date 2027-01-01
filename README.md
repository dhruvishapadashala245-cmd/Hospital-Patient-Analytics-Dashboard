# Hospital Patient Analytics Dashboard

**Healthcare Informatics Portfolio Project | Power BI · Power Query · DAX**

Developed by Dhruvisha Padashala

## Project overview

This two-page Power BI report explores hospital admissions, patient utilization, encounter costs, length of stay, and 30-day return encounters using a synthetic inpatient dataset. Its goal is to demonstrate how healthcare operational data can be transformed into interactive reporting and actionable questions for further investigation.

## Dashboard preview

### Hospital Overview

![Hospital Overview](Screenshot%202026-12-31%20190717.png)

### Key Insights & Recommendations

![Key Insights and Recommendations](Screenshot%202026-12-31%20190732.png)

## Dataset

- 500 synthetic hospital encounters across 420 unique fictional patients
- January–December 2026
- Seven hospital departments and three admission types (Emergency, Elective, Urgent)
- Fourteen source columns, including encounter and patient IDs, demographics, admission and discharge dates, department, insurance, encounter cost, length of stay, and a 30-day return indicator
- No real patient records or protected health information

## Tools and techniques

| Tool | Application |
| --- | --- |
| Microsoft Power BI Desktop | Interactive dashboard development and visual reporting |
| Power Query | CSV import, column data types, data cleaning and validation |
| DAX | Calculated measures and admission-month calculated column |
| CSV | Source dataset |

## Key performance indicators

| KPI | Full-dataset value |
| --- | ---: |
| Total admissions | 500 |
| Unique patients | 420 |
| Average length of stay | 5.19 days |
| Total encounter cost | $4,202,503.86 |
| Return encounters within 30 days | 50 |
| 30-day return encounter percentage | 10.00% |

### DAX calculations

```dax
Total Admissions = COUNTROWS(HospitalEncounters)

Unique Patients = DISTINCTCOUNT(HospitalEncounters[PatientID])

Average LOS = AVERAGE(HospitalEncounters[LengthOfStayDays])

Total Encounter Cost = SUM(HospitalEncounters[TotalCostUSD])

Return Encounters = SUM(HospitalEncounters[ReturnWithin30Days])

30-Day Return Encounter % =
DIVIDE(
    SUM(HospitalEncounters[ReturnWithin30Days]),
    COUNTROWS(HospitalEncounters),
    0
)
```

The `Admission Month` calculated column groups admission dates by month for chronological trend analysis.

## Report features

- Six KPI cards showing hospital-wide metrics
- Admissions by department, admission type distribution, monthly admission trends, and average length of stay by department
- Interactive dropdown slicers for department, admission type, and gender
- A second page documenting findings and illustrative operational recommendations for the complete, unfiltered dataset

## Key findings

- **Department utilization:** General Medicine had the highest admission volume (160 encounters, 32% of the dataset).
- **Emergency demand:** Emergency encounters accounted for 213 admissions (42.6%).
- **Peak month:** July had the highest admission count, with 57 encounters.
- **Length of stay:** Gastroenterology had the highest average length of stay (5.60 days).
- **Cost:** Total recorded synthetic encounter costs were approximately $4.20 million.
- **Return encounters:** 50 of 500 encounters were flagged as returns within 30 days of a prior discharge.

## Illustrative operational recommendations

- Review capacity and staffing considerations in high-volume departments.
- Explore emergency admission patterns for operational planning.
- Investigate differences in length of stay across departments.
- Examine costs by department and insurance category.
- Explore return encounters and care transition questions.

These recommendations identify possible areas for analysis; they are not findings about real hospitals or evidence of clinical outcomes.

## Repository files

## Repository Files

- [Power BI Dashboard](HospitalEncounters.pbix)
- [Synthetic Hospital Dataset](Hospital_Patient_Analytics_Synthetic.csv)
- [Hospital Overview Screenshot](Screenshot%202026-12-31%20190717.png)
- [Key Insights Screenshot](Screenshot%202026-12-31%20190732.png)

### How to open the report

1. Download the PBIX and CSV files.
2. Open the PBIX in Power BI Desktop.
3. Explore the existing imported data using the slicers.
4. If refreshing the report, update the CSV source path in Power Query to the downloaded file.

## Limitations and privacy

This is an educational portfolio project using synthetic data. The results do not reflect an actual hospital, and the simulated trends should not be interpreted as genuine seasonal or clinical patterns. The return encounter percentage is a simplified count of flagged return encounters divided by all encounters, not a standardized hospital readmission measure. It does not apply clinical eligibility, exclusions, risk adjustment, or follow-up completeness requirements. The static insights page summarizes the full dataset and does not update with the dashboard slicers.
