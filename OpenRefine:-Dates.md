# OpenRefine: Dates

See OpenRefine wiki for all [Date Function](https://github.com/OpenRefine/OpenRefine/wiki/GREL-Date-Functions).

## Transform String to Date

See OpenRefine wiki for the list of pattern letters.

_Pattern_

`toDate(o, boolean month_first / format1, format2, ... )`

## Difference between Given Date/Times

For dates, returns the difference in given time unit (eg. "minutes", "hours", "days", "weeks", "months", "years").

_Pattern_

`diff(cells['date1'].value, cells['date2'].value, "days")`

_Example_

`diff(value, cells['Start Date'].value, "days")`

### Using the difference in date/times, convert to "X hours X minutes" phrase

Given two column, one with the difference in hours (**Num_Hours**) and the other with the difference in minutes (**Num_Minutes**) which is the column that this new column is based on.

`if(cells.Num_Hours.value = 0,'',toString(cells.Num_Hours.value))  + if(cells.Num_Hours.value == 1,' hour ',' hours ') + if (mod(value,60) == 0,'',toString(mod(value,60)) + ' minutes') `

_Example_

if **Num_Hours** = `1` and **Num_Minutes** = `90`, the GREL above returns `1 hour 30 minutes`

## Get Date Part

See OpenRefine wiki for supported units.

`datePart(date d, string unit)`

_Example_

`value.datePart("year")`

## Transform M/D/YY to YYYY-MM-DD

9/1/18

_Issue 1:_ Some of the years are in the 1900s and others are in the 2000s. Since the values are text and not numbers, a "greater than" if statement cannot be used. 

_Issue 2:_ Some of the months and days are only one digit. 

_Solution:_ Create a helper column to convert the year as string to year as date. (Note that this dataset only had 2000 years up to 2019.) For month or day, use if statements to add a leading zero if the length of the month or day digits is one.

1. Create a column named YEAR based on the M/D/YY column using this GREL: 'value.split('/')[2]'
2. Transform the YEAR column To number
3. In the M/D/YY column, use this GREL:

`if(cells.YEAR.value > 19,'19','20') + value.split('/')[2] + '-' + if(length(value.split('/')[0]) == 1, '0' + value.split('/')[0],value.split('/')[0]) + '-' + if(length(value.split('/')[1]) == 1, '0' + value.split('/')[1],value.split('/')[1])`

Delete the YEAR column.

## Transform D-MON-YY to YYYY-MM-DD

01-Oct-19

Note that in this case, the day consists of two digits.

1. Create a column named YEAR based on the D-MON-YY column using this GREL: 'value.split('-')[2]'
2. Transform the YEAR column To number
3. In the M/D/YY column, Transform to Uppercase
4. Transform again use this GREL:

`if(cells.YEAR.value > 19,'19','20') + value.split('-')[2] + '-' + if(value.split('-')[1] == 'JAN','01',if(value.split('-')[1] == 'FEB','02',if(value.split('-')[1] == 'MAR','03',if(value.split('-')[1] == 'APR','04',if(value.split('-')[1] == 'MAY','05',if(value.split('-')[1] == 'JUN','06',if(value.split('-')[1] == 'JUL','07',if(value.split('-')[1] == 'AUG','08',if(value.split('-')[1] == 'SEP','09',if(value.split('-')[1] == 'OCT','10',if(value.split('-')[1] == 'NOV','11',if(value.split('-')[1] == 'DEC','12','ERROR')))))))))))) + '-' + value.split('-')[0]`

Delete the YEAR column.

## Transform DAY MON DD HH:MM:SS YYYY to YYYY-MM-DD

_Original String_

`Tue Aug 14 11:31:13 2018`

_GREL Parts_

Parse Year

`substring(value,20)`

Parse Date

`substring(value,8,10)`

Conditional for converting 3-character Month to 2-digit number

`if(substring(value,4,7) == 'Jan','01',if(substring(value,4,7) == 'Feb','02',if(substring(value,4,7) == 'Mar','03',if(substring(value,4,7) == 'Apr','04',if(substring(value,4,7) == 'May','05',if(substring(value,4,7) == 'Jun','06',if(substring(value,4,7) == 'Jul','07',if(substring(value,4,7) == 'Aug','08',if(substring(value,4,7) == 'Sep','09',if(substring(value,4,7) == 'Oct','10',if(substring(value,4,7) == 'Nov','11',if(substring(value,4,7) == 'Dec','12',''))))))))))))`

_Complete GREL_

`substring(value,20) + '-' + if(substring(value,4,7) == 'Jan','01',if(substring(value,4,7) == 'Feb','02',if(substring(value,4,7) == 'Mar','03',if(substring(value,4,7) == 'Apr','04',if(substring(value,4,7) == 'May','05',if(substring(value,4,7) == 'Jun','06',if(substring(value,4,7) == 'Jul','07',if(substring(value,4,7) == 'Aug','08',if(substring(value,4,7) == 'Sep','09',if(substring(value,4,7) == 'Oct','10',if(substring(value,4,7) == 'Nov','11',if(substring(value,4,7) == 'Dec','12','')))))))))))) + '-' + substring(value,8,10)`

_Result String_

`2018-09-03`

## Assigns Fiscal Year Based on Year and Month

_Note:_ This GREL only works when both Year and Month values are numbers, not text

Add a column based in the Year column using this GREL:

`if(cells.Month.value < 7, "FY" + (value - 1) + "-" + (value) , "FY" + (value) + "-" + (value + 1))`

_Result_

`FY2019-2020`
