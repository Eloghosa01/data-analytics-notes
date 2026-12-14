# Excel Conditional Formatting and Charts

A guide to highlighting data and building clear charts.
Steps are for Excel on Windows. Cell references are examples.

## Highlight duplicates

1. Select the data cells, without the header.
2. Go to Home > Conditional Formatting > Highlight Cells Rules > Duplicate Values.
3. Pick a fill and click OK.

Excel highlights every copy, including the first. To count them:

```
=SUMPRODUCT(--(COUNTIF(range, range)>1))
```

You can also use the column filter > Filter by Color.

## Highlight an entire row

1. Select all data rows and columns, starting from the top-left data cell.
2. Go to Home > Conditional Formatting > New Rule.
3. Choose "Use a formula to determine which cells to format".
4. Enter a rule for the first selected row:

```
=TRIM($F2)="Cancelled"
```

The $ locks the column, while the row number moves down.

## Color scales and data bars

Select the numbers, then go to Home > Conditional Formatting > Color Scales
or Data Bars. Leave total rows out of the selection.

## Icon sets

1. Select the values > Conditional Formatting > Icon Sets.
2. Open Manage Rules > Edit Rule.
3. Set your thresholds. To use fixed values such as 1 and 0.85, change
   Type from Percent to Number.

## Sorted bar chart

1. Sort the data from largest to smallest.
2. Select the labels and values (hold Ctrl for separate columns).
3. Insert > Bar Chart > Clustered Bar.
4. Double-click the category axis and tick "Categories in reverse order".
5. Add data labels and remove unnecessary legends.

## Line chart for trends

1. Arrange periods in date order, not alphabetical order.
2. Insert > Line Chart > Line with Markers.
3. Label the axis with its unit or currency.
4. Note any incomplete periods or unusual values under the chart.

## Combo chart (actual vs target)

1. Select the category, actual and target columns.
2. Insert > Combo Chart > Create Custom Combo Chart.
3. Set actual to Clustered Column and target to Line with Markers.
4. Leave Secondary Axis unticked when both use the same unit.

## Chart titles

State the finding rather than the label. Instead of "Revenue by store",
write "[Store] leads revenue by [amount]".
