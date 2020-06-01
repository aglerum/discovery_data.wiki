# Formulas for Google Sheets 

## Conditional Formatting

### Highlight Duplicates

`=countif(A:A,A1)>1`

### Highlight Even Values

This is useful if your sheet has a record index column, for example record index = 1 for all rows that start with the first unique BIB number, index = 2 for all rows that start with the second unique BIB number, etc.

`=MOD(A1,2)=1`