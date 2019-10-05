# Working with OpenRefine Columns and Cells

## Joining Multiple Cells in a Record

This method is very useful for working with Print08 reports with multiple holdings locations.

1. With the project `Show as:` set to `Records`, go to the dropdown menu of the column with multiple cells.
2. Go to `Edit cells > Join multi-valued cells`.
3. Enter a pipe (`|`) for the separator.
4. Click `OK`.

## Transposing record rows to columns

Use Get multiple rows from a Record row column to transpose values into columns for each ordinal name, i.e., the first value is transformed into a column for Value1, the second value into a column for Value2, etc. 

1. Add a column based on that new column using this GREL: `row.record.cells["NAME-OF-COLUMN-TO-TRANSPOSE"].value[0]` for Value1; `row.record.cells["NAME-OF-COLUMN-TO-TRANSPOSE"].value[1]` for Value2, etc.
2. Blank down the first, i.e. index column
3. Facet by blank
4. Remove matching rows

