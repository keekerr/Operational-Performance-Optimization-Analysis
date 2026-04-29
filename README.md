# Operational-Performance-Optimization-Analysis

## Project Overview
This project analyzes simulated operational order data to identify process inefficiencies, cost drivers, and service level agreement (SLA) risks across a fulfillment workflow. Using Python for analysis and Power BI for visualization, the project delivers insights into operational performance and provides data-driven recommendations to improve throughput and reduce cost.

## Business Problem
Order processing times and operational costs are increasing, with limited visibility into where inefficiencies exist across the workflow. Leadership needs to understand:
- Which stage of the process is causing delays
- Where SLA breaches are occurring
- How process inefficiencies are impacting cost
- What actions can improve performance and reduce risk
Without this visibility, the business risks continued inefficiencies, higher costs, and reduced service performance.

## Objectives
- Analyze operational data to identify bottlenecks across process stages
- Evaluate SLA breach patterns across regions and time
- Understand the relationship between process time and cost
- Provide clear, actionable recommendations to improve efficiency
- Develop a dashboard to support ongoing performance monitoring
  
## Tools Used
- Python (Pandas, Matplotlib) – Data analysis and KPI calculation
- Power BI – Dashboard development and visualization
- Excel / CSV – Data storage and preparation
- GitHub – Project documentation and version control

## Dataset
The dataset consists of 1,000 simulated operational orders with the following fields:
- order_id – Unique identifier
- stage – Process stage (Picking, Packing, Shipping)
- region – Geographic region
- day – Day of the week
- process_time – Time to complete order (minutes)
- cost_per_order – Operational cost per order
- throughput_score – Efficiency indicator
- sla_breach – SLA status (1 = breach, 0 = met)

Data Quality:
- 1,000 total records
- No missing values
- Consistent data types across all fields

## Methodology
1. Data Validation - Verified dataset completeness, data types, and summary statistics
2. KPI Calculation - Calculated average process time, cost per order, and SLA breach rate
3. Bottleneck Analysis - Analyzed average process time by stage to identify inefficiencies
4. Trend & Segmentation Analysis - Evaluated performance by region and day to identify patterns
5. Cost Relationship Analysis - Assessed correlation between process time and cost
6. Visualization - Built a Power BI dashboard to present insights and enable exploration
   
## Key Metrics
- Average Process Time: 12.32 minutes
- Average Cost per Order: $6.56
- SLA Breach Rate: 6.1%
- Total Orders: 1,000

## Results Summary
- Process bottlenecks identified: Certain stages show higher average processing times, indicating inefficiencies in the workflow
- Cost is directly influenced by processing time: Longer processing times lead to higher operational costs
- SLA breaches are present but controlled: A 6.1% breach rate highlights areas for improvement while remaining within a manageable range
- Operational variability exists across segments: Differences by region and day suggest opportunities for targeted optimization

Overall, the analysis highlights clear opportunities to improve efficiency by addressing delays in the most time-intensive parts of the process.

## Business Recommendation
The analysis indicates that reducing processing time is the most effective way to improve both operational efficiency and cost performance.

It is recommended to:

- Prioritize optimization of the highest-delay process stage through workflow improvements or staffing adjustments
- Monitor SLA breaches by region and day to identify and address localized inefficiencies
- Implement KPI tracking dashboards to provide ongoing visibility into performance trends
- Adopt a phased improvement approach, testing changes and measuring impact before scaling

By focusing on reducing process time in key areas, the business can improve throughput, lower costs, and reduce SLA risk.

## [Dashboard](https://docs.google.com/presentation/d/1urO-F0pQ3Fi-MsWYbehltE58TXcu5Us8CI1m4IVq5mk/edit?usp=sharing)
<img width="1898" height="782" alt="image" src="https://github.com/user-attachments/assets/cd606925-09f0-42ec-b950-5115f5e1dea8" />

## Portfolio Link
View the full business case and dashboard summary in my [Notion portfolio](https://www.notion.so/Data-Science-Portfolio-6edb5c142bd5828688a901519a004abb?source=copy_link)
