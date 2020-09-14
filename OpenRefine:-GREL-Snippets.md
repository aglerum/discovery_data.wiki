# GREL Snippets for Open Refine

See the OpenRefine wiki for an overview of [General Refine Expression Language](https://github.com/OpenRefine/OpenRefine/wiki/General-Refine-Expression-Language)

## Creating Indexes

See this resource: [Creating Row and Record Indexes](https://kb.refinepro.com/2012/06/creating-row-and-record-index.html)

### Record Index

`row.record.index+1`

### Row index

`rowIndex+1`

### Index of a row within a record

`row.index - row.record.fromRowIndex+1`

## Parsing into Sections

After creating a column using `rowIndex+1` above, create a column based on the row index numbers using this GREL:

`if(value < 1001,'Section 1',if(and(value > 1000, value < 2001),'Section 2',if(and(value > 2000, value < 3001),'Section 3',if(and(value > 3000, value < 4001),'Section 4',if(and(value > 4000, value < 5001),'Section 5',if(and(value > 5000, value < 6001),'Section 6',if(and(value > 6000, value < 7001),'Section 7',if(and(value > 7000, value < 8001),'Section 8',if(and(value > 8000, value < 9001),'Section 9',if(and(value > 9000, value < 10001),'Section 10',''))))))))))`


## Filling Null Values within a Record (i.e. "fill up")

_Original Table_

RECORD | BIB | OCLC
--- | --- | ---
1|029243867|(OCoLC)30145531
2|028146296|
2|022940704|(OCoLC)03370311

_GREL_

Add `isNull` conditional if there is a possibility of the cells already being populated.

`if(isNull(value), row.record.cells.OCLC.value[0],value)`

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

### Contains Numbers (anywhere in the string)

`isNotNull(value.match(/.*(\d).*/))`

### Contains Letters (anywhere in the string)

`isNotNull(value.match(/.*([A-Za-z]).*/))`

### Contains Punctuation (anywhere in the string)

'isNotNull(value.match(/.*([\\\^$\.\|\?\*\+\(\)\[\{~!@#%}":><`=;\/,\-']).*/))'

### Leading Zeroes

`if(value.startsWith(value.match(/(^0*)(\d*)/)[0]),value.match(/(^0*)(\d*)/)[0],'')`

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

## Parse by Particular Character

_Original String_

`FAMU ARCHITECTURE LIBRARY`

_GREL_

`split(value,' ')[0]`

_Result String_

`FAMU`

_GREL_

`split(value,' ')[1]`

_Result String_

`ARCHITECTURE`

`split(value,' ')[2]`

_Result String_

`LIBRARY`

## Parse Subfields in Aleph Sequential

See **Better Solution** below.

_Original String_

`$$affmfgc$$bGCUMN$$cMAIN$$hHF5387$$i.B6 1997$$xnoc2`

_GREL_

In this example, the value for $a is parsed.

`value.match(/(\${2}a{1})(.*)(\${2}b{1}).*/)[1]`

_Result String_

`ffmfgc`

In this example, the value for $h is parsed.

`value.match(/(.*\${2}h{1})(.*)(\${2}i{1}).*/)[1]`

_Result String_

`HF5387`

Note: The examples above are effective in parsing subfields $a-c and $h but further parsing is necessary to account for subfields $i, $t, $x, and $z. 

For example, this GREL parsing out the $i from the $x but does not parse out $t.

_GREL_

`if(contains(value, '$$x'),value.match(/.*(\${2}i{1})(.*)(\${2}x{1}.*)/)[1],value.match(/^(.*\${2}i{1})(.*)?/)[1])`

_Original String_

`$$affmfgc$$bGCUMN$$cMAIN$$hHF5387$$i.B6 1997$$xnoc2`

_Result String_

`.B6 1997`

_Original String_

`$$aFPeU$$bWFPAC$$cPGEN$$hPS3511.A86$$iS68 1956`

_Result String_

`S68 1956`

