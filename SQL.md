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

`inst3, sublib_ou_code, sublib_ou_desc, coll_code, coll_desc, group_id`

`FROM`

`sb.al_sublib_ou_coll`

`WHERE`

`typ = 1;`

## Count barcodes from select sublibraries and collections

**Need to: Account for suppressed holdings**

`SELECT count(barcode) FROM sb.al_items WHERE inst3 = 'FSU' `

`AND ((sub_lib = 'FSINF' AND (coll_code = 'BIOG' OR coll_code = 'BIOGO' OR coll_code = 'EASY' OR coll_code = 'EASYO' OR coll_code = 'JUV' OR coll_code = 'JUVO' OR coll_code = 'PROF' OR coll_code = 'PROFO'))`

`OR (sub_lib = 'FSRS1' AND (coll_code = 'GEN' OR coll_code = 'PECHA' OR coll_code = 'TIBO' OR coll_code = 'OVER'))`

`OR (sub_lib = 'FSRS2' AND (coll_code = 'GEN' OR coll_code = 'TIBO' OR coll_code = 'MEDRS'))`

`OR sub_lib = 'FSRS3' AND coll_code = 'GEN'`

`OR sub_lib = 'FSRS4' AND coll_code = 'GEN'`

`OR sub_lib = 'FSUEN' AND coll_code = 'GEN'`

`OR (sub_lib = 'FSULC' AND (coll_code = 'GEN' OR coll_code = 'GRA' OR coll_code = 'JUV' OR coll_code = 'MCS' OR coll_code = 'OVER' OR coll_code = 'POP' OR coll_code = 'PROG' OR coll_code = 'SCOM' OR coll_code = 'SUB' OR coll_code = 'SUBO'))`

`OR (sub_lib = 'FSUPL' AND (coll_code = 'GEN' OR coll_code = 'GENO'))`

`OR (sub_lib = 'FSUSC' AND (coll_code = 'DIR' OR coll_code = 'GEN' OR coll_code = 'JUV' OR coll_code = 'OVER' OR coll_code = 'SCI' OR coll_code = 'SCID' OR coll_code = 'SCIO')))`

`AND item_stat = '01';`

## 500 fields with particular Marc Organizational Codes

`SELECT z00r_sequence, z00r_doc_number, z00r_field_code,z00r_text`
    
`/* count(z00r_text)*/`

`FROM sb.u01z00r_ext`

`WHERE z00r_text LIKE '%FTaSU%' AND z00r_field_code = '500';`