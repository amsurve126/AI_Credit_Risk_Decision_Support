## Portfolio Performance & Risk Analysis – Reporting & Insights
## Project Scope
This project is designed as a business analysis and decision support exercise. It focuses on descriptive analysis, segmentation and explainable risk indicators.
## Out of Scope:
- Predictive Modelling
- Credit Score models
- Approval or rejection decisions
- Financial impact estimation.


## Approach Overview
The analysis follows a structured phased approach:
1. Problem definition and business questions
2. Data preparation and feature derivation
3. Risk indicator analysis and segmentation
4. Portfolio and segment-level dashboards
5. AI-assisted insight summarisation and decision notes.

## Problem definition and business questions
Credit and lending teams require timely visibility into portfolio behaviour and early risk signals to support informed monitoring and decision-making. In many cases, risk assessment relies on manual analysis across multiple datasets, making it difficult to consistently identify higher-risk customer segments and emerging patterns.

1. What is the current risk profile of the credit portfolio?
2. Are certain customer segments showing higher risk signals?
3. How does risk distribution differ across customer segments and exposure levels?
4. What early indicators suggest increased monitoring is required?

## Risk indicator analysis and segmentation
Customers were segmented into Low, Medium & High credit limit bands to compare the distribution of overall credit risk across exposure groups.
## Insights:
1. Customers in the low credit limit segment show the highest proportion of High overall credit risk compared to other segments.
2. The high credit limit segment appears relatively stable, with a majority of customers classified as low overall credit risk.
3. Medium credit limit segment shows a balanced distribution across risk levels, indicating sizeable cohorts where early risk indicators could be proactively monitored.


## Dashboard
![Credit Portfolio Risk Overview](dashboards/credit_portfolio_risk_overview_dashboard.png)


## AI-Assisted Decision Support Summary
A detailed decision-support summary was generated using an AI-assisted approach. 
Validated portfolio and segment-level insights were provided to the AI through 
structured prompts and predefined constraints. The resulting summary was reviewed 
and refined manually before finalisation.

The full decision-support summary is available here:
- [`decision_summary.md`](decision_summary/decision_summary.md)

### Notes & Limitations
This summary is intended strictly for monitoring and decision-support purposes.
No predictive modelling, approval decisions, or financial impact estimates are included.
