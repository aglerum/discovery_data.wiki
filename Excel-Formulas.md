# Excel Formulas

## Conditional Highlighting

### Highlight rows if column A value is even or odd

1. Select dataset
2. Create a new rule using this formula:

_Even_

`=MOD($A1, 2)=1`

_Odd_

`=MOD($A1, 2)=0`

### Highlight values when the value changes

#### Highlight the last value when it is different from the following

`=$A3<>$A2`

## Concatenate corresponding cell contents if another column contains same value

Adapted from [How to concatenate cells if same value exists in another column in Excel](https://www.extendoffice.com/documents/excel/3153-excel-concatenate-if-same-value.html).

_Original_

| No.|Color|
| ----- |:-----:|
| 1 | blue |
| 1 | red |
| 1 | pink |
| 1 | yellow |
| 2| blue |
| 2 | red |
| 2| pink |
| 3| yellow|

1. Select a blank cell besides the second column (here we select cell `C2`), enter formula `=IF(A2<>A1,B2,C1 & "," & B2) `into the formula bar, and then press the **Enter **key
2. Then select cell `C2`, and drag the **Fill Handle** down to cells you need to concatenate.
3. Enter formula `=IF(A2<>A3,CONCATENATE(A2,",""",C2,""""),"")` into cell `D2`, and drag **Fill Handle** down to the rest cells.
4.Select cell `D1`, and click **Data > Filter**.
5. Click the drop-down arrow in cell `D1`, uncheck the (Blanks) box, and then click the **OK **button. You can see the cells are concatenated if the first column values are same.

_Result of Step 2_

| No.|Color|Concat|
| ----- |:-----:|-----|
| 1 | blue | blue |
| 1 | red | blue,red |
| 1 | pink | blue,red,pink |
| 1 | yellow | blue,red,pink,yellow |
| 2| blue | blue,red |
| 2 | red | blue |
| 2| pink | blue,red,pink |
| 3| yellow| yellow |
| 3|  | 0|

## Highlight rows if column A value is even or odd

1. Select dataset
2. Create a new rule using this formula:

_Even_

`=MOD($A1, 2)=1`

_Odd_

`=MOD($A1, 2)=0`

## Days since today

_Original_

| Created|Days Since Created|
| ----- |-----|
| 1/23/19 | |

Verify that the "Created column in Date format and the "Days Since Created" is in Number format.

Enter this formula ('today' was 6/10/19)

`=DAYS(TODAY(),A2)`

_Result_

| Created|Days Since Created|
| ----- |-----|
| 1/23/19 | 138 |

## Compare side-by-side text values in columns

`=IF(EXACT(A2,B2),"Yes","No")`

## Compare two columns for duplicates

`=COUNTIF($B:$B, $A1)`

## Sum If Text Equals

_rng _is the range of the count values
_&a1&_ is the column with the text values

### Generic formula

`=SUMIF(range,text,sum_range)`

* _range_ is column with the text values
* _text_ is the text to match
* _sum_range_ is the column with the count values


### Example

`=SUMIF(D2:D247,G2,E2:E247)`

* _D2:D247_ is column with the text values)
* _G2_ is the text to match
* _E2:E247_ is the column with the count values

## Convert Underscored Text to Camel Case

A1 is the text to convert

`=LOWER(LEFT(A1)) & MID(SUBSTITUTE(PROPER(A1),"_",""),2,LEN(A1))`

## Extract Numbers from String

_Example:_

`UFHHC GEN55766`

_Formula:_

`=RIGHT(A2,LEN(A2)-MIN(FIND({0,1,2,3,4,5,6,7,8,9},A2&"0123456789"))+1)`

_Result:_

`5766`

## Extract Text from String

_Example:_

`UFHHC GEN55766`

`=LEFT(A2,MIN(FIND({0,1,2,3,4,5,6,7,8,9},A2&"0123456789"))-1)`

_Result:_

`UFHHC GEN`