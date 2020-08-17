This section contains Regular Expressions for use in MarcEdit, OpenRefine, and other applications.

# MarcEdit

## Swap order of subfield

With this example, the 856 field has a $3 subfield followed by a $u subfield. The preferred order is a $u subfield followed by the $3 subfield.

1. In the **MARCEditor** window of MarcEdit, go to **Tools > Edit Fields**
1. 1. **Field**: `856`
1. 2. **Find**: `(\$3[^$]*)(\$u[^$]*)`
1. 3. **Replace**: `$2$1`
1. 4. Under **Options** check **Use Regular Expression**
2. This searches for the $3 and grabs the following text but ends before the next subfield. It then swaps the $3 with $u (again, ending before the next subfield, if any are present).

# OpenRefine