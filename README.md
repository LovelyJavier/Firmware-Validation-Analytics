# <span style="color:#1F3A5F;">Firmware Validation Analytics</span>

</div>

## 1. Project Overview

Developed an interactive Power BI dashboard to monitor firmware validation activities across Engineering Builds (EB) and Integration Builds (IB). The dashboard consolidates test execution data from multiple validation stages, enabling real-time tracking of validation progress, firmware stability, and outstanding issues that may impact release readiness. Through Power Query transformations and DAX calculations, the dashboard provides an efficient way to monitor testing performance, compare firmware builds, and support data-driven release decisions.

**Tools:** Power BI, Power Query, DAX, Microsoft Excel.

---

## 2. Dashboard Overview

<p align="center">
  <img src="Graph/Dashboard.png" width="1000">
</p>

---

## 3. Business Questions

<div align="left">
  
• What is the overall status of firmware validation activities?
• How is validation progressing across Engineering Builds (EB) and Internal Builds (IB)?
• Which firmware versions have received the highest validation coverage?
• What are the most common outstanding bug categories identified during validation?
• How do validation records vary by developer?
• How do validation records vary by assigned QA engineer?

</div>

---

## 4. Data Preparation

| Step | Description |
|------|-------------|
| **Data Source** | Developed a structured Microsoft Excel tracking file to consolidate firmware validation activities. Validation records were manually maintained based on ClickUp tasks, providing a centralized dataset for reporting and analysis. |
| **Data Cleaning** | Used Power Query to correct data types, remove unnecessary columns, handle blank values, and standardize validation records for consistent reporting. |
| **Data Transformation** | Unpivoted build-specific validation columns, extracted Build Stage and validation attributes, and reshaped the dataset into a normalized structure suitable for analysis. |
| **Data Standardization** | Standardized validation status values, build stage names, firmware version references, and bug categories to ensure consistent classification and reporting across all validation records. |
| **Data Integration** | Consolidated validation information across multiple Engineering Builds (EB) and Integration Builds (IB) into a unified, analysis-ready dataset that supports cross-build analysis and interactive reporting. |
| **Output** | Produced a clean, structured, and analysis-ready dataset to support firmware validation monitoring, release readiness assessment, bug analysis, and interactive Power BI dashboard reporting. |


---

## 5. Data Validation

<div align="left">

**Objective:** Verify that the validation record counts displayed in the Power BI dashboard match the transformed firmware validation dataset.

**Validation:** Compared the validation record counts from the transformed Power Query dataset with the Power BI dashboard visualizations after applying identical filters for **Release Notes**, **EB/IB Stage** and **Dashboard Status**.

**Result:** All validation record counts matched between the dashboard and the source dataset, confirming that the Power Query transformations accurately preserved the validation records and that the dashboard calculations correctly represent the underlying data.

**Validation Steps**

1. Apply the desired dashboard filters (e.g., Release Notes, EB/IB Stage, Dashboard Status).
2. Verify the validation record count displayed in the Power BI dashboard.
3. Apply the same filters to the transformed Excel dataset.
4. Confirm that the filtered source record count matches the dashboard total.

</div>

<p align="center">
  <img src="Graph/Data Validation.png" width="1000">
</p>

---

## 6. Dashboard & Analysis

| Dashboard Visual | Question | Focus |
|------------------|----------|-------|
| **Overall Validation Status** | What is the overall status of firmware validation activities? | Summarizes the distribution of validation records across Passed, Failed, Pending, Hold, Blocked, Under Monitoring, and Not Applicable statuses to assess overall validation health. |
| **Validation Progress by Build Stage** | How is validation progressing across Engineering Builds (EB) and Internal Builds (IB)? | Compares validation outcomes across build stages to identify stages requiring additional validation or issue resolution before release. |
| **Validation Coverage by Firmware Version** | Which firmware versions have received the highest validation coverage? | Identifies firmware versions with the greatest number of validation activities, helping assess testing coverage across releases. |
| **Outstanding Bug Categories** | What are the most common outstanding bug categories identified during validation? | Highlights recurring bug categories that require engineering attention and prioritization before firmware release. |
| **Developer Filter** | How do validation records vary by developer? | Enables interactive analysis of validation activities associated with specific developers for focused investigation. |
| **QA PIC Filter** | How do validation records vary by assigned QA engineer? | Enables interactive analysis of validation activities by QA engineer to support validation tracking and responsibility assignment. |

