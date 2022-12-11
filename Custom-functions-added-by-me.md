
# CONFIGS:

## configFileWriteLine(FilePath, Line, Data):
Completely overwrites all data on the chosen **Line**

FilePath: path from the directory to a file, ex.
"Configs\\DebuggingLibrary\\MainConfig.ini" or "CarBoostSystem.ini"  
Line: line to be overwritten in config **FilePath**, can be fetched **Manually** or via **configFileFindLineFromText**.  
Data: new text to be put on **Line**  

### Returns: nothing


  
  
  
  
  
## configFileFindLineFromText(FilePath, Text):  
FilePath: path from the directory to a file, ex.  
"Configs\\DebuggingLibrary\\MainConfig.ini" or "CarBoostSystem.ini"  
Text: text to search for in file, searches ALL text even comments, to ignore comments and only search for values do "valuename=", ex.  
  
### All/Global search:
"CatAttachmentPoint"  
"FlightForce"  

### Specific search:
"LicenseText="  
"CowThrottle="  
  
### Returns: **nil** if line wasn't found, **OR** returns **LAST** line text was located on (important for global searches, there is a reasion specific searches exist)
