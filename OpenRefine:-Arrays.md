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

### Convert a string list into an array of numbers

`forEach(value.split(","), e, toNumber(e)))/length(forEach(value.split(","), e, toNumber(e))`

Array elements output as numbers: 

`[ 47, 48, 48, 49, 49, 49, 50, 50, etc.]`