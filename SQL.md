# SQL Queries  (in no particular order)

## Aleph SQL Resources

[Ex Libris Knowledge Base: SQL to locate BIB/HOL recs without items; etc.](https://knowledge.exlibrisgroup.com/Aleph/Knowledge_Articles/SQL_to_locate_BIBHOL_recs_without_items%3B_BIBs_without_ADM%3B_etc._*MASTER_RECORD*)

[Harvard: Advanced+Formulas](https://wiki.harvard.edu/confluence/display/LibraryStaffDoc/Advanced+Formulas)

## STA with institutions for particular value

`SELECT /*+ DYNAMIC_SAMPLING(2) ALL_ROWS */ DISTINCT`

`sb.al_key_links.inst,`

`sb.al_sta.bib_doc_num,`

`sb.al_sta.sta_value`

`FROM sb.al_sta`

`LEFT OUTER JOIN sb.al_key_links ON sb.al_key_links.bib_doc = sb.al_sta.bib_doc_num`

`WHERE sb.al_sta.type = 'B' AND`

`sb.al_sta.sta_value = 'USE RESTRICTED TO SUBSCRIBERS';`

## Multiple Holdings on one Bib

`SELECT /*+ DYNAMIC_SAMPLING(2) ALL_ROWS */`

`sb.al_hol_locn.bib_doc_num,`

`sb.al_hol_locn.hol_doc_num,`

`sb.al_hol_locn.sub_lib,`

`sb.al_hol_locn.coll`

`FROM sb.al_hol_locn`

`WHERE sb.al_hol_locn.inst = 'FS' AND`

`sb.al_hol_locn.bib_doc_num IN`

    `(SELECT sb.al_hol_locn.bib_doc_num`

        `FROM sb.al_hol_locn`

        `WHERE sb.al_hol_locn.inst = 'FS'`

        `GROUP BY sb.al_hol_locn.bib_doc_num HAVING COUNT(*) > 1);`

## HOL 852 with blank $b or $c

`SELECT`

`inst,`

`bib_doc_num,`

`hol_doc_num,`

`sub_lib,`

`coll`

`FROM SB.al_hol_locn`

`WHERE inst = 'FS' and (sub_lib IS NULL OR coll IS NULL);`

## Retrieve columns based on count of specific characters (i.e. a subfield delimiter)

`SELECT  /*+ DYNAMIC_SAMPLING(2) ALL_ROWS */ `

`z00r_doc_number,`

`z00r_field_code,`

`z00r_text`

`FROM SB.u01z00r_ext`

`WHERE z00r_text LIKE '%$5%' AND REGEXP_COUNT (z00r_text, '\$\$5') > 1;`

## Holdings no Items

`SELECT`

`sb.al_key_links.bib_doc BIB,`

`sb.al_key_links.hol_doc HOL,`

`sb.al_hol_locn.sub_lib SUBLIB,`

`sb.al_hol_locn.coll COLL`

`FROM sb.al_key_links`

`LEFT OUTER JOIN sb.al_items on sb.al_items.adm_doc_num =  sb.al_key_links.adm_doc`

`LEFT OUTER JOIN sb.al_hol_locn on sb.al_hol_locn.hol_doc_num =  sb.al_key_links.hol_doc`

`WHERE sb.al_key_links.inst = 'FS' AND sb.al_key_links.hol_doc IN`

`(SELECT sb.al_key_links.hol_doc`

`FROM sb.al_key_links`

`WHERE sb.al_key_links.hol_doc IS NOT NULL minus`

    `SELECT sb.al_items.hol_doc_num FROM sb.al_items);`

## Items no Holdings

`SELECT `

`bib_doc_num,`

`hol_doc_num,`

`sub_lib,`

`coll_code,`

`barcode`

`FROM sb.al_items`

`WHERE inst = 'FS' AND hol_doc_num = '000000000';`

## ADM no Item

`SELECT sb.al_key_links.adm_doc`

`FROM sb.al_key_links`

`WHERE sb.al_key_links.bib_doc IN`

`(SELECT sb.al_key_links.adm_doc FROM sb.al_key_links)`

`MINUS SELECT sb.al_items.adm_doc_num FROM sb.al_items;`

## ADM no Order

_This does not work_

`SELECT sb.al_key_links.adm_doc`

`FROM sb.al_key_links`

`WHERE sb.al_key_links.adm_doc IN`

`(SELECT sb.al_key_links.adm_doc FROM sb.al_key_links)`

`MINUS SELECT sb.al_orders.adm_doc_num FROM sb.al_orders;`

## Change the Subject

`SELECT z00r_doc_number, z00r_field_code, z00r_text`

`FROM sb.u01z00r_ext`

`WHERE z00r_field_code LIKE '6%'`

`AND substr(z00r_field_code,5,1) = '0'`

`AND z00r_text LIKE '%African American%';`

## OCLC Duplicates

### OCLC Number, BIB Number, Institution Codes

`SELECT /*+ DYNAMIC_SAMPLING(2) ALL_ROWS */ `

`sb.al_oclc.oclc_num, `

`sb.al_oclc.bib_doc_num,`

`sb.al_key_links.inst`

`FROM sb.al_oclc `

`LEFT OUTER JOIN sb.al_key_links ON sb.al_key_links.bib_doc = sb.al_oclc.bib_doc_num`

`WHERE sb.al_oclc.oclc_num in (SELECT sb.al_oclc.oclc_num `

`FROM sb.al_oclc `

`GROUP BY sb.al_oclc.oclc_num `

`HAVING count(*) > 1) `

`ORDER BY sb.al_oclc.oclc_num, sb.al_oclc.bib_doc_num;`

### Institution Codes when STA present

`SELECT /*+ DYNAMIC_SAMPLING(2) ALL_ROWS */`

`sb.al_oclc.oclc_num,`

`sb.al_oclc.bib_doc_num,`

`sb.al_sta.sta_value,`

`sb.al_key_links.inst`

`FROM sb.al_oclc`

`LEFT OUTER JOIN sb.al_key_links ON sb.al_key_links.bib_doc = sb.al_oclc.bib_doc_num`

`LEFT OUTER JOIN sb.al_sta ON sb.al_sta.bib_doc_num = sb.al_oclc.bib_doc_num`

`WHERE `

`sb.al_sta.type = 'B' AND`

`(sb.al_oclc.oclc_num in (SELECT sb.al_oclc.oclc_num`

`FROM sb.al_oclc`

`GROUP BY sb.al_oclc.oclc_num`

`HAVING count(*) > 1))`

`ORDER BY sb.al_oclc.oclc_num, sb.al_oclc.bib_doc_num;`

### Sublibraries

### Institution Code, Sublibraries, and Titles

SELECT /*+ DYNAMIC_SAMPLING(2) ALL_ROWS */` 
`
`sb.al_oclc.oclc_num, `

`sb.al_oclc.bib_doc_num,`

`sb.al_key_links.inst,`

`sb.al_hol_locn.sub_lib,`

`sb.al_titles.display_title`

`FROM sb.al_oclc`

`LEFT OUTER JOIN sb.al_key_links ON sb.al_key_links.bib_doc = sb.al_oclc.bib_doc_num`

`LEFT OUTER JOIN sb.al_hol_locn ON sb.al_key_links.bib_doc = sb.al_hol_locn.bib_doc_num`

`LEFT OUTER JOIN sb.al_titles ON sb.al_key_links.bib_doc = sb.al_titles.bib_doc_num`

`WHERE sb.al_oclc.oclc_num in (SELECT sb.al_oclc.oclc_num`

`FROM sb.al_oclc`

`GROUP BY sb.al_oclc.oclc_num `

`HAVING count(*) > 1)`

`ORDER BY sb.al_oclc.oclc_num, sb.al_oclc.bib_doc_num;`

## Field 856 

### 856 fields for institution with Sublibraries and Collections

_For FIU (Florida International University)_

`SELECT `

`SB.u01z00r_856.z00r_doc_number BIB,`

`sb.al_hol_locn.sub_lib,`

`sb.al_hol_locn.coll,`

`SB.u01z00r_856.z00r_field_code TAG,`

`SB.u01z00r_856.z00r_text FIELD`

`FROM SB.u01z00r_856`

`LEFT OUTER JOIN sb.al_hol_locn ON sb.al_hol_locn.bib_doc_num = SB.u01z00r_856.z00r_doc_number`

`WHERE sb.al_hol_locn.inst = 'FI';`

### 856 Fields that are not indicators 40, 41, or 42

`SELECT `
`sb.u01z00r_856.z00r_doc_number BIB,`

`sb.al_hol_locn.sub_lib,`

`sb.al_hol_locn.coll,`

`SUBSTR(sb.u01z00r_856.z00r_field_code,4,1) Ind1,`

`SUBSTR(sb.u01z00r_856.z00r_field_code,5,1) Ind2,`

`sb.u01z00r_856.z00r_text Field_856`

`FROM sb.u01z00r_856`

`LEFT OUTER JOIN sb.al_hol_locn ON sb.u01z00r_856.z00r_doc_number = sb.al_hol_locn.bib_doc_num`

`WHERE (`

`SUBSTR(sb.u01z00r_856.z00r_field_code,4,1) != '4' OR`

`(SUBSTR(sb.u01z00r_856.z00r_field_code,4,1) = '4' AND`

`NOT (SUBSTR(sb.u01z00r_856.z00r_field_code,5,1) = '0' OR`

`SUBSTR(sb.u01z00r_856.z00r_field_code,5,1) = '1' OR`

`SUBSTR(sb.u01z00r_856.z00r_field_code,5,1) = '2')`)

);`

## Count Tags with Subfield 5

`SELECT substr(z00r_field_code,1,3) Tag, COUNT(z00r_field_code)`

`FROM SB.u01z00r_ext`

`WHERE z00r_text LIKE "%$5%" `

`group by z00r_field_code, substr(z00r_field_code,1,3);`

## Inventories

### Holdings only

`SELECT sb.al_hol_locn.hol_doc_num HOL, sb.al_hol_locn.sub_lib SUB_LIB, sb.al_hol_locn.coll COLL`

`FROM sb.al_hol_locn`

`WHERE sb.al_hol_locn.sub_lib = 'FSULC' AND sb.al_hol_locn.coll = 'PER' AND sb.al_hol_locn.ind_1 = '1';`

### Holdings and Barcode

`SELECT sb.al_hol_locn.hol_doc_num HOL, sb.al_hol_locn.sub_lib SUB_LIB, sb.al_hol_locn.coll COLL, sb.al_items.barcode`

`FROM sb.al_hol_locn`

`LEFT OUTER JOIN sb.al_items ON sb.al_hol_locn.hol_doc_num = sb.al_items.hol_doc_num`

`WHERE sb.al_hol_locn.sub_lib = 'FSULC';`

### Holdings Limited to 852 852 $h Class Number

`SELECT SB.u60z00r_852.z00r_doc_number HOL, SB.u60z00r_852.z00r_field_code TAG, SB.u60z00r_852.z00r_text FIELD, SB.al_hol_sta.sta_value STA`

`FROM SB.u60z00r_852`

`LEFT OUTER JOIN SB.al_hol_sta ON SB.al_hol_sta.hol_doc = SB.u60z00r_852.z00r_doc_number`

`WHERE SB.u60z00r_852.z00r_text LIKE '$$aFTaSU$$bFSULC$$cPER$$h130%'`
 
    `OR SB.u60z00r_852.z00r_text LIKE '$$aFTaSU$$bFSULC$$cPER$$h370%';`

### Holdings and Barcode Limited to Item Call Number Base

`SELECT sb.al_hol_locn.hol_doc_num HOL, sb.al_hol_locn.sub_lib SUB_LIB, sb.al_hol_locn.coll COLL, sb.al_call_number.cn_display CALL_NUM`

`FROM sb.al_hol_locn`

`LEFT OUTER JOIN sb.al_call_number ON sb.al_hol_locn.hol_doc_num = sb.al_call_number.hol_doc_num`

`WHERE sb.al_hol_locn.inst = 'FS' AND (sb.al_call_number.cn_stem = '130' OR sb.al_call_number.cn_stem = '370')`

`ORDER BY sb.al_call_number.cn_display;`

## Parse TEXT into "Starts With" Subfields

`SELECT sb.U01Z00R_856.Z00R_DOC_NUMBER, sb.U01Z00R_856.Z00R_FIELD_CODE,`

`CASE WHEN sb.U01Z00R_856.Z00R_TEXT LIKE '$$u%' THEN sb.U01Z00R_856.Z00R_TEXT`

   `END as SUBFIELD_U,`

`CASE WHEN sb.U01Z00R_856.Z00R_TEXT LIKE '$$x%' THEN sb.U01Z00R_856.Z00R_TEXT`

   `END as SUBFIELD_X,`

   `CASE WHEN sb.U01Z00R_856.Z00R_TEXT LIKE '$$y%' THEN sb.U01Z00R_856.Z00R_TEXT`

   `END as SUBFIELD_Y,`

   `CASE WHEN sb.U01Z00R_856.Z00R_TEXT LIKE '$$z%' THEN sb.U01Z00R_856.Z00R_TEXT`

   `END as SUBFIELD_X,`

   `CASE WHEN sb.U01Z00R_856.Z00R_TEXT LIKE '$$3%' THEN sb.U01Z00R_856.Z00R_TEXT`

   `END as SUBFIELD_3,`

   `CASE WHEN sb.U01Z00R_856.Z00R_TEXT LIKE '$$5%' THEN sb.U01Z00R_856.Z00R_TEXT`

   `END as SUBFIELD_5`

`FROM sb.U01Z00R_856`

`WHERE sb.U01Z00R_856.Z00R_FIELD_CODE = '85641';`

## Items No HOL

`select barcode, bib_doc_num,coll_code, SUB_LIB`

`from sb.al_items`

`where HOL_DOC_NUM = '0'`

`and inst = 'FS';`

## Leader Errors

### Next to the last character

`select /* dynamic_sampling(3) */ z00r_doc_number, z00r_text from sb.u01z00r_ext`

`where `

`(z00r_field_code = 'LDR' and `

`substr(z00r_text,23,1) <> '0');`

### Last character

`select /* dynamic_sampling(3) */ z00r_doc_number, z00r_text from sb.u01z00r_ext`

`where `

`(z00r_field_code = 'LDR' and `

`substr(z00r_text,24,1) <> '0');`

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

## Count bibs from select sublibraries and collections

... with at least one holdings that isn't suppressed and the item status is Regular Loan and the item processing status is not in process.

This example was used for a title count of circulating print books with the format amused based on the sublibrary/collection. Another layer for Type = BK could be added.

`SELECT COUNT(DISTINCT sb.al_items.BIB_DOC_NUM)`

`FROM sb.al_items`

`JOIN sb.al_hol_sta`

`ON sb.al_items.HOL_DOC_NUM = sb.al_hol_sta.HOL_DOC`

`WHERE sb.al_items.SUB_LIB = 'FSULC'`

`AND sb.al_items.COLL_CODE = 'GEN'`

`AND sb.al_items.ITEM_STAT = '01'`

`AND sb.al_items.ITEM_STATS is null`

`AND sb.al_hol_sta.STA_VALUE is null`

`AND sb.al_bib_fmt.BIB_FMT = 'BK';`


## 500 fields with particular Marc Organizational Codes

`SELECT z00r_sequence, z00r_doc_number, z00r_field_code,z00r_text`
    
`/* count(z00r_text)*/`

`FROM sb.u01z00r_ext`

`WHERE z00r_text LIKE '%FTaSU%' AND z00r_field_code = '500';`

## Conditional for values in one column found within another column. 

Note that `WHERE COLL_CODE LIKE '%'||Collections||'%'` returns null.

_Data Example:_

BIB_DOC_NUM | COLL_CODE | Collections
| --- |---| ---|
36832786 | GEN | GEN,GRA,JUV,MCS,OVER,POP,PROG,SCOM,SUB,SUBO
36832786 | NAP | GEN,GRA,JUV,MCS,OVER,POP,PROG,SCOM,SUB,SUBO

_Query:_

`SELECT BIB_DOC_NUM,COLL_CODE, Collections`

`FROM data_report`

`WHERE Collections LIKE '%'||COLL_CODE||'%';`

_Result:_

BIB_DOC_NUM | COLL_CODE | Collections
| --- |---| ---|
36832786 | GEN | GEN,GRA,JUV,MCS,OVER,POP,PROG,SCOM,SUB,SUBO


This version returns a bib count per library type when the conditions are true.

_Query:_

`SELECT Library_Type, Count(BIB_DOC_NUM)`

`FROM data_report`

`WHERE `

`Collections LIKE '%'||COLL_CODE||'%' AND `

`Statuses LIKE '%'||ITEM_STAT||'%'`

`GROUP BY Library_Type;`

_Result:_

Library_Type | Count(BIB_DOC_NUM)
| --- |---|
Law | 44056 |
Main | 792266 |
Medical | 113 |
Music | 17056 |

## Match fields based on tag, patterns in the field's text

This query retrieved a list of bib numbers where the record had a faculty publication note.

`SELECT /* dynamic_sampling(3) */ z00r_doc_number, z00r_text `

`FROM sb.u01z00r_ext`

`WHERE z00r_field_code = '590' AND z00r_text LIKE '%$FTaSU' AND lower(z00r_text) LIKE '%faculty publication%';`

## Check if Holdings, Items, and Orders Remain on Obsolete Sublibrary Codes

`SELECT sb.al_hol_locn.bib_doc_num, sb.al_hol_locn.hol_doc_num, sb.al_hol_locn.sub_lib, sb.al_hol_locn.coll, sb.al_hol_locn.coll, sb.al_hol_sta.sta_value, sb.al_items.barcode, sb.al_items.ips, sb.al_orders.ord_stat`

`FROM sb.al_hol_locn`

`LEFT OUTER JOIN sb.al_hol_sta`

    `ON sb.al_hol_sta.hol_doc = sb.al_hol_locn.hol_doc_num`

`LEFT OUTER JOIN sb.al_items`

   `ON sb.al_items.hol_doc_num = sb.al_hol_locn.hol_doc_num`

`LEFT OUTER JOIN sb.al_orders`

   `ON sb.al_orders.adm_doc_num = sb.al_items.adm_doc_num`

`WHERE sb.al_hol_locn.sub_lib = 'FSINF';`

## Bib number and location based on fixed field value

`SELECT /*+ DYNAMIC_SAMPLING(2) ALL_ROWS */ `

`sb.al_hol_locn.sub_lib SUBLIB,`

`sb.al_hol_locn.coll COLL,`

`sb.u01z00r_ext.z00r_doc_number||'UXU01' UXU01`

`FROM sb.u01z00r_ext`

`JOIN sb.al_hol_locn ON sb.al_hol_locn.bib_doc_num = sb.u01z00r_ext.z00r_doc_number`

`WHERE sb.al_hol_locn.inst = 'FS' `

`AND (SUBSTR(sb.u01z00r_ext.z00r_field_code,1,3) = '008' `

            `AND (substr(sb.u01z00r_ext.z00r_text,23,1) = 'o' `

                `OR substr(sb.u01z00r_ext.z00r_text,23,1) = 's'))`

`ORDER BY sb.al_hol_locn.sub_lib, sb.al_hol_locn.coll;`

# From Mark Lopez's Archive

## Item Status Total Loan Counts FY

`/* `

`Date format: DD-MON-YY`

`FSULC = FST15`

`FSUSC = FDS15`

`FSURV = FSS15`

`FSUDR = FDR15`

`FSUEN = FEN15`

`*/`

`SELECT sb.al_item_stat.DESCP, COUNT(*)`

`FROM sb.al_circ_events`

`INNER JOIN sb.al_item_stat`

`ON sb.al_item_stat.ITEM_STAT = sb.al_circ_events.ITEM_STAT`

`WHERE sb.al_item_stat.GRPID = 'FST15'`

`AND sb.al_circ_events.sub_lib = 'FSULC'`

`AND sb.al_circ_events.event_type`

`LIKE '5%'`

`AND sb.al_circ_events.event_date_time >= '01-JUL-17'`

`AND sb.al_circ_events.event_date_time < '01-JUL-18'`

`GROUP BY sb.al_item_stat.DESCP;`
