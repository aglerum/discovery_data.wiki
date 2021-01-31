# Customized Facets

### Contains Numbers (anywhere in the string)

`isNotNull(value.match(/.*(\d).*/))`

### Contains Non-numeric Characters

`isNull(value.match(/(\d*)/))`

### Contains Letters (anywhere in the string)

`isNotNull(value.match(/.*([A-Za-z]).*/))`

### Contains Punctuation (anywhere in the string)

`isNotNull(value.match(/.?\p{Punct}.?/))`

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

### String contains delimiter(s) and only that delimiter(s)

If checking for $$u

`split('$$u').length() == split('$$').length()`

### Facet by Facet Count

Facet the value on "value" for column "last_name".

`facetCount(value, "value", "last_name")`

### Parse specific substrings using split() based on a beginning and ending delimiting strings

_Original string_

`LDR pos. 06 = a,e AND LDR pos. 7 = i,s AND 008 pos. 06 != d AND 008 pos. 21 = n AND 008 pos. 23 != a,b,c,o,f,q,s`

_GREL for first substring_

value.split("AND")[0].substring(0,value.indexOf('='))

_Result for first substring_

'LDR pos. 06'

_GREL for second substring_

value.split("AND")[1].substring(0,value.indexOf('='))

_Result for second substring_

'LDR pos. 7'

_GREL for third substring_

value.split("AND")[2].substring(0,value.indexOf('='))

_Result for third substring_

'008 pos. 06'

_GREL for fourth substring_

value.split("AND")[3].substring(0,value.indexOf('='))

_Result for fourth substring_

'008 pos. 23'