_Original String_

`$$aFPeU$$bWFPAC$$cPGEN$$hPS3511.A86$$iS68 1956$$t2`

_Result String_

`S68 1956$$t2`

Workaround: Strip subsequent subfields using this pattern.

1. Filter by `contains(value,'$$')`, select true.
2. Get the substring before the delimiter: `substring(value,0,indexOf(value,'$$'))`.

Or better yet, achieve the same thing using a conditional/

`if(contains(value,'$$'),substring(value,0,indexOf(value,'$$')),value)`

### **Better Solution**

Check if regex pattern matches the source string. If so, then select one substring else the existing value.

SUBFIELD_U is the source column; SUBFIELD_Z is the transformed column. 

_GREL_

`if(cells.SUBFIELD_U.value == cells.SUBFIELD_U.value.match(/(\${2}u.*\${2}y.*\${2}x.*\${2}z.*)/)[0],cells.SUBFIELD_U.value.match(/(\${2}u.*)(\${2}y.*)(\${2}x.*)(\${2}z.*)/)[3],value)`

_Regex pattern matches the source string_

`$$uhttp://search.ebscohost.com/login.aspx?authtype=ip,uid&profile=ehost&defaultdb=gnh$$yConnect Now$$xdb-ebsco$$zLicense limits access to current students, staff, and faculty of the University of Florida.`

_Result_

`$$zLicense limits access to current students, staff, and faculty of the University of Florida.`

_Regex pattern matches the source string does not match the source string_

$$uhttp://ovidsp.ovid.com/ovidweb.cgi?T=JS&NEWS=n&CSC=Y&PAGE=booktext&D=books&AN=02070851$&XPATH=/PG(0)$$zAccess restricted: Dal users only.$$zPlease use Logoff to exit.$$zUnlimited access available.

_Result_

Null, since that was the existing value. In practice the column to be populated is faceted for blanks cells only.

_Note:_ Verify the transformation. Results can vary with repeated subfield codes.

After parsing out subfield string (into SUBFIELD_Z column), remove that subfield string from the source column (SUBFIELD_U). 

_Note:_ The column with the parsed values needs to be facet by blank and set to false. The replace is only effective if values are present otherwise the source values are nulled out.

`if(contains(value,'$$z'),replace(value, cells.SUBFIELD_Z.value,''),value)`

This GREL parse out consecutive subfield strings:

`if(cells.SUBFIELD_U.value == cells.SUBFIELD_U.value.match(/(\${2}u.*\${2}z.*\${2}z.*\${2}z.*)/)[0],join(cells.SUBFIELD_U.value.match(/(\${2}u.*)(\${2}z.*)(\${2}z.*)(\${2}z.*)/).get(1,4),''),value)`

_Source_

`$$uhttp://ovidsp.ovid.com/ovidweb.cgi?T=JS&NEWS=n&CSC=Y&PAGE=booktext&D=books&AN=02070851$&XPATH=/PG(0)$$zAccess restricted: Dal users only.$$zPlease use Logoff to exit.$$zUnlimited access available.`

_Result_

`$$zAccess restricted: Dal users only.$$zPlease use Logoff to exit.$$zUnlimited access available.`

## Parse out interior string plus conditional

_Original String_

`aglerum (Annie Glerum)`

`Nobody in particular`

_GREL_

`if(not(startsWith(value,'Nobody')), substring(substring(value,0,indexOf(value,')')),indexOf(value,'(')+1),'No Owner')`

_Result String_

`Annie Glerum`

`No Owner`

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

Note that the predicate (`[0]`) indicates the capturing group. For example, with `value.match(/([A-Z]{3})\s([A-Z]{3})(.*)/)[0]`, `([A-Z]{3})` is the first group.

#### Example 1
_Original String_

`OSU OSU FDA`

_GREL_

