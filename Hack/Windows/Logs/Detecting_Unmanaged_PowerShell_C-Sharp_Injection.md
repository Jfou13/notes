# Detecting Unmanaged PowerShell/C-Sharp Injection

## system informer (ancien Process Hacker)

https://systeminformer.io/

sysmon event 7 

```powershell
 powershell -ep bypass

 Import-Module .\Invoke-PSInject.ps1

 Invoke-PSInject -ProcId [Process ID of spoolsv.exe] -PoshCode "V3JpdGUtSG9zdCAiSGVsbG8sIEd1cnU5OSEi"
```