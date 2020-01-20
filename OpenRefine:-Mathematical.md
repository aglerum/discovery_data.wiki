# OpenRefine: Mathematical

## [GREL Math Functions](https://github.com/OpenRefine/OpenRefine/wiki/GREL-Math-Functions)

## Statistics: Min, Max, Mean, Median, and Mode

The Chicago Tribute created an extension for statistical calculations in OpenRefine ([Refine-Stats](https://github.com/sparkica/refine-stats)). 

However, regardless of whether this extension was installed in OSX `~Library/Application Support/OpenRefine/extensions` or `/Applications/OpenRefine.app/Contents/Resources/webapp/extensions`, it prevented OpenRefine from launching. 

Here are some workarounds using native GREL functions.

_Note:_ Values have to be typed as numbers, not strings, and Show As is in *record* mode

Where "Rate" is the column with number values within a record. See the example array below.

### Min 

`min(number d1, number d2)`

`sort(row.record.cells.Rate.value)[0]`

### Max

`max(number d1, number d2)`

`reverse(sort(row.record.cells.Rate.value))[0]`

### Mean

_Optional:_ `ceil()` rounds up to nearest integer

`ceil(sum(row.record.cells.Rate.value)/length(row.record.cells.Rate.value))`

### Median

row.record.cells.Rate.value[length(row.record.cells.Rate.value)/2]

_Component functions_

Gets length of the array (i.e. number of values)

`length(row.record.cells.Rate.value)`

Gets half of the length of the array

`length(row.record.cells.Rate.value)/2`

### Mode

_Note:_ When working with on particularly large dataset (361 Records, 86,250 Rows) the function below threw "Out of Bounds Exception" errors for 81 records. Unknown why. Remedied this by parsing out just those 81 records, using the function below to successfully transform all but 43 records, and then manually entering the value of the highest Text Facet for each record.

_See alternate method below using a list instead of an array._

Gets array value with position of highest facet count

`reverse(sort(row.record.cells.Rate.value))[indexOf(toString(facetCount(row.record.cells.Rate.value, "value", "Rate")),toString(reverse(sort(facetCount(row.record.cells.Rate.value, "value", "Rate")))[0]))]`

_Component functions_

Facet Count the array (Returns the facets counts for each value in the array)

`facetCount(row.record.cells.Rate.value, "value", "Rate")`

Finds highest number of this array

`reverse(sort(facetCount(row.record.cells.Rate.value, "value", "Rate")))[0]`

Gets index of array value with the facet count of the highest number

`indexOf(toString(facetCount(row.record.cells.Rate.value, "value", "Rate")),toString(reverse(sort(facetCount(row.record.cells.Rate.value, "value", "Rate")))[0]))`

### Example Array 

`row.record.cells.Rate.value` = 

[ 47, 48, 48, 49, 49, 49, 50, 50, 50, 50, 50, 50, 51, 51, 51, 51, 51, 51, 51, 51, 51, 52, 52, 52, 52, 52, 52, 52, 52, 52, 52, 52, 52, 52, 52, 52, 52, 52, 53, 53, 53, 53, 53, 53, 53, 53, 53, 53, 53, 53, 53, 53, 53, 53, 53, 53, 53, 53, 53, 53, 53, 54, 54, 54, 54, 54, 54, 54, 54, 55, 55, 55, 56, 56, 56, 56, 56, 57, 57, 58, 58, 59, 60, 61, 62, 62, 63, 63, 63, 64, 64, 65, 65, 65, 65, 65, 65, 65, 65, 66, 66, 66, 66, 66, 66, 66, 66, 67, 67, 67, 67, 67, 67, 67, 67, 67, 68, 68, 68, 68, 68, 68, 68, 68, 68, 68, 69, 69, 69, 69, 69, 69, 69, 69, 70, 70, 70, 70, 70, 70, 70, 70, 70, 70, 70, 70, 70, 70, 71, 71, 71, 71, 71, 71, 71, 71, 72, 72, 72, 72, 72, 72, 72, 73, 73, 73, 74, 74, 74, 74, 75, 75, 75, 75, 75, 75, 75, 75, 76, 76, 76, 76, 76, 76, 76, 76, 76, 76, 76, 77, 77, 77, 77, 78, 78, 79, 79, 80, 80, 80, 80, 80, 81, 81, 81, 81, 81, 81, 81, 81, 82, 82, 82, 82, 82, 83, 83, 83, 84, 85, 85, 85, 85, 86, 86, 86, 86, 86, 86, 86, 86, 87, 87, 89, 89, 90, 90, 91, 92, 92, 94, 94, 97, 98, 99, 102, 102, 106, 108 ]

### Alternate Method for Mode

_note:_ This may be the more accurate.

1.Create a sorted list of each record's value

`sort(row.record.cells.Rate.value).join(\",\")`

2.Use Jython to find the highest count for each element

_Based on:_ [Facet and Count duplicate patterns found in a cell value at each row](https://github.com/OpenRefine/OpenRefine/wiki/Recipes)

`from sets import Set`
`# function to show count of Duplicates in a List returning an array`
`def countDuplicatesInList(Day_Rate_Low_High):`
   `uniqueSet = Set(item for item in Day_Rate_Low_High)`
   `return [(item, Day_Rate_Low_High.count(item)) for item in uniqueSet]`

`v = countDuplicatesInList(value.split(","))`
 
`maxCount = max(v, key = lambda x: x[1]) `

`return maxCount[0]`