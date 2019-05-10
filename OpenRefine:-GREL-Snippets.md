# GREL Snippets for Open Refine

See the OpenRefine wiki for an overview of [General Refine Expression Language](https://github.com/OpenRefine/OpenRefine/wiki/General-Refine-Expression-Language)

## Cross Referencing Projects

See the OpenRefine wiki for an overview of [Other GREL Functions](https://github.com/OpenRefine/OpenRefine/wiki/GREL-Other-Functions)

Null values can cause the expression to fail. Wrapping the cell.cross in an if() statement on non blank value resolves this.

`if(isNonBlank(value), cell.cross("PROJECT-2", "MATCH-POINT")[0].cells["RETURN-COLUMN"].value,'')`

See this webpage on [Merging Datasets with Common Columns](https://blog.ouseful.info/2011/05/06/merging-datesets-with-common-columns-in-google-refine/)

## Customized Facets

### Contains Numbers

`isNotNull(value.match(/.*(\d).*/))`

### Value Starts with String

`isNotNull(value.match(/^Title from.*/))`

OR

`isNotNull(startsWith(value, "Title from"))`

### String within Value

`isNotNull(value.match(/.*(Lib).*/))`

### One Value or Another

`or(value =="MODS_2017Su",value =="ETD-NAF")`

### Count occurrences of characters

`value.split("your string").length()-1 `

## Combining Values

### Concatenate Values of Multiple Columns

This example adds punctuation to format names that might have associated Terms of Address or Dates. Note that proper punctuation was added to `termsOfAddress` and `date` before running this GREL

`cells["family"].value + ', ' + cells["given"].value + if (cells["termsOfAddress"].value!='null', cells["termsOfAddress"].value,'') + if (cells["date"].value!='null', ' ' + cells["date"].value,'')`