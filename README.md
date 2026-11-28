Power BI Sales Dashboard

A small Power BI report built to practice the full workflow: loading data, cleaning it in Power Query, building a measure, and presenting it so someone else can use it.

Dashboard

What it shows
Total Revenue for the selected salesperson, or for everyone when nothing is selected
Revenue by month, with months that have no orders shown as empty instead of skipped
Sales by person: units sold and total revenue for each of six salespeople
A slicer to filter the whole report by salesperson
Data

sales.csv holds 300 made up sales orders from 2026 with these columns: OrderID, OrderDate, Region, SalesPerson, Product, Units, UnitPrice. The data is synthetic and was generated for practice. It is not real company data.

What I did

Cleaning (Power Query)

Checked and fixed column data types
Found a duplicate salesperson caused by a trailing space and lowercase letters ("priya "), then fixed it with Trim and Capitalize Each Word so one person is not counted as two
Found an order with a missing Units value and removed it, since a blank would break any Units x UnitPrice calculation and replacing it with 0 would claim the order sold nothing. This left 299 orders.

Parameter, then slicer

First built a text parameter (SalesPersonName) and used it to filter the data in Power Query, to learn how parameters work
Then removed that filter and used a slicer instead. A parameter decides what data gets loaded, while a slicer filters data that is already loaded. A slicer needs all six people in the model.

Measure (DAX)

Total Revenue = SUMX(sales, sales[Units] * sales[UnitPrice])

Summing Units and UnitPrice separately would give the wrong answer. SUMX multiplies the two on each row first and then adds the results.

Report

Turned on "Show items with no data" so empty months appear on the chart
Displayed full numbers instead of shortened ones such as 670.5K
Checking the results

I checked the dashboard against the source file with a separate calculation, and the numbers match:

Salesperson	Units	Revenue
Chen	305	$133,780
Marcus	375	$128,190
Aaliyah	302	$121,490
Priya	351	$115,025
Sofia	322	$104,090
Luc	241	$67,905
Total	1,896	$670,480

What I found
Chen has the highest revenue, but Marcus sold the most units. Chen's orders were worth more on average.
September is the best month overall at $84,685, and June is the lowest at $30,495.
One person's low month can come from just a few small orders. Marcus's July total of $1,495 came from three orders, with no laptops among them.
Files
sales-dashboard.pbix: the Power BI report
sales.csv: the practice data
dashboard.png: screenshot of the report
To open it

Open sales-dashboard.pbix in Power BI Desktop (Windows). If Power BI asks, point it to sales.csv.