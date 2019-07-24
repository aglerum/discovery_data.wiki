# Miscellaneous OSX Terminal Commands

## Copy files from one folder into another. 

This is useful for parsing ProQuest ETD zipped folders. 

1. Select all source folders
2. Right click then press the option key
3. Copy items as pathnames
4. Paste into a text editor then edit to create the command strings 

_Source folder:_ `etdadmin_upload_371873/`

_Any file with this extension:_ `*.pdf` 

_Destination folder:_ `PDF`

`ditto etdadmin_upload_371873/*.pdf PDF`