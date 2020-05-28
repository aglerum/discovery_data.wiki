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

## Transpose variable number of rows into columns in OpenRefine

See this StackOverflow explanation that specifically parses sequential MARC data: [https://stackoverflow.com/questions/57233255/transpose-variable-number-of-rows-into-columns-in-openrefine](https://stackoverflow.com/questions/57233255/transpose-variable-number-of-rows-into-columns-in-openrefine)

Example Source

| RecordID | Tag  | Data               |
|--|--|--|
| 1        | 040a | CaABCD             |
| 1        | 245a | Go fish            |
| 1        | 245a | A guide to fish    |
| 1        | 246i | Fish series        |
| 1        | 260a | Fishing friends    | 
| 2        | 040a | CaABDC             |
| 2        | 245a | Happy trails       |
| 2        | 246i | Hiking series      | 
| 2        | 260i | The happy hiker    |
| 2        | 500a | Notes              |

The classic way to fix this in OpenRefine is to use "Transpose -> Columnize by key value". But this feature is poorly documented and can cause headaches even for OpenRefine developers. In your case, repeated fields will be problematic, so here is a possible solution.

1. Go to the "tag" column, click on "Transpose -> Columnize by key value" and use the following configuration (don't forget the "Note column (optional)")

![Screenshot 1](https://i.stack.imgur.com/0WHmG.png)

2. In the new column "Record ID: 040 a", click on "edit column -> Move Column To Beginning".

![Screenshot 2](https://i.stack.imgur.com/1JJ0C.png)

3. If you want to merge the repeated fields, go to each column that contains them and click on "Edit Cells -> Join Multi Value cells" by choosing a separator, for example "|".

![Screenshot 3](https://i.stack.imgur.com/l9OhT.png)

