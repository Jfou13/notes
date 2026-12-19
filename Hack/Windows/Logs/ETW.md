# ETW - Event Tracing For Windows

```shell
logman.exe query -ets
logman.exe query "EventLog-System" -ets
logman.exe query providers
logman.exe query providers | findstr "Winlogon"
logman.exe query providers Microsoft-Windows-Winlogon
```

```powershell
PS C:\Tools\GhostPack Compiled Binaries>.\Seatbelt.exe TokenPrivileges
```

```shell
c:\Tools\SilkETW_SilkService_v8\v8\SilkETW>SilkETW.exe -t user -pn Microsoft-Windows-Kernel-Process -ot file -p C:\windows\temp\etw.json
```