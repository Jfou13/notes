# ETW - Event Tracing For Windows

```shell
logman.exe query -ets
logman.exe query "EventLog-System" -ets
logman.exe query providers
logman.exe query providers | findstr "Winlogon"
logman.exe query providers Microsoft-Windows-Winlogon
```