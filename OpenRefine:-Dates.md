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

### Using the different in date/times, convert to "X hours X minutes" phrase

Given two column, one with the difference in hours (**Num_Hours**) and the other with the difference in minutes (**Num_Minutes**) which is the column that this new column is based on.

`if(cells.Num_Hours.value = 0,'',toString(cells.Num_Hours.value))  + if(cells.Num_Hours.value == 1,' hour ',' hours ') + if (mod(value,60) == 0,'',toString(mod(value,60)) + ' minutes') `

_Example_

if **Num_Hours** = `1` and **Num_Minutes** = `90`, the GREL above returns `1 hour 30 minutes`

## Get Date Part

See OpenRefine wiki for supported units.

`datePart(date d, string unit)`

_Example_

value.datePart("year")