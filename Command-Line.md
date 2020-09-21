# OSX Terminal Commands

## Merge files

Change directory to the path of the files to be combined.

If all of the files in the directory of the same type are to be concatenated:

`cat *.csv > newfile.csv`

If select files in the directory are to be concatenated:

`cat file1.csv file2.csv > newfile.csv`

## Copy files from one folder into another. 

This is useful for parsing ProQuest ETD zipped folders. 

1. Select all source folders
2. Right click then press the option key
3. Copy items as pathnames
4. Paste into a text editor then edit to create the command strings

_Generic Pattern_

`cp source destination`

_Example _

_Source folder:_ `etdadmin_upload_371873/`

_Any file with this extension:_ `*.pdf` 

_Destination folder:_ `PDF`

`ditto etdadmin_upload_371873/*.pdf PDF`

# Create TAR files

Compress a file

`tar -cvzf usedit2db.tar.gz /Users/Annie/Sites/devdesktop/usedit2_bkup_20190909_1953.sql` 

Compress a directory

`tar -cvzf usedit2.tar.gz /Users/Annie/Sites/devdesktop/usedit2`


# Windows Terminal Commands

Change directory to the path of the files to be combined.

## Merge files

`copy *.csv newfile.csv`