---

## 7. Key Findings

| Question | Dashboard Visual | Conclusion |
|----------|------------------|------------|
| **What is the overall status of firmware validation activities?** |<img src="Graph/Overall Validation Status.png" width="700"> | Most validation activities were completed successfully, with **Passed** representing the largest share of records. |
| **How is validation progressing across Engineering Builds (EB) and Integration Builds (IB)?** | <img src="Graph/Validation Progress by Stage.png" width="700"> | Validation activities increased across successive build stages, indicating expanded testing as firmware progressed toward release. |
| **Which firmware versions received the highest validation coverage?** | <img src="Graph/Validation Coverage by FW Version.png" width="700"> | Firmware **v1.43.0 OW (26 June)** received the highest validation coverage, primarily during the **2nd Integration Build (IB)**. The high number of validation records indicates that many previously executed test cases were revalidated on this build, strengthening regression testing and increasing confidence in firmware stability before release. |
| **What are the most common outstanding bug categories identified during firmware validation?** | <img src="Graph/Outstanding Bug Categories.png" width="700"> | **QA Failed Bugs v1.43.0 (15 June Release)** recorded the highest number of bugs. Most issues were resolved during the **1st and 2nd Integration Builds (IBs)**, leaving only **two unresolved failed bugs**, indicating substantial progress in bug resolution before release. |
| **How do validation activities vary by developer and QA engineer?** | <img src="Graph/Dev and QA PIC Filter.png" width="700"> | Interactive filtering showed that **Canh** recorded the highest number of passed validation tickets, suggesting a strong contribution to validation completion and regression verification. **Kevin** recorded the highest number of failed validation tickets, indicating greater involvement in identifying non-conformities and defects during firmware validation. |

---

## Interactive Analysis

### Failed Validation Investigation

**Dashboard Visual**

<p align="center">
  <img src="Graph/Interactive Analysis.png" width="1000">
</p>

**Key Finding**

Cross-filtering revealed that several validation activities **passed during earlier Engineering Builds (EBs)** but **failed again in later Integration Builds (IBs)**, including the **2nd and 3rd IB**. This demonstrates that successful validation in early build stages does not guarantee continued stability as firmware evolves, highlighting the importance of comprehensive regression testing before firmware release.

---

## 8. Recommendations

| Recommendation | Rationale |
|----------------|-----------|
| **Prioritize resolution of recurring bug categories before firmware release.** | A small number of bug categories account for most outstanding validation issues and should be prioritized to improve firmware quality. |
| **Continue comprehensive regression testing across successive Engineering Builds (EBs) and Integration Builds (IBs).** | Some validation activities passed in earlier EBs but failed again in later IBs, demonstrating that issues can reoccur as firmware evolves. |
| **Maintain high validation coverage for release candidate firmware versions.** | Extensive retesting of firmware **v1.43.0 OW (26 June)** strengthened regression coverage and increased confidence in release readiness. |
| **Resolve outstanding validation statuses before firmware release.** | Failed, Pending, Hold, and Blocked validation records should be reviewed and resolved or formally assessed to reduce release risk. |
| **Use developer and QA ownership analysis to balance validation workload and accelerate issue resolution.** | Interactive filtering by **Developer** and **QA PIC** improves visibility of validation ownership, supporting more effective assignment of verification and debugging activities. |

---

## 9. Skills Demonstrated

| Skill Area | Tools / Techniques |
|------------|--------------------|
| **Data Collection** | Microsoft Excel, ClickUp Data Tracking |
| **Data Cleaning** | Power Query, Data Type Correction, Handling Missing Values |
| **Data Transformation** | Power Query M, Unpivot Columns, Pivot Columns, Conditional Columns, Custom Transformations |
| **Data Integration** | Data Consolidation, EB & IB Normalization |
| **Data Standardization** | Validation Status Standardization, Build Stage Classification, Bug Category Standardization |
| **Data Modeling** | DAX Calculated Columns, DAX Measures, Conditional Logic |
| **Data Validation** | Source-to-Dashboard Reconciliation, Record Count Verification, Dashboard Consistency Verification |
| **Data Analysis** | Validation Status Analysis, Build Stage Analysis, Firmware Version Analysis, Bug Category Analysis, Interactive Analysis |
| **Data Visualization** | Power BI Dashboard, KPI Cards, Stacked Column Charts, Clustered Bar Charts, Slicers, Cross-filtering |
