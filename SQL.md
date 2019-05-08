# SQL Queries  (in no particular order)

## Items No HOL

`select barcode, bib_doc_num,coll_code, SUB_LIB`
`from sb.al_items`
`where HOL_DOC_NUM = '0'`
`and inst = 'FS';`

## Leader Errors

`select /* dynamic_sampling(3) */ z00r_doc_number, z00r_text from sb.u01z00r_ext`
`where `
`(z00r_field_code = 'LDR' and `
`substr(z00r_text,23,1) <> '0');` -- for next to the last character

`select /* dynamic_sampling(3) */ z00r_doc_number, z00r_text from sb.u01z00r_ext`
`where `
`(z00r_field_code = 'LDR' and `
`substr(z00r_text,24,1) <> '0');` -- for last character

## List 856  subfield codes 

`SELECT`
    `z00r_doc_number,substr(trim('$' from REGEXP_SUBSTR(z00r_text,'\$\[^\$]+')),2) CODE,z00r_field_code,z00r_text`
`FROM`
    `sb.u01z00r_856 `
`order by CODE;`

## Get Sublibraries and Collections for all SUS Libraries

`SELECT`
    `inst3,`
    `sublib_ou_code,`
    `sublib_ou_desc,`
    `coll_code,`
    `coll_desc,`
    `group_id`
`FROM`
    `sb.al_sublib_ou_coll`
`WHERE`
`typ = 1;`
