# Formulas for Google Sheets 

## Conditional Formatting

### Highlight Duplicates

`=countif(A:A,A1)>1`

### If number value is even

_For just one cell_

`=ISEVEN(value)`

`=ISEVEN(A2)`

_For a range of selected cells_

If range is C2:C657:

`=ISEVEN(C2:C657)`

### If number value is odd

_For just one cell_

`=ISODD(value)`

_For a range of selected cells_

If range is C2:C657:

`=ISODD(C2:C657)`

Even and odd formulas taken from [How to Use ISEVEN Function in Google Sheets, Formula Examples](https://infoinspired.com/google-docs/spreadsheet/iseven-function-in-google-sheets/)