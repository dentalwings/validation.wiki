a Windows system properly configured for Medit

## has UAC disabled

For the DWOS/Cares software to work properly, the UAC needs to be deactivated.
If this option is not set properly, the **import of new cases will not be possible**

### how to solve

disable UAC by

* Run the following PowerShell script in an administrator console:

`New-ItemProperty -Path HKLM:Software\Microsoft\Windows\CurrentVersion\policies\system -Name EnableLUA -PropertyType DWord -Value 0 -Force`

* Reboot the Medit PC.