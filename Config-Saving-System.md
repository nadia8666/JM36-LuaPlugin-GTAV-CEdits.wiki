# Configuration Saving:

All references to "FilePath" are by default this: Function specific ones are marked with *
FilePath: path from the directory to a file, ex.
"Configs\\DebuggingLibrary\\MainConfig.ini" or "CarBoostSystem.ini"    
<br/><br/><br/><br/>

## configFileRead(FilePath)
### Returns: A table containing every value inside of the .ini configuration file, the **Index** is the value name, with the **Value** ### ## # being... the value

<br/><br/><br/><br/>

## configFileWrite(FilePath : string, Data : table)
Writes all Data to a specified FilePath .ini config file
Data is the table recieved from `configFileRead` OR a custom table
Modifying data read from `configFileRead` is quite simple, ex.  
```lua
-- functions (not strictly required, just ease of access since its hard to remember the function names imo)
local configuration = {
    Read = configFileRead,
    Write = configFileWrite,
    WriteLine = configFileWriteLine,
    GetLine = configFileFindLineFromText,
}
local configName = "BakingSheet.ini"
    
-- initial thread
JM36.AddThread(function()
    -- get old config
    local newConfig = configuration.Read(configName)

    -- change stuff about it
    newConfig.appleType = "green" -- old red/yellow
    newConfig.useFlour = true -- old false
    
    -- save data
    configuration.Write(configName, newConfig)
    -- saved
end)
```


<br/><br/><br/><br/>

## configFileWriteLine(FilePath : string, Line : number, Data : string):
Completely overwrites all data on the chosen **Line**


Line: line to be overwritten in config **FilePath**, can be fetched **Manually** or via **configFileFindLineFromText**.  
Data: new text to be put on **Line**  
Example:  
```lua
-- initial thread
JM36.AddThread(function()
    local filetoread = "testconf.ini"
    -- Example using manual line finding
    configFileWriteLine(filetoread, 5, "counter=1")

    -- Example using configFileFindLineFromText
    local counterline = configFileFindLineFromText(filetoread, "counter=", "f")

    -- using assert to print an error if counterline wasnt found in file
    assert(counterline, "Unable to find line from config file")

    if counterline then 
        configFileWriteLine(filetoread, counterline, "counter=1")
    end
end)
```


### Returns: nil

<br/><br/><br/><br/>
  
## configFileFindLineFromText(FilePath : string, Text : string, Mode : string "f" | "l" | nil):  
FilePath: path from the directory to a file, ex.  
"Configs\\DebuggingLibrary\\MainConfig.ini" or "CarBoostSystem.ini"  
Text: text to search for in file, searches ALL text even comments, to ignore comments and only search for values do "valuename=", ex.  
Mode: whether you want the function to return the **FIRST** "f" instance of **Text** or the **LAST** "l" instance of **Text** (Default/Nil = "l")  

### Global search: (comments, labels, and values)
"CatAttachmentPoint"  
"FlightForce"  

### Specific search: (only values)
"LicenseText="  
"CowThrottle="  
  
### Returns : **nil OR number**
