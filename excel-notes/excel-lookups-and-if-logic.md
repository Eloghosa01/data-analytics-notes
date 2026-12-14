# Excel Lookups and IF Logic

A guide to finding values across sheets and applying conditions in Excel.
Replace names such as lookup_value and lookup_range with your own cells and columns.

## Before you start

- Keep a backup of your workbook.
- Make sure lookup tables have one header row, with no blank rows or merged cells.
- Turn ranges into tables with Ctrl + T and name them on the Table Design tab.
- Use exact match (FALSE or 0) unless you need ranges or bands.
- Lock ranges with F4 so they don't move when you copy a formula.

## Common errors

| Error | Meaning |
|---|---|
| #N/A | The lookup value was not found |
| #REF! | A reference is broken, or a column number is out of range |
| #VALUE! | Wrong type of value, such as text where a number is needed |
| #NAME? | Excel doesn't recognise a function or name |
| #DIV/0! | Division by zero or an empty cell |

## VLOOKUP

```
=VLOOKUP(lookup_value, table_array, col_index_num, FALSE)
```

- The lookup column must be the leftmost column of table_array.
- col_index_num is counted from the left of the selected range, starting at 1.

## INDEX and MATCH

```
=INDEX(return_range, MATCH(lookup_value, lookup_range, 0))
```

MATCH finds the row position, and INDEX returns the value at that position.
Both ranges must be the same size and start on the same row.

Inserting a column inside a lookup table can break VLOOKUP, because the column
number is typed in. INDEX and MATCH adjust automatically.

## XLOOKUP (Microsoft 365 or Excel 2021 and later)

```
=XLOOKUP(lookup_value, lookup_array, return_array, "Not found")
```

## Two-way lookup

```
=INDEX(data_block, MATCH(row_value, row_headers, 0), MATCH(column_value, column_headers, 0))
```

data_block holds only the values, without headers. If matching by month,
check whether the headers are text or real dates. For text headers:

```
=TEXT(date_cell, "mmm yyyy")
```

## Approximate match (bands and tiers)

```
=VLOOKUP(value, band_table, 2, TRUE)
```

Returns the largest threshold less than or equal to the value. The first column
must be sorted smallest to largest. Test values on, just below and just above
each threshold.

## Troubleshooting #N/A

- COUNTIF(range, cell): does the value exist?
- LEN(cell): are there extra characters or spaces?
- EXACT(cell1, cell2): are the two identical, including capitals?
- ISTEXT and ISNUMBER: are the data types the same?

## IF logic

```
=IF(test, value_if_true, value_if_false)
=IF(AND(test1, test2), "Yes", "No")
=IFS(test1, result1, test2, result2, TRUE, result3)
```

IFS (Excel 2019 or later) stops at the first true test, so order tests carefully.

Test for blanks before doing a lookup:

```
=IF(LEN(TRIM(A2))=0, "Blank", XLOOKUP(A2, ids, results, "Not registered"))
```

## Counting and adding with conditions

```
=COUNTIF(range, criteria)
=COUNTIFS(range1, criteria1, range2, criteria2)
=SUMIFS(sum_range, criteria_range, criteria)
```

Put text and comparisons in quotes, for example, "Completed" or ">=1000".
