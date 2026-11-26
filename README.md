# Silent Resignation Signals: HR Attrition & Engagement Analytics

An interactive Power BI dashboard that helps HR teams spot **who is likely to leave, where, and why** by combining attrition, tenure, pay, overtime, and engagement data.

## Dashboard Preview

### Overview
![Overview]

### Deep Dive
![Deep Dive]

## Business Problem

Employees often disengage quietly before they resign. This dashboard surfaces those early "silent resignation" signals so HR can act before attrition happens.

## Key Metrics

| Metric | Value |
|---|---|
| Total Employees | 5K |
| Attrition Rate | 25.12% |
| Silent Risk % | 7.38% |
| Avg Monthly Income | 10.33K |
| Avg Engagement Score | 56.99 |

## Key Insights

- **Overtime impact:** Employees working overtime leave at a notably higher rate than others.
- **Tenure risk:** The first 1-3 years are the highest-risk window; attrition drops sharply after that.
- **Pay gap:** Lower salary is linked to lower engagement.
- **Department hotspots:** Sales in the 0-1 year tenure band shows the highest attrition (32.21%).
- **Roles:** Sales Executive and Sales Representative have the highest attrition counts.

## Dashboard Features

- Two pages: **Overview** and **Deep Dive**
- Age group buttons (<30, 30-40, 40-50, 50+)
- Slicers for Department, Tenure, and Job Role
- Department x Tenure attrition heatmap
- Attrition vs. benchmark gauge
- Key Influencers (AI visual) to find what drives attrition
- Treemap, donut, bar, and area charts

## Tools Used

- Power BI Desktop
- DAX (measures and calculated columns)
- Power Query (data cleaning)

## Project Files

```
├── silent_resignation_signals_HR.pbix
├── screenshots/
│   ├── overview.png
│   └── deep_dive.png
└── README.md
```

## How to Use

1. Download `silent_resignation_signals_HR.pbix`
2. Open it in Power BI Desktop
3. Use the slicers and age buttons to explore

