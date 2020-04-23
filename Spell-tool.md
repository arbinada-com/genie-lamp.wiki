GenieLamp package provide command line tool `GenieLamp.Spell.exe` to start models processing.

Usage

    GenieLamp.Spell[.exe] <options> 

where options are

Option | Required? | Description
-------|-----------|-------------
-i | yes | Input file of GL project
-wl<N> | no | Level of output warning messages. "0" to shows all, "2" to show only most important messages. Default is "1"

## Example usage in batch

On Windows 

    @echo off
    GenieLamp.Spell.exe -i "%~dp0.\Inventory.GLProject.xml" -wl 2
    if errorlevel 1 goto errors_occurred
    goto all_done
    
    :errors_occurred
    echo Generation FAILED
    if not "%1"=="/nopause" pause
    exit /b 1
    
    :all_done
    echo Generated OK
    exit /b 0

