# OpenRefine: Working with Arrays

## See the webpage for [GREL Array Functions](https://github.com/OpenRefine/OpenRefine/wiki/GREL-Array-Functions)

## Convert from arrays to strings and strings to arrays

### Convert sorted array into a string 

`sort(value).join(",")`

### Convert a string list into an array of strings

value = `47,48,48,49,49,49,50,50,50 [etc.]`

`value.split(",")`

Array elements output as strings: 

`[ "47", "48", "48", "49", "49", "49", "50", "50", etc.]`

### Count number of elements in a string list

`length(value.split(","))`

`[ "47", "48", "48", "49", "49", "49", "50", "50", etc.]` = 8

### Convert a string list into an array of numbers

`forEach(value.split(","), e, toNumber(e)))/length(forEach(value.split(","), e, toNumber(e))`

Array elements output as numbers: 

`[ 47, 48, 48, 49, 49, 49, 50, 50, etc.]`

### Join multiple cells of a column in each record

_Source_

`Record 1, Row 1: CONV||20||20050408||FSU60||`

`Record 1, Row 2: NCRD||20||20030807`

`Record 1, Row 3: NUPD||20||20030930`

`Record 1, Row 3: SBMERGE||20||20120623`

_GREL_

All elements of the array

`sort(row.record.cells.CAT.value).join("; ")`

Unique elements of the array

`sort(uniques(row.record.cells.CAT.value)).join("; ")`

-Result_

`Record 1, Row 1: 

### Join a particular range of array elements

Apply this GREL while in **records** mode.

_Source_

`Record 1, Row 1: $$aFTaSU$$bFSUER$$cERBK$$hQA278.2$$i.D7 1998eb$$m(ONLINE)`

`Record 1, Row 2: $$a(Source)B0003277- 687`

`Record 1, Row 3: $$a(FTaSU)WileyOnline20200514`

_GREL_

Only joins `row.record.cells.HOL_TEXT.value[1]` through `row.record.cells.HOL_TEXT.value[2]` (i.e. rows 2 and 3)

`sort(row.record.cells.HOL_TEXT.value.get(1,2)).join("; ")`

_Result_

`Record 1, Row 1: $$a(FTaSU)WileyOnline20200514; $$a(Source)B0003277- 687`
`Record 1, Row 2: $$a(FTaSU)WileyOnline20200514; $$a(Source)B0003277- 687`
`Record 1, Row 3: $$a(FTaSU)WileyOnline20200514; $$a(Source)B0003277- 687`

## Get Value of Last Array

_Source_

`1;2`

`1;2;3;4;5`

`1`

_GREL_ 

`split(value,";")[length(value.split(";"))-1]`

_Result_

`2`

`5`

`1`

