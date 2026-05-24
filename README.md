## Project Overview
Employee attrition strains organizational performance and incurs substantial financial costs due to recruitment and training overheads. This project utilizes an enterprise-grade interactive Power BI dashboard to analyze workforce dynamics, transform raw employee records into actionable corporate retention strategies, and pinpoint the critical underlying drivers behind employee exits.

---

##  Tools & Technology Used
* **BI Tool:** Power BI Desktop (Template Format: `.pbit`)
* **Data Transformation:** Power Query (M Language) for schema optimization and custom conditional column profiling.
* **Modeling & Metrics:** DAX (Data Analysis Expressions) for dynamic multi-dimensional aggregations.
* **UI Customization:** Professional canvas layout powered by a modern corporate theme configuration (`CY25SU10.json`).

---

##  Key Features
* **Comprehensive Data Schema:** Maps out 38 analytical attributes across the full employee lifecycle, covering demographics, role details, sentiment feedback, and performance.
* **Dynamic Attrition Tracking:** Built-in DAX capabilities calculating a real-time organizational turnover metric:
  $$\text{Attrition Rate} = \frac{\sum \text{Attrition Count}}{\sum \text{Employee Count}}$$
* **Granular Profiling:** Custom grouping segments including `AgeGroup` and `SalarySlab` for targeted deep-dives.
* **Seamless Cross-Filtering:** Optimized design for instant responsiveness across demographic and organizational chart visuals.

---

##  Business Insights
* **Workplace Stressors:** Correlates the mathematical impact of overtime (`OverTime`) and frequent business travel against high turnover rates.
* **Compensation Gaps:** Identifies specific attrition thresholds across different income groups (`SalarySlab`) to help adjust compensation tiers competitively.
* **Stagnation Risks:** Cross-references tenure factors like `YearsSinceLastPromotion` and `YearsInCurrentRole` to reveal where employees are hitting growth plateaus.
* **Sentiment Focus:** Isolates teams with low environment, job, or relationship satisfaction to guide targeted HR wellness programs and management intervention.
