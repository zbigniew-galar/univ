### Prompt that generated workable Days of Inventory code in Python
``` prompt
New task generate a python code that will calculate days of inventory for the same input data assuming that the formula for any given SKU is value of the stock (quantity multiplied by COGS)
=IFERROR(E2/G2*30;0)

and if we want to have an aggregated days of inventory use the following formula of aggregating a sum of stock for a specific period divided by the aggregated sum of sales multiplied by 30
=SUM(E2:E3)/SUM(G2:G3)*30

Calculate days of inventory for each SKU and period combination on top of this for the entire sales ABC group and XYZ group
```
