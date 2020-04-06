a Windows system properly configured for Medit

## has no WSUS configured

We do not set up WSUS for Medit systems

### cause the following problems

If present, the WSUS configuration will prevent the installation of some Windows components required for DWOS/Cares to work.

### how to solve

remove WSUS configuration

* Run the following PowerShell script in an administrator console:

`Remove-ItemProperty -Path "HKLM:\SOFTWARE\Policies\Microsoft\Windows" -Name "WindowsUpdate"`

* Reboot the Medit PC.