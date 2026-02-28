# FUTURE_DS_01
Task 1: Business Sales Performance Analysis using Power BI.
 **Future Interns Data AnalyticsTools Used:** Power BI, Power Query, DAX📝 
** **Project Overview**** 
This project involved analyzing a large-scale retail dataset (500k+ rows) to extract actionable business insights. The primary goal was to visualize sales trends, identify top-performing products, and analyze regional revenue distribution.
**🛠️ Data Cleaning & Transformation (Power Query)Before visualization,** 
the following steps were taken to ensure data integrity:
**Header Correction**: Promoted the first row to headers for correct column identification.
**Handling Nulls**: Removed blank descriptions and missing values to prevent skewed analysis.
**Data Type Formatting:** Corrected InvoiceDate using Locale (US) to fix formatting errors and converted Quantity and UnitPrice to numeric formats.
**Feature Engineering:** Created a custom column Total_Revenue using the formula:$Total\_Revenue = Quantity \times UnitPrice$Outlier Removal: Filtered out negative quantities (returns) to focus on successful sales performance.

**📈 Key Visuals & InsightsKPI Cards**: Real-time tracking of Total Revenue and Total Quantity sold.Sales Trend (Line Chart): Identified peak sales periods, showing a significant spike in Q4 (Holiday Season).Top 10 Products (Bar Chart): Visualized the highest revenue-generating items, led by the 'White Hanging Heart T-Light Holder'.Geographic Analysis (Map): Confirmed the UK as the primary market, with emerging growth in Germany and France.

**💡 Business RecommendationsMarket Expansion:** Increase marketing spend in Germany and France, as they show high average order values despite lower volume.Inventory Management: Stock up on the Top 10 items at least 2 months before the Q4 peak to avoid stockouts.Customer Loyalty: Implement a loyalty program specifically for the UK market to maintain the 90% revenue share.How to Finish Your Submission
