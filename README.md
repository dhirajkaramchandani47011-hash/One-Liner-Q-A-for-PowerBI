Power BI Notes
________________________________________
Section A: Basics & Concepts
1. What is Power BI and why is it used?
Power BI is a Microsoft Business Intelligence tool for data visualization, reporting, and analytics. It helps transform raw data into interactive dashboards and reports. Use cases include sales tracking, financial reporting, marketing analysis, and operational dashboards.
2. Components of Power BI:
•	Desktop: Report creation and modeling
•	Service: Cloud sharing and dashboards
•	Mobile App: On-the-go access
•	Gateway: Connects on-premise data
3. Dataset vs Data Source:
•	Dataset: Data loaded into Power BI for reporting
•	Data Source: Original location of data (Excel, SQL, Web)
4. Filters & Slicers:
•	Filters restrict data in visuals, slicers provide interactive UI for filtering.
5. Filter Types:
•	Visual-level, page-level, report-level, drillthrough filters.
6. Data Connectivity Modes:
•	Import: Data is stored in PBIX
•	DirectQuery: Live connection to source
•	Composite: Combination of both
7. Calculated Tables:
•	New tables created via DAX for analysis, e.g., summarizing data.
8. Power BI Desktop vs Service:
•	Desktop: Build and design
•	Service: Share, collaborate, schedule refresh
9. Limitations of Free Version:
•	1 GB dataset size, limited sharing, no scheduled refresh
________________________________________
Section B: Data Modeling & Relationships
10. Data Model:
Logical structure connecting multiple tables to create relationships for analysis.
11. Fact vs Dimension:
•	Fact Table: Numeric data for analysis (Sales, Revenue)
•	Dimension Table: Descriptive attributes (Customer, Product)
12. Primary Key & Foreign Key:
Used to connect tables; ensures uniqueness and integrity.
13. Cardinality:
•	1:*, *:1, 1:1, :
14. Multiple Relationships:
•	Possible, but only one active at a time; use DAX to activate inactive relationships.
15. Circular Dependency:
•	Occurs when relationships form a loop; resolve by redesigning model.
16. Date Table:
•	Create continuous date table; mark as date table for time intelligence.
17. Normalization vs Denormalization:
•	Normalization reduces redundancy
•	Denormalization improves reporting performance
________________________________________
Section C: Power Query
18. Power Query Use:
•	Data cleaning, shaping, transformation (ETL process).
19. M Language:
•	Scripting language in Power Query for advanced transformations.
20. Common Transformations:
•	Remove duplicates, split/unpivot columns, replace nulls, merge/append tables.
21. Handling Missing Values:
•	Replace with 0, fill down, remove rows.
22. Merge vs Append:
•	Merge: Join tables like SQL JOIN
•	Append: Stack tables vertically
23. Unpivot Columns:
•	Convert multiple month columns into rows for proper analysis.
24. Query Folding:
•	Ensures transformations are executed at the source for performance.
________________________________________
Section D: DAX Basics
25. DAX Use:
•	Calculations in data model: measures, calculated columns, tables.
26. Calculated Column vs Measure:
•	Column: Row-wise calculation, stored
•	Measure: Aggregation, computed on-the-fly
27. CALCULATE():
•	Modifies filter context, e.g., CALCULATE(SUM(Sales[Revenue]), Sales[Region]="West")
28. Row Context vs Filter Context:
•	Row context: Calculation per row
•	Filter context: Affects aggregation in visuals
29. Iterators (X Functions):
•	SUMX, AVERAGEX, COUNTX — iterate table and calculate expressions
30. Common Functions:
•	ALL(), ALLEXCEPT(), RELATED(), VALUES(), DIVIDE()
________________________________________
Section E: Time Intelligence
31. Time Intelligence Functions:
•	YTD, QTD, MTD, SAMEPERIODLASTYEAR, DATEADD, DATESINPERIOD
32. Requirements:
•	Continuous date table, marked as date table
33. Running Total Example:
RunningTotal = CALCULATE(SUM(Sales[Revenue]), FILTER(ALL('Date'), 'Date'[Date] <= MAX('Date'[Date])))
34. YoY Growth Example:
YoY Growth % = DIVIDE([Sales] - CALCULATE([Sales], SAMEPERIODLASTYEAR('Date'[Date])), CALCULATE([Sales], SAMEPERIODLASTYEAR('Date'[Date])))
________________________________________
Section F: Visualization & Reporting
35. Common Visuals:
•	Bar, Column, Line, Pie, Donut, Matrix, Card, Gauge, Map, KPI
36. Drill-Downs:
•	Hierarchy-based exploration, e.g., Country > State > City
37. Dashboard vs Report:
•	Dashboard: Single-page, high-level KPIs
•	Report: Multi-page, interactive, detailed
38. Bookmarks & Buttons:
•	Bookmarks: Save views, create navigation
•	Buttons: Page navigation, actions
39. Conditional Formatting:
•	Change colors or styles based on data values
40. Tooltips:
•	Add additional context on hover for visuals
________________________________________
Section G: Security & Access
41. RLS (Row-Level Security):
•	Restrict data per user, defined using roles in Power BI Desktop
•	Example DAX: Sales[Region] = USERPRINCIPALNAME()
42. Static vs Dynamic RLS:
•	Static: Fixed filter per role
•	Dynamic: Filter changes based on user login
43. Object-Level Security (OLS):
•	Hide sensitive columns or tables from certain users
________________________________________
Section H: Performance Optimization
44. Improve Report Performance:
•	Reduce visuals per page, limit columns, aggregate data, star schema
45. Data Model Size:
•	Keep tables lean, remove unused columns
46. DAX Performance:
•	Prefer measures over calculated columns, use SUMX only when necessary
47. Aggregation Tables:
•	Precompute summarized tables for faster reports
________________________________________
Section I: Advanced & Real-Life Scenarios
48. Incremental Refresh:
•	Refresh only new/changed data instead of full dataset
49. Parameters & What-if Analysis:
•	Create dynamic scenarios for analysis
50. Composite Models:
•	Mix Import & DirectQuery tables in one model
51. Paginated Reports:
•	Pixel-perfect, printable, detailed reports
52. AI Visuals:
•	Key Influencers, Decomposition Tree, Forecasting
53. Dynamic Titles:
"Sales Report for " & SELECTEDVALUE(Region[Name])
54. Target vs Actual KPI:
•	Use gauge visuals or conditional formatting
55. Variance Measures:
Variance = [Actual Sales] - [Budget Sales]
56. Last Refreshed Date:
LastRefresh = NOW()
________________________________________
Section J: Deployment & Power BI Service
57. Workspaces:
•	My Workspace vs App Workspace
58. Sharing Reports:
•	Users with Pro license, or Publish to Web (caution)
59. Data Refresh:
•	Scheduled refresh, manual refresh, incremental refresh
60. Dataset vs Dataflow:
•	Dataset: Ready-to-use data model
•	Dataflow: Pre-processed data, reusable across reports
61. Embedding Reports:
•	Embed in website or Power Apps using Embed URL or API
62. Permissions & Apps:
•	Control access via roles, assign Viewer/Member/Contributor permissions
________________________________________
Section K: Practical DAX Snippets
Purpose	DAX
Total Sales	SUM(Sales[Revenue])
Total Customers	DISTINCTCOUNT(Customer[CustomerID])
Profit	SUM(Sales[Revenue]) - SUM(Sales[Cost])
Profit Margin	DIVIDE([Profit], [Revenue])
Running Total	CALCULATE(SUM(Sales[Revenue]), FILTER(ALL('Date'), 'Date'[Date] <= MAX('Date'[Date])))
YoY Growth	DIVIDE([Sales] - CALCULATE([Sales], SAMEPERIODLASTYEAR('Date'[Date])), CALCULATE([Sales], SAMEPERIODLASTYEAR('Date'[Date])))
Top N Products	RANKX(ALL(Product), [Sales], , DESC, DENSE)
Last 3 Months Data	DATESINPERIOD('Date'[Date], MAX('Date'[Date]), -3, MONTH)
Dynamic Title	"Sales Report for " & SELECTEDVALUE(Region[Name])
________________________________________
Section L: Scenario-Based Practical Questions
63. Unpivot multiple columns: Use Power Query Unpivot feature for month-wise columns.
64. Top N regions dynamically: Use Top N filter or RANKX.
65. Handle missing cost values: Use COALESCE or IF(ISBLANK()).
66. % Contribution per product: DIVIDE([Sales], CALCULATE([Sales], ALL(Product)))
67. Average Sales per Customer: SUM(Sales)/DISTINCTCOUNT(Customer)
68. Dynamic KPI titles: SELECTEDVALUE() function.
69. Compare actual vs budget: Variance = [Actual] - [Budget]
70. Show last refresh date: Use NOW() measure or display in card visual.
________________________________________
End of Power BI Notes

I've attached the Document file also for downloads.
