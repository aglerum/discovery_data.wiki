# GREL Snippets for Open Refine

See the OpenRefine wiki for an overview of [General Refine Expression Language](https://github.com/OpenRefine/OpenRefine/wiki/General-Refine-Expression-Language)

## Creating Indexes

### Record Index

`row.record.index`

### Row index

`rowIndex+1`

## Filling Null Values within a Record (i.e. "fill up")

Add `isNull` conditional if there is a possibility of the cells already being populated.

`if(isNull(value), row.record.cells.OCLC.value[0],value)`

_Original Table_

RECORD | BIB | OCLC
--- | --- | ---
1|029243867|(OCoLC)30145531
2|028146296|
2|022940704|(OCoLC)03370311

_Result Table_

RECORD | BIB | OCLC
--- | --- | ---
1|029243867|(OCoLC)30145531
2|028146296|(OCoLC)03370311
2|022940704|(OCoLC)03370311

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

### Count Occurrences of Characters

`value.split("your string").length()-1`

### Facet by Facet Count

Facet the value on "value" for column "last_name".

`facetCount(value, "value", "last_name")`

## Create a column "based on" to parse out particular string

`substring(value,indexOf(value,'BY '))`

_Result string_

`BY MARGARET CHERYL ADAMS ROBYN G. WALL`

`BY THE AMINO ACID POOL IN NEUROSPORA CRASSA`

`BY RECIPROCAL EXERCISES ON THE FUNCTIONAL LEVEL OF PASSIVE CRIBCASES DESIGNATED AS MENTALLY RETARDED BY F. GENEVIEVE ANTONSON`

Count for occurrences of "BY". Note that in this case, there is no space before "BY " because the string may begin with "BY" and that the length() is not reduces by 1 as in the "Count Occurrences of Characters" snippet.

`value.split("BY ").length()`

For any counts of 2, review for double responsibility statements.

`BY JOHANN CHRISTIAN BACH. EDITED BY J. LEE MCHUGH`

For any strings that are not double responsibility statements, parse out the latter string.

`substring(value,indexOf(value,'BY '))`

Original String

`BY AN ANNOTATED EDITION OF LA CONTRAMYE DE COURT BY CHARLES FONTAINE BY MARIE CUYX BARNES`

Result String

`BY CHARLES FONTAINE BY MARIE CUYX BARNES`

Finally, remove the "BY" string from the Normalized Title. Facet the By_string column by blank and choose false and then transform the Normalized_Title column:

`replace(value, cells.By_string.value,'')`

Clean up the result: Edit cells>Common transformations>Trim the leading and trailing whitespaces

### Facet if Condition True in More than One Column

`and(contains(value,' BY '),contains(value,cells.Author_Last.value))`

_Faceted column (Normalized_Title) value_

`MAGNETIC AND TRANSPORT STUDIES OF BARUO₋3₋S BY CHARLES SCOTT ALEXANDER`

_Referred column (Author_Last) value_

`ALEXANDER`

## Combining Values

### Concatenate Values of Multiple Columns

This example adds punctuation to format names that might have associated Terms of Address or Dates. Note that proper punctuation was added to `termsOfAddress` and `date` before running this GREL

`cells["family"].value + ', ' + cells["given"].value + if (cells["termsOfAddress"].value!='null', cells["termsOfAddress"].value,'') + if (cells["date"].value!='null', ' ' + cells["date"].value,'')`

## Manipulating Strings

### Remove ".0" from numbers transformed to text; add leading a zero for single digit numbers. 

For example, the number "3" transforms to text as "3.0". If a single digit text number is need, use this GREL:

`replace(value,'.0','')`

However, if the text number needs to have a leading zero, e.g. "03" then add a length of value conditional:

`if (length(value) == 3, "0" + replace(value,'.0',''), replace(value,'.0',''))`

### Remove duplicate string in expected position

`if(value.match(/([A-Z]{3})\s([A-Z]{3})(.*)/)[0] == value.match(/([A-Z]{3})\s([A-Z]{3})(.*)/)[1],value.match(/([A-Z]{3})\s([A-Z]{3})(.*)/)[0] + value.match(/([A-Z]{3})\s([A-Z]{3})(.*)/)[2],value)`

_Original String_

`OSU OSU FDA`

_Result String_

`OSU FDA`

### First seven words of a string

Caution: This does not render consistently. Not sure why.

`substring(value,0, indexOf(value,value.split(" ")[7]))`

_Original String_

`EXPERIMENTAL STUDY AND MODELING OF NANOTUBE BUCKYPAPER COMPOSITE ACTUATOR FOR MORPHING STRUCTURE APPLICATIONS`

_Result String_

`EXPERIMENTAL STUDY AND MODELING OF NANOTUBE BUCKYPAPER`