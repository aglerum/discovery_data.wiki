# GREL Snippets for Open Refine

See the OpenRefine wiki for an overview of [General Refine Expression Language](https://github.com/OpenRefine/OpenRefine/wiki/General-Refine-Expression-Language)

## Cross Reference Two Open Refine Projects

See the OpenRefine wiki for an overview of [Other GREL Functions](https://github.com/OpenRefine/OpenRefine/wiki/GREL-Other-Functions)

Null values can cause the expression to fail. Wrapping the cell.cross in an if() statement on non blank value resolves this.

`if(isNonBlank(value), cell.cross("PROJECT-2", "MATCH-POINT")[0].cells["RETURN-COLUMN"].value,'')`

See this webpage on [Merging Datasets with Common Columns](https://blog.ouseful.info/2011/05/06/merging-datesets-with-common-columns-in-google-refine/)