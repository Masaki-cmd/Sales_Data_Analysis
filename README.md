# Sales_Data_Analysis
# Sales Data Analysis Project Summary

This project, titled **`Sales_Data_Analysis`**, aimed to maximize sales by analyzing detailed transaction data from `sales_data_sample.csv`.

## Key Activities:

*   **Data Cleaning**: `ORDERDATE` was converted to datetime, missing values in `STATE`, `TERRITORY`, `ADDRESSLINE2`, and `POSTALCODE` were handled, and numerical outliers were capped.
*   **Exploratory Data Analysis (EDA)**: Visualizations revealed that:
    *   2005 data was incomplete, skewing yearly trends.
    *   Monthly sales showed visual seasonality (November peak), but this was *not* statistically significant in mean sales.
    *   'Classic Cars' and 'Vintage Cars' were top-performing product lines, while 'Trains' underperformed.
    *   'Medium' sized deals were the primary revenue drivers.
    *   Sales were heavily concentrated in key geographies (USA, Madrid, San Rafael, NYC, EMEA).
    *   Order fulfillment was highly efficient (most orders 'Shipped').
*   **Statistical Analysis**: ANOVA confirmed statistically significant differences in sales across `PRODUCTLINE` categories, but *not* across `MONTH_ID`.

## Top Recommendations:

1.  **Address 2005 Data Incompleteness**: Retrieve missing data to ensure accurate strategic planning.
2.  **Focus on Top Product Lines**: Allocate more marketing to 'Classic Cars' and 'Vintage Cars'. Strategically review underperforming 'Trains'.
3.  **Optimize 'Medium' Deals**: Empower sales teams to focus on this primary revenue driver and analyze its characteristics for replication.
4.  **Leverage Key Geographies**: Intensify marketing in top countries and cities like the USA, Spain, France, Madrid, and NYC.
5.  **Maintain Operational Efficiency**: Continue monitoring 'Shipped' orders and conduct root cause analysis for 'Cancelled'/'Disputed' orders.

## Limitations & Next Steps:

Limitations included incomplete 2005 data, lack of profit/cost data, and limited customer demographics. Future actions involve requesting more comprehensive data, continuous monitoring of KPIs, and deeper analysis into specific product/regional seasonality.
