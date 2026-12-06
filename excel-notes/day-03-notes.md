# Day 3: Excel Notes

## Example dataset

| A: First Name | B: Last Name | C: Product | D: Units Sold |
|---------------|--------------|------------|---------------|
| Ada           | Obi          | Laptop     | 5             |
| Tunde         | Bello        | Phone      | 8             |
| Chioma        | Eze          | Tablet     | 3             |

---

## Note 1: CONCATENATE

Joins text from different cells into one cell. It's the older merging function in Excel.

**Example:** `=CONCATENATE(A2," ",B2)` → Ada Obi

**Useful for:** building full names, IDs, or labels from separate columns.

---

## Note 2: CONCAT

The newer version of CONCATENATE. It does the same job, but it also accepts a whole range, so it's shorter to write.

**Example:** `=CONCAT(A2:B2)` → AdaObi (no space, because a range adds no separator; use `=CONCAT(A2," ",B2)` for a space)

**Useful for:** merging many cells quickly. Microsoft recommends it over CONCATENATE.

---

## Note 3: SUM

Adds up numbers in a cell range. It ignores text and empty cells.

**Example:** `=SUM(D2:D4)` → 16

**Useful for:** totals like sales, expenses, or quantities.