`if(value.match(/([A-Z]{3})\s([A-Z]{3})(.*)/)[0] == value.match(/([A-Z]{3})\s([A-Z]{3})(.*)/)[1],value.match(/([A-Z]{3})\s([A-Z]{3})(.*)/)[0] + value.match(/([A-Z]{3})\s([A-Z]{3})(.*)/)[2],value)`

_Result String_

`OSU FDA`

#### Example 2

_Original String_

`1 FSU Holding;3 other SUL Holdings;3 other SUL Holdings;1 FSU Holding;3 other SUL Holdings;;;`

_GREL_
`value.match(/.*(\d{1}\s[A-Z]{3}\sHolding).*/)[0] + '; ' +  value.match(/.*(\d{1}\s(other)\s[A-Z]{3}\sHoldings).*/)[0]`

_Result String_

`1 FSU Holding; 3 other SUL Holdings`

### First seven words of a string

Caution: This does not render consistently. Not sure why. Check result. It may be because of leading or trailing spaces.

_Original String_

`EXPERIMENTAL STUDY AND MODELING OF NANOTUBE BUCKYPAPER COMPOSITE ACTUATOR FOR MORPHING STRUCTURE APPLICATIONS`

_GREL_

`substring(value,0, indexOf(value,value.split(" ")[7]))`

_Result String_

`EXPERIMENTAL STUDY AND MODELING OF NANOTUBE BUCKYPAPER`

## Create a column "based on" to parse out particular string

_GREL_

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

_Original String_

`BY AN ANNOTATED EDITION OF LA CONTRAMYE DE COURT BY CHARLES FONTAINE BY MARIE CUYX BARNES`

_GREL_

`substring(value,indexOf(value,'BY '))`

_Result String_

`BY CHARLES FONTAINE BY MARIE CUYX BARNES`

Finally, remove the "BY" string from the Normalized Title. Facet the By_string column by blank and choose false and then transform the Normalized_Title column:

`replace(value, cells.By_string.value,'')`

Clean up the result: Edit cells>Common transformations>Trim the leading and trailing whitespaces

### Facet if Condition True in More than One Column

_Faceted column (Normalized_Title) value_

`MAGNETIC AND TRANSPORT STUDIES OF BARUO₋3₋S BY CHARLES SCOTT ALEXANDER`

_GREL_

`and(contains(value,' BY '),contains(value,cells.Author_Last.value))`

_Referred column (Author_Last) value_

`ALEXANDER`

## Sum Numerical Values with Similar Corresponding Text Values

Adapted from a [Google Groups Post](https://groups.google.com/forum/#!topic/openrefine/1ZCbpOMuxYE)

### Create an index

If the combination "name" + "year" should be unique, the easiest way to handle duplicates 
would be to concatenate these two columns in a single one.

1. Selecting the column "name", *Add a column based on this column*
2. Name it "Index"
3. Use this GREL: `value + cells.year.value`
4. Move this column to beginning.
5. Blank it down.

You will now have a single record per each unique index.

### Compute the sum of their column "Count"

If not so already, change the Show As to Record mode.

1. Add a new column based on "Count" (make sure  that it contains numbers and not strings)
2. Use this GREL: `row.record.cells.Count.value.sum()` (note that "Count" is the column name, not a function)
3. Perform a "facet by blank" on the Index column to isolate or remove duplicates.

### Example GREL to create the Index

`value + cells.Year.value + cells.Month.value + cells.Date.value + cells.Fiscal_Year.value + cells.Addition_Withdraw.value + cells.Title_Volume.value + cells.Location.value + cells.Method.value + cells.Unit.value + cells.Acq_Type.value + cells.Vendor.value`

## Remove ending substring

_Original_

`v.9, c.2`

`Bd.4/1, c.2`

`v.1 high, c.5`

`fasc.2`

`v.3, acc.`

_GREL_
`substring(value,0,indexOf(value,value.match(/(.*)(,\sc\.\d?)/)[1]))`

_Result_

`v.9`

`Bd.4/1`

`v.1 high`

`[not transformed]`

`[not transformed]`