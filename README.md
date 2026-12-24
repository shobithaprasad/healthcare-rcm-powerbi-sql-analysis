# healthcare-rcm-powerbi-sql-analysis
End-to-end Healthcare Revenue Cycle Management (RCM) &amp; Clinical Operations analysis using Power BI, DAX, and SQL across 28K+ hospital encounters ($101.51M claims).
Hospital Revenue Cycle Management (RCM) & Clinical Operations Analysis


Project Overview

Healthcare providers face constant financial pressure from uncollected claims, insurance reimbursement disparities, and inpatient bed bottlenecks. In this end-to-end data analytics project, I analyzed 28,000+ hospital encounters across $101.51M in total medical claims using SQL, Power Query, DAX, and Power BI to uncover revenue leakage drivers and recommend operational improvements.

Key Business Metrics & Findings

• Total Encounters: 28K visits across Ambulatory, Emergency, Inpatient, Outpatient, Urgent Care, and Wellness classes.
• Total Claim Cost: $101.51M in gross billed hospital charges.
• Payer Coverage Rate: 30.63% overall insurance reimbursement, leaving an Unreimbursed Gap of $70.42M (69.37%).
• Self-Pay Revenue Leakage: Self-pay encounters (NO_INSURANCE) generated the single largest claim volume (~$49M) with 0% insurance reimbursement, accounting for roughly 70% of total uncollected revenue.
• Commercial Payer Disparity: Specific commercial plans (such as Aetna at 0.09% coverage across 434 encounters) showed near-zero reimbursement, signaling potential out-of-network billing or high claim denial rates.
• Clinical Bottlenecks & High-Cost Procedures: Inpatient stays averaged 37 hours (more than 4x longer than Ambulatory visits at 9 hours), while Electrical cardioversion (~$35M) was the #1 cost-driving clinical procedure.

Actionable Recommendations

1. Reduce Self-Pay Revenue Leakage ($49M Unreimbursed): Implement upfront financial counseling, automated insurance eligibility checks, and structured sliding-scale payment plans during patient registration.
2. Audit High-Cost Cardiac & Oncology Claims: Enforce mandatory prior-authorization workflows for the top 10 highest-cost procedures (led by Electrical cardioversion and oncology therapies) and review contract terms with low-reimbursing commercial insurers.
3. Optimize Inpatient Bed Turnaround (37 Hrs Avg Stay): Introduce standardized clinical discharge checklists for inpatient and cardiac admissions to reduce extended length of stay and free bed capacity.

Data Architecture & Modeling

To ensure fast filter propagation and accurate aggregations, I cleaned the raw Synthea clinical tables in Power Query and designed a Star Schema in Power BI:
• Fact Table: encounters (visit timestamps, encounter class, length of stay in hours, total claim cost, payer coverage).
• Dimension Tables: patients (demographics: race, gender, city), payers (insurance providers), organizations (hospital facilities), and procedures (linked 1:* from encounters to capture procedure-level base costs).
• DAX Measures Built: Total Encounters, Unique Patients, Total Claim Cost, Payer Coverage % (using DIVIDE for dynamic filter context), Unreimbursed Gap, and Avg Length of Stay (Hrs).

SQL Data Audit & Reconciliation

Before building visuals, I wrote SQL queries (sql/healthcare_rcm_audit.sql) to validate data completeness, detect negative or over-reimbursed claims, and reconcile every Power BI KPI against the source tables:
sql
-- Reconcile Executive KPIs & Unreimbursed Gap by Insurance Payer
SELECT
    COALESCE(p.name, 'Unknown') AS payer_name,
    COUNT(e.id) AS total_encounters,
    ROUND(SUM(e.total_claim_cost), 2) AS total_claim_cost,
    ROUND(SUM(e.payer_coverage), 2) AS total_reimbursed,
    ROUND(SUM(e.total_claim_cost - e.payer_coverage), 2) AS unreimbursed_gap,
    ROUND(SUM(e.payer_coverage) * 100.0 / NULLIF(SUM(e.total_claim_cost), 0), 2) AS coverage_pct
FROM encounters e
LEFT JOIN payers p
    ON e.payer = p.id
GROUP BY COALESCE(p.name, 'Unknown')
ORDER BY unreimbursed_gap DESC;
Use code with caution.

Dashboard Preview

• Page 1 — Executive RCM Overview: Interactive KPI cards, synced Insurance Payer and Visit Type slicers, payer reimbursement gap comparison, multi-year encounter volume trend, average length of stay by visit class, and Top 10 clinical procedures by base cost.
• Page 2 — Executive Insights & Action Plan: Demographic financial exposure breakdown (by race and gender) paired with prioritized business recommendations.


Repository Structure

Show Code
Download diagram SVG

Tools & Skills Demonstrated

• Business Intelligence: Power BI Desktop, Star Schema Data Modeling, DAX Measures, Synced Slicers, Executive Storytelling
• Data Preparation & Auditing: SQL (Joins, Aggregations, NULLIF, Data Quality Checks), Power Query (ETL, Custom Columns, Type Standardization)
• Domain Knowledge: Healthcare Revenue Cycle Management (RCM), Claim Reimbursement Analysis, Clinical Operations (Length of Stay)
