# OpenRefine: Dates

See OpenRefine wiki for all [Date Function](https://github.com/OpenRefine/OpenRefine/wiki/GREL-Date-Functions).

## Transform String to Date

See OpenRefine wiki for the list of pattern letters.

_Pattern_
`toDate(o, boolean month_first / format1, format2, ... )`

_Example_


## Difference between Given Date/Times

For dates, returns the difference in given time unit (eg. "minutes", "hours", "days", "weeks", "months", "years").

_Pattern_

`diff(cells['date1'].value, cells['date2'].value, "days")`

_Example_

`diff(value, cells['Start Date'].value, "days")`

## Get Date Part

See OpenRefine wiki for supported units.

`datePart(date d, string unit)`

_Example_

value.datePart("year")