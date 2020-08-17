This section contains Regular Expressions for use in MarcEdit, OpenRefine, and other applications.

# MarcEdit

## Swap order of subfield

With this example, the 856 field has a $3 subfield followed by a $u subfield. The preferred order is a $u subfield followed by the $3 subfield.

1. In the **MARCEditor** window of MarcEdit, go to **Tools > Edit Fields**
   1. **Field**: `856`
   2. **Find**: `(\$3[^$]*)(\$u[^$]*)`
   3. **Replace**: `$2$1`
   4. Under **Options** check **Use Regular Expression**
2. This searches for the $3 and grabs the following text but ends before the next subfield. It then swaps the $3 with $u (again, ending before the next subfield, if any are present).

# OpenRefine

## Value Match

### String Contains Numbers

`isNotNull(value.match(/.*(\d).*/))`

### Value Starts with String

`isNotNull(value.match(/^Title from.*/))`

### String within Value

`isNotNull(value.match(/.*(Lib).*/))`

## Parse Subfields in Aleph Sequential

### Parse our particular subfield

With the examples below, a Regex pattern is tested against a column of string values so that only the strings matching the pattern are transformed.

STRING is the column being transformed into a column based on.

_Source (STRING column)_

`$$uhttp://search.ebscohost.com/login.aspx?authtype=ip,uid&profile=ehost&defaultdb=gnh$$yConnect Now$$xdb-ebsco$$zLicense limits access to current students, staff, and faculty of the University of Florida.`

_GREL_

_Note that the first Regex pattern only has the one grouping._

`if(cells.STRING.value == cells.STRING.value.match(/(\${2}u.*\${2}y.*\${2}x.*\${2}z.*)/)[0],cells.STRING.value.match(/(\${2}u.*)(\${2}y.*)(\${2}x.*)(\${2}z.*)/)[3],value)`

_Result_

`$$zLicense limits access to current students, staff, and faculty of the University of Florida.`

### Parse out consecutive subfield strings

_Source (STRING column)_

`$$uhttp://ovidsp.ovid.com/ovidweb.cgi?T=JS&NEWS=n&CSC=Y&PAGE=booktext&D=books&AN=02070851$&XPATH=/PG(0)$$zAccess restricted: Dal users only.$$zPlease use Logoff to exit.$$zUnlimited access available.`

_GREL_

`if(cells.STRING.value == cells.STRING.value.match(/(\${2}u.*\${2}z.*\${2}z.*\${2}z.*)/)[0],join(cells.STRING.value.match(/(\${2}u.*)(\${2}z.*)(\${2}z.*)(\${2}z.*)/).get(1,4),''),value)`

_Result_

`$$zAccess restricted: Dal users only.$$zPlease use Logoff to exit.$$zUnlimited access available.`