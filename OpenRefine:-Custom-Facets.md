# Customized Facets

### Contains Numbers (anywhere in the string)

`isNotNull(value.match(/.*(\d).*/))`

### Contains Characters other than Numbers

`isNull(value.match(/(\d*)/)[0])`

### Contains Letters (anywhere in the string)

`isNotNull(value.match(/.*([A-Za-z]).*/))`

### Contains Punctuation (anywhere in the string)

'isNotNull(value.match(/.?\p{Punct}.?/))'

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
