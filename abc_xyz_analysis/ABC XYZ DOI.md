1. Download data:
	1. Stock
	2. Sales
	3. COGS
2. Connect the data as one file
3. Extract the year and month (period) as Period column
``` spreadsheet
=TEXT(B2;"rrrr-mm")
```
4. Copy the Period formula to next sheet (Stock or Sales)
5. Connect prices from COGS sheet
``` spreadsheet
=IFERROR(INDEX(COGS!$B$2:$B$5175;MATCH(A2;COGS!$A$2:$A$5175;0));0)
```
6. Calculate the value by multiplying the quantity by the price
7. Select all (Ctrl+A) Insert -> Pivot table (as new sheet)
8. Drag and drop SKU as rows, drag and drop Period as Filter, drag and drop Sales or Stock value as Values
9. Sort the rows (SKU) Descending based Sales or Stock value
10. Calculate the ratio of sales or stock in the entire portfolio
``` spreadsheet
=B4/SUM($B$4:$B$9000)
```
11. Calculate the cumulative ratio of sales or stock
``` spreadsheet
=SUM(C$4:C4)
```
12. Assigning the ABC groups based on the cumulative ratio values
``` spreadsheet
=IF(D4<0,8;"A";IF(D4<0,95;"B";"C"))
```
13. Do the same for other dataset like stock or vice versa
14. Alternative pivot from long to wide formula
``` spreadsheet
=SUMIFS(Sales!$F$2:$F$95453;Sales!$A$2:$A$95453;$A2;Sales!$D$2:$D$95453;T$1)
```
# Days of inventory
1. Connect Stock, Sales, and COGS and go to Stock sheet
2. Extract the year and month (period) as Period column
``` spreadsheet
=TEXT(B2;"rrrr-mm")
```
2. Connect prices from COGS sheet
``` spreadsheet
=IFERROR(INDEX(COGS!$B$2:$B$5175;MATCH(A2;COGS!$A$2:$A$5175;0));0)
```
3. Calculate the value by multiplying the quantity by the price
4. Copy the Period, COGS, and Stock value columns to Sales sheet and change the header from Stock value to Sales value
5. Connect sales values from Sales sheet via SUMIFS formula
``` spreadsheet
=SUMIFS(Sales!$F$2:$F$95453;Sales!$A$2:$A$95453;A29;Sales!$D$2:$D$95453;D29)
```
6. Calculate Days of inventory as new column (for grade 3)
``` spreadsheet
=IFERROR(F2/G2*30;365)
```
7. (for grade 5) If we want to have days of inventory from left to right we select Stock data from SKU (column A) to Sales value (column G) and Insert a pivot table in new sheet
8. We drag and drop SKU as rows, Period as column and create new calculated field inside pivot table. PivotTable Analyze -> Fields, Items and Sets -> Calculated Field. Name it DOI and put the following formula
``` spreadsheet
= 'Stock value'/ 'Sales value'*30
```
9. (for grade 5 but without the pivot table) Copy SKU column and paste it in new sheet. Remove duplicates (Data -> Remove duplicates)
10. Copy the Period column paste as values it in the same sheet and remove duplicates copy again and paste as transposed for headers 
11. Input the formula for Days of Inventory in B2
``` spreadsheet
=IFERROR(SUMIFS(Stock!$F$2:$F$95453;Stock!$A$2:$A$95453;$A2;Stock!$D$2:$D$95453;B$1)/SUMIFS(Sales!$F$2:$F$95453;Sales!$A$2:$A$95453;$A2;Sales!$D$2:$D$95453;B$1)*30;365)
```

