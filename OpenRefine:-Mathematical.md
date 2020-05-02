# OpenRefine: Mathematical

## [GREL Math Functions](https://github.com/OpenRefine/OpenRefine/wiki/GREL-Math-Functions)

## Statistics: Min, Max, Mean, Median, and Mode

The Chicago Tribute created an extension for statistical calculations in OpenRefine ([Refine-Stats](https://github.com/sparkica/refine-stats)). 

However, regardless of whether this extension was installed in OSX `~Library/Application Support/OpenRefine/extensions` or `/Applications/OpenRefine.app/Contents/Resources/webapp/extensions`, it prevented OpenRefine from launching. 

There are a few native GREL functions, however they can only take two number values:

`min(number d1, number d2)`

`max(number d1, number d2)`

## Statistics using GREL and Jython

_Note:_ Values have to be typed as numbers, not strings, and Show As is in *record* mode. See [[OpenRefine:-Arrays]] for functions that convert arrays to strings and vice versa.

These functions are illustrating when "Rate" is the column with number values within a record. See the example array below.

### Min 

`sort(row.record.cells.Rate.value)[0]`

### Max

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

This method uses a list of the value array of each record. After the list has been created, all but the first row f each record can be removed. This is especially helpful when working with large data sets.

**Create a sorted list of each record's value**

`sort(row.record.cells.Rate.value).join(\",\")`

**Transform using Jython to find the highest count for each element**

_Based on:_ [Facet and Count duplicate patterns found in a cell value at each row](https://github.com/OpenRefine/OpenRefine/wiki/Recipes)

`from sets import Set`
`def countFacetInList(Record_Rate_Sorted):`
   `uniqueSet = Set(item for item in Record_Rate_Sorted)`
   `return [(item, Record_Rate_Sorted.count(item)) for item in uniqueSet]`

`v = countFacetInList(value.split(","))`
 
`maxCount = max(v, key = lambda x: x[1]) `

`return maxCount[0]`

## Split arrays by mode into top and bottom arrays

_Note: _This is assuming a column named Mode with the array's mode values. 

value = a string list, i.e. 47,48,48,49,49,49,50,50,50 [etc.]

### Top Array (Mode and higher)

`slice(value, indexOf(value, toString(cells.Mode.value)))`

### Bottom Mode (Less than Mode)

`slice(value, 0, indexOf(value, toString(cells.Mode.value)))`

## Number to String without Scientific Notation

_Example_

value = `10285214` (as Number)

_GREL_

toString(value)

_Result_

`1.0285214E7`

_GREL_

`value.floor().toString()`

_Result_

`10285214` as String