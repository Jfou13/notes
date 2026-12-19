# Évaluation

## sysmon
On commence par activer le sysmon

sysmonconfig-export.xml
```
	<RuleGroup name="" groupRelation="or">
		<ImageLoad onmatch="exclude">
			<!--NOTE: Using "include" with no rules means nothing in this section will be logged-->
		</ImageLoad>
	</RuleGroup>
```

```shell
sysmon.exe -c sysmonconfig-export.xml
```

## questions

### By examining the logs located in the "C:\Logs\DLLHijack" directory, determine the process responsible for executing a DLL hijacking attack. Enter the process name as your answer. Answer format: _.exe

```powershell
PS C:\Tools\chainsaw\EVTX-ATTACK-SAMPLES\Lateral Movement> Get-ChildItem C:\Logs\DLLHijack\*.evtx | % { Get-WinEvent -FilterHashtable @{Path=$_.FullName; Id=7} } | ? { $_.Message -match 'Signed: false' } | Select-Object TimeCreated, Message

TimeCreated          Message
-----------          -------
4/27/2022 6:39:30 PM Image loaded:...
4/27/2022 6:39:11 PM Image loaded:...
```

```powershell
PS C:\Logs\DLLHijack> Get-ChildItem C:\Logs\DLLHijack\*.evtx | % { Get-WinEvent -FilterHashtable @{Path=$_.FullName; Id=7} } | ? { $_.Message -match 'Signed: false' } | Select-Object -Property *


Message              : Image loaded:
                       RuleName: -
                       UtcTime: 2022-04-28 01:39:30.984
                       ProcessGuid: {67e39d39-f052-6269-a001-000000000300}
                       ProcessId: 7876
                       Image: C:\Windows\System32\rundll32.exe
                       ImageLoaded: C:\ProgramData\DismCore.dll
                       FileVersion: 0.0.0.0
                       Description: FILEDESCRIPTIONGOESHERE
                       Product: PRODUCTNAMEGOESHERE
                       Company: -
                       OriginalFileName: ORIGINALFILENAMEGOESHERE
                       Hashes: SHA1=524945EE2CC863CDB57C7CCCD89607B9CD6E0524,MD5=9B5056E10FCF5959F70637553E5C1577,SHA25
                       6=6AB9D94E6888FB808E7FBBE93F8F60A0D7A021D6080923A1D8596C3C8CD6B7F7,IMPHASH=5393B78894398013B4127
                       419F1A93894
                       Signed: false
                       Signature: -
                       SignatureStatus: Unavailable
                       User: DESKTOP-R4PEEIF\waldo
Id                   : 7
Version              : 3
Qualifiers           :
Level                : 4
Task                 : 7
Opcode               : 0
Keywords             : -9223372036854775808
RecordId             : 1431293
ProviderName         : Microsoft-Windows-Sysmon
ProviderId           : 5770385f-c22a-43e0-bf4c-06f5698ffbd9
LogName              : Microsoft-Windows-Sysmon/Operational
ProcessId            : 2940
ThreadId             : 3748
MachineName          : DESKTOP-R4PEEIF
UserId               : S-1-5-18
TimeCreated          : 4/27/2022 6:39:30 PM
ActivityId           :
RelatedActivityId    :
ContainerLog         : c:\logs\dllhijack\dllhijack.evtx
MatchedQueryIds      : {}
Bookmark             : System.Diagnostics.Eventing.Reader.EventBookmark
LevelDisplayName     : Information
OpcodeDisplayName    : Info
TaskDisplayName      : Image loaded (rule: ImageLoad)
KeywordsDisplayNames : {}
Properties           : {System.Diagnostics.Eventing.Reader.EventProperty,
                       System.Diagnostics.Eventing.Reader.EventProperty,
                       System.Diagnostics.Eventing.Reader.EventProperty,
                       System.Diagnostics.Eventing.Reader.EventProperty...}

Message              : Image loaded:
                       RuleName: -
                       UtcTime: 2022-04-28 01:39:11.859
                       ProcessGuid: {67e39d39-f03f-6269-9b01-000000000300}
                       ProcessId: 6868
                       Image: C:\ProgramData\Dism.exe
                       ImageLoaded: C:\ProgramData\DismCore.dll
                       FileVersion: 0.0.0.0
                       Description: FILEDESCRIPTIONGOESHERE
                       Product: PRODUCTNAMEGOESHERE
                       Company: -
                       OriginalFileName: ORIGINALFILENAMEGOESHERE
                       Hashes: SHA1=524945EE2CC863CDB57C7CCCD89607B9CD6E0524,MD5=9B5056E10FCF5959F70637553E5C1577,SHA25
                       6=6AB9D94E6888FB808E7FBBE93F8F60A0D7A021D6080923A1D8596C3C8CD6B7F7,IMPHASH=5393B78894398013B4127
                       419F1A93894
                       Signed: false
                       Signature: -
                       SignatureStatus: Unavailable
                       User: DESKTOP-R4PEEIF\waldo
Id                   : 7
Version              : 3
Qualifiers           :
Level                : 4
Task                 : 7
Opcode               : 0
Keywords             : -9223372036854775808
RecordId             : 1430691
ProviderName         : Microsoft-Windows-Sysmon
ProviderId           : 5770385f-c22a-43e0-bf4c-06f5698ffbd9
LogName              : Microsoft-Windows-Sysmon/Operational
ProcessId            : 2940
ThreadId             : 3748
MachineName          : DESKTOP-R4PEEIF
UserId               : S-1-5-18
TimeCreated          : 4/27/2022 6:39:11 PM
ActivityId           :
RelatedActivityId    :
ContainerLog         : c:\logs\dllhijack\dllhijack.evtx
MatchedQueryIds      : {}
Bookmark             : System.Diagnostics.Eventing.Reader.EventBookmark
LevelDisplayName     : Information
OpcodeDisplayName    : Info
TaskDisplayName      : Image loaded (rule: ImageLoad)
KeywordsDisplayNames : {}
Properties           : {System.Diagnostics.Eventing.Reader.EventProperty,
                       System.Diagnostics.Eventing.Reader.EventProperty,
                       System.Diagnostics.Eventing.Reader.EventProperty,
                       System.Diagnostics.Eventing.Reader.EventProperty...}

```
Dism.exe


### By examining the logs located in the "C:\Logs\PowershellExec" directory, determine the process that executed unmanaged PowerShell code. Enter the process name as your answer. Answer format: _.exe
```powershell
PS C:\Logs\DLLHijack> Get-WinEvent -Path "C:\Logs\PowershellExec\*.evtx" | Where-Object { $_.Id -eq 7 -and $_.Message -match "(clrjit|clr)\.dll" } | Format-List TimeCreated, Id, Message


TimeCreated : 4/27/2022 6:59:42 PM
Id          : 7
Message     : Image loaded:
              RuleName: -
              UtcTime: 2022-04-28 01:59:42.249
              ProcessGuid: {67e39d39-f4cc-6269-3203-000000000300}
              ProcessId: 3776
              Image: C:\Program Files\WindowsApps\Microsoft.WindowsCalculator_10.1906.55.0_x64__8wekyb3d8bbwe\Calculator.exe
              ImageLoaded: C:\Windows\Microsoft.NET\Framework64\v4.0.30319\clrjit.dll
              FileVersion: 4.8.4470.0 built by: NET48REL1LAST_C
              Description: Microsoft .NET Runtime Just-In-Time Compiler
              Product: Microsoft® .NET Framework
              Company: Microsoft Corporation
              OriginalFileName: clrjit.dll
              Hashes: SHA1=078C7D64CF4D522E39CE9C1B3BC0333689DF3F40,MD5=61FDA7DD133D894630C2902900538647,SHA256=D8BB3F91EE89E3E4D6A418E7266DBCA1A354343226942C1E0A2E108F44DBCE5E,IMPHASH=9F2B44B648DE13A18C1ABC07250B85C2
              Signed: true
              Signature: Microsoft Corporation
              SignatureStatus: Valid
              User: DESKTOP-R4PEEIF\waldo

TimeCreated : 4/27/2022 6:59:42 PM
Id          : 7
Message     : Image loaded:
              RuleName: -
              UtcTime: 2022-04-28 01:59:42.194
              ProcessGuid: {67e39d39-f4cc-6269-3203-000000000300}
              ProcessId: 3776
              Image: C:\Program Files\WindowsApps\Microsoft.WindowsCalculator_10.1906.55.0_x64__8wekyb3d8bbwe\Calculator.exe
              ImageLoaded: C:\Windows\Microsoft.NET\Framework64\v4.0.30319\clr.dll
              FileVersion: 4.8.4470.0 built by: NET48REL1LAST_C
              Description: Microsoft .NET Runtime Common Language Runtime - WorkStation
              Product: Microsoft® .NET Framework
              Company: Microsoft Corporation
              OriginalFileName: clr.dll
              Hashes: SHA1=C5A99CE7425E1A2245A4C0FAC6FFD725508A6897,MD5=3C242B76E36DAB6C0B1E300AE7BC3D2E,SHA256=99ED3CC3A8CA5938783C0CAA052AC72A104FB6C7777A56D3AD7D6BBA32D52969,IMPHASH=6851068577998FF473E5933122867348
              Signed: true
              Signature: Microsoft Corporation
              SignatureStatus: Valid
              User: DESKTOP-R4PEEIF\waldo
```


### By examining the logs located in the "C:\Logs\PowershellExec" directory, determine the process that injected into the process that executed unmanaged PowerShell code. Enter the process name as your answer. Answer format: _.exe
```powershell
PS C:\Logs\DLLHijack> Get-WinEvent -Path 'C:\Logs\PowershellExec\*' | Where-Object { $_.Id -eq 8 -and $_.Message -match "Calculator\.exe" } | Select-Object TimeCreated, Id, Message

TimeCreated          Id Message
-----------          -- -------
4/27/2022 7:00:13 PM  8 CreateRemoteThread detected:...
4/27/2022 6:59:42 PM  8 CreateRemoteThread detected:...
PS C:\Logs\DLLHijack> Get-WinEvent -Path 'C:\Logs\PowershellExec\*' | Where-Object { $_.Id -eq 8 -and $_.Message -match "Calculator\.exe" } | Select-Object -Property *


Message              : CreateRemoteThread detected:
                       RuleName: -
                       UtcTime: 2022-04-28 02:00:13.593
                       SourceProcessGuid: {67e39d39-f0f6-6269-b601-000000000300}
                       SourceProcessId: 8364
                       SourceImage: C:\Windows\System32\rundll32.exe
                       TargetProcessGuid: {67e39d39-f4cc-6269-3203-000000000300}
                       TargetProcessId: 3776
                       TargetImage: C:\Program Files\WindowsApps\Microsoft.WindowsCalculator_10.1906.55.0_x64__8wekyb3d8bbwe\Calculator.exe
                       NewThreadId: 4816
                       StartAddress: 0x00000253B2180000
                       StartModule: -
                       StartFunction: -
                       SourceUser: DESKTOP-R4PEEIF\waldo
                       TargetUser: DESKTOP-R4PEEIF\waldo
Id                   : 8
Version              : 2
Qualifiers           :
Level                : 4
Task                 : 8
Opcode               : 0
Keywords             : -9223372036854775808
RecordId             : 1510646
ProviderName         : Microsoft-Windows-Sysmon
ProviderId           : 5770385f-c22a-43e0-bf4c-06f5698ffbd9
LogName              : Microsoft-Windows-Sysmon/Operational
ProcessId            : 2940
ThreadId             : 3748
MachineName          : DESKTOP-R4PEEIF
UserId               : S-1-5-18
TimeCreated          : 4/27/2022 7:00:13 PM
ActivityId           :
RelatedActivityId    :
ContainerLog         : c:\logs\powershellexec\powershellexec.evtx
MatchedQueryIds      : {}
Bookmark             : System.Diagnostics.Eventing.Reader.EventBookmark
LevelDisplayName     : Information
OpcodeDisplayName    : Info
TaskDisplayName      : CreateRemoteThread detected (rule: CreateRemoteThread)
KeywordsDisplayNames : {}
Properties           : {System.Diagnostics.Eventing.Reader.EventProperty, System.Diagnostics.Eventing.Reader.EventProperty, System.Diagnostics.Eventing.Reader.EventProperty, System.Diagnostics.Eventing.Reader.EventProperty...}
```

### By examining the logs located in the "C:\Logs\Dump" directory, determine the process that performed an LSASS dump. Enter the process name as your answer. Answer format: _.exe
```powershell
PS C:\Logs\DLLHijack> Get-WinEvent -Path C:\Logs\Dump\* -FilterXPath "*[System[EventID=10] and EventData[Data[@Name='TargetImage']='C:\Windows\system32\lsass.exe']]" | Where-Object { $_.Properties[5].Value -notmatch 'svchost|MicrosoftEdgeUpdate.exe' } | Select-Object -Property *


Message              : Process accessed:
                       RuleName: -
                       UtcTime: 2022-04-28 02:08:56.843
                       SourceProcessGUID: {67e39d39-f72f-6269-6203-000000000300}
                       SourceProcessId: 5560
                       SourceThreadId: 3936
                       SourceImage: C:\Users\waldo\Downloads\processhacker-3.0.4801-bin\64bit\ProcessHacker.exe
                       TargetProcessGUID: {67e39d39-f738-6269-6303-000000000300}
                       TargetProcessId: 6076
                       TargetImage: C:\Windows\system32\lsass.exe
                       GrantedAccess: 0x1400
                       CallTrace: C:\Windows\SYSTEM32\ntdll.dll+9d234|C:\Users\waldo\Downloads\processhacker-3.0.4801-bin\64bit\ProcessHacker.exe+9373b|C:\Users\waldo\Downloads\processhacker-3.0.4801-bin\64bit\ProcessHacker.exe+95a1b|C:\Use
                       rs\waldo\Downloads\processhacker-3.0.4801-bin\64bit\ProcessHacker.exe+175751|C:\Users\waldo\Downloads\processhacker-3.0.4801-bin\64bit\ProcessHacker.exe+10952b|C:\Windows\System32\KERNEL32.DLL+17034|C:\Windows\SYSTEM3
                       2\ntdll.dll+52651
                       SourceUser: DESKTOP-R4PEEIF\waldo
                       TargetUser: NT AUTHORITY\SYSTEM
Id                   : 10
Version              : 3
Qualifiers           :
Level                : 4
Task                 : 10
Opcode               : 0
Keywords             : -9223372036854775808
RecordId             : 1523036
ProviderName         : Microsoft-Windows-Sysmon
ProviderId           : 5770385f-c22a-43e0-bf4c-06f5698ffbd9
LogName              : Microsoft-Windows-Sysmon/Operational
ProcessId            : 2940
ThreadId             : 3748
MachineName          : DESKTOP-R4PEEIF
UserId               : S-1-5-18
TimeCreated          : 4/27/2022 7:08:56 PM
ActivityId           :
RelatedActivityId    :
ContainerLog         : c:\logs\dump\lsassdump.evtx
MatchedQueryIds      : {}
Bookmark             : System.Diagnostics.Eventing.Reader.EventBookmark
LevelDisplayName     : Information
OpcodeDisplayName    : Info
TaskDisplayName      : Process accessed (rule: ProcessAccess)
KeywordsDisplayNames : {}
Properties           : {System.Diagnostics.Eventing.Reader.EventProperty, System.Diagnostics.Eventing.Reader.EventProperty, System.Diagnostics.Eventing.Reader.EventProperty, System.Diagnostics.Eventing.Reader.EventProperty...}



PS C:\Logs\DLLHijack> Get-WinEvent -Path C:\Logs\Dump\* -FilterXPath "*[System[EventID=10] and EventData[Data[@Name='TargetImage']='C:\Windows\system32\lsass.exe']]" | Where-Object { $_.Properties[5].Value -notmatch 'svchost|MicrosoftEdgeUpdate.exe' }


   ProviderName: Microsoft-Windows-Sysmon

TimeCreated                      Id LevelDisplayName Message
-----------                      -- ---------------- -------
4/27/2022 7:08:56 PM             10 Information      Process accessed:...
4/27/2022 7:08:56 PM             10 Information      Process accessed:...
4/27/2022 7:08:56 PM             10 Information      Process accessed:...
4/27/2022 7:08:52 PM             10 Information      Process accessed:...
4/27/2022 7:08:47 PM             10 Information      Process accessed:...

```

### By examining the logs located in the "C:\Logs\Dump" directory, determine if an ill-intended login took place after the LSASS dump. Answer format: Yes or No

```powershell
PS C:\Logs\DLLHijack> $dump = Get-Date -Date "2022-04-28 02:08:47Z"
PS C:\Logs\DLLHijack> $files = (Get-ChildItem C:\Logs\Dump\*.evtx).FullName

PS C:\Logs\DLLHijack> Get-WinEvent -FilterHashtable @{Path=$files; Id=4624; StartTime=$dump} | Format-List *


Message              : An account was successfully logged on.

                       Subject:
                        Security ID:            S-1-5-18
                        Account Name:           DESKTOP-R4PEEIF$
                        Account Domain:         WORKGROUP
                        Logon ID:               0x3E7

                       Logon Information:
                        Logon Type:             5
                        Restricted Admin Mode:  -
                        Virtual Account:                No
                        Elevated Token:         Yes

                       Impersonation Level:             Impersonation

                       New Logon:
                        Security ID:            S-1-5-18
                        Account Name:           SYSTEM
                        Account Domain:         NT AUTHORITY
                        Logon ID:               0x3E7
                        Linked Logon ID:                0x0
                        Network Account Name:   -
                        Network Account Domain: -
                        Logon GUID:             {00000000-0000-0000-0000-000000000000}

                       Process Information:
                        Process ID:             0x290
                        Process Name:           C:\Windows\System32\services.exe

                       Network Information:
                        Workstation Name:       -
                        Source Network Address: -
                        Source Port:            -

                       Detailed Authentication Information:
                        Logon Process:          Advapi
                        Authentication Package: Negotiate
                        Transited Services:     -
                        Package Name (NTLM only):       -
                        Key Length:             0

                       This event is generated when a logon session is created. It is generated on the computer that was accessed.

                       The subject fields indicate the account on the local system which requested the logon. This is most commonly a service such as the Server service, or a local process such as Winlogon.exe or Services.exe.

                       The logon type field indicates the kind of logon that occurred. The most common types are 2 (interactive) and 3 (network).

                       The New Logon fields indicate the account for whom the new logon was created, i.e. the account that was logged on.

                       The network fields indicate where a remote logon request originated. Workstation name is not always available and may be left blank in some cases.

                       The impersonation level field indicates the extent to which a process in the logon session can impersonate.

                       The authentication information fields provide detailed information about this specific logon request.
                        - Logon GUID is a unique identifier that can be used to correlate this event with a KDC event.
                        - Transited services indicate which intermediate services have participated in this logon request.
                        - Package name indicates which sub-protocol was used among the NTLM protocols.
                        - Key length indicates the length of the generated session key. This will be 0 if no session key was requested.
Id                   : 4624
Version              : 2
Qualifiers           :
Level                : 0
Task                 : 12544
Opcode               : 0
Keywords             : -9214364837600034816
RecordId             : 4031
ProviderName         : Microsoft-Windows-Security-Auditing
ProviderId           : 54849625-5478-4994-a5ba-3e3b0328c30d
LogName              : Security
ProcessId            : 696
ThreadId             : 8328
MachineName          : DESKTOP-R4PEEIF
UserId               :
TimeCreated          : 4/27/2022 7:09:45 PM
ActivityId           : b64e9ff1-5a9e-0000-33a0-4eb69e5ad801
RelatedActivityId    :
ContainerLog         : c:\logs\dump\securitylogs.evtx
MatchedQueryIds      : {}
Bookmark             : System.Diagnostics.Eventing.Reader.EventBookmark
LevelDisplayName     : Information
OpcodeDisplayName    : Info
TaskDisplayName      : Logon
KeywordsDisplayNames : {Audit Success}
Properties           : {System.Diagnostics.Eventing.Reader.EventProperty, System.Diagnostics.Eventing.Reader.EventProperty, System.Diagnostics.Eventing.Reader.EventProperty, System.Diagnostics.Eventing.Reader.EventProperty...}

Message              : An account was successfully logged on.

                       Subject:
                        Security ID:            S-1-5-18
                        Account Name:           DESKTOP-R4PEEIF$
                        Account Domain:         WORKGROUP
                        Logon ID:               0x3E7

                       Logon Information:
                        Logon Type:             5
                        Restricted Admin Mode:  -
                        Virtual Account:                No
                        Elevated Token:         Yes

                       Impersonation Level:             Impersonation

                       New Logon:
                        Security ID:            S-1-5-18
                        Account Name:           SYSTEM
                        Account Domain:         NT AUTHORITY
                        Logon ID:               0x3E7
                        Linked Logon ID:                0x0
                        Network Account Name:   -
                        Network Account Domain: -
                        Logon GUID:             {00000000-0000-0000-0000-000000000000}

                       Process Information:
                        Process ID:             0x290
                        Process Name:           C:\Windows\System32\services.exe

                       Network Information:
                        Workstation Name:       -
                        Source Network Address: -
                        Source Port:            -

                       Detailed Authentication Information:
                        Logon Process:          Advapi
                        Authentication Package: Negotiate
                        Transited Services:     -
                        Package Name (NTLM only):       -
                        Key Length:             0

                       This event is generated when a logon session is created. It is generated on the computer that was accessed.

                       The subject fields indicate the account on the local system which requested the logon. This is most commonly a service such as the Server service, or a local process such as Winlogon.exe or Services.exe.

                       The logon type field indicates the kind of logon that occurred. The most common types are 2 (interactive) and 3 (network).

                       The New Logon fields indicate the account for whom the new logon was created, i.e. the account that was logged on.

                       The network fields indicate where a remote logon request originated. Workstation name is not always available and may be left blank in some cases.

                       The impersonation level field indicates the extent to which a process in the logon session can impersonate.

                       The authentication information fields provide detailed information about this specific logon request.
                        - Logon GUID is a unique identifier that can be used to correlate this event with a KDC event.
                        - Transited services indicate which intermediate services have participated in this logon request.
                        - Package name indicates which sub-protocol was used among the NTLM protocols.
                        - Key length indicates the length of the generated session key. This will be 0 if no session key was requested.
Id                   : 4624
Version              : 2
Qualifiers           :
Level                : 0
Task                 : 12544
Opcode               : 0
Keywords             : -9214364837600034816
RecordId             : 4028
ProviderName         : Microsoft-Windows-Security-Auditing
ProviderId           : 54849625-5478-4994-a5ba-3e3b0328c30d
LogName              : Security
ProcessId            : 696
ThreadId             : 8384
MachineName          : DESKTOP-R4PEEIF
UserId               :
TimeCreated          : 4/27/2022 7:09:44 PM
ActivityId           : b64e9ff1-5a9e-0000-33a0-4eb69e5ad801
RelatedActivityId    :
ContainerLog         : c:\logs\dump\securitylogs.evtx
MatchedQueryIds      : {}
Bookmark             : System.Diagnostics.Eventing.Reader.EventBookmark
LevelDisplayName     : Information
OpcodeDisplayName    : Info
TaskDisplayName      : Logon
KeywordsDisplayNames : {Audit Success}
Properties           : {System.Diagnostics.Eventing.Reader.EventProperty, System.Diagnostics.Eventing.Reader.EventProperty, System.Diagnostics.Eventing.Reader.EventProperty, System.Diagnostics.Eventing.Reader.EventProperty...}
```
No

### By examining the logs located in the "C:\Logs\StrangePPID" directory, determine a process that was used to temporarily execute code based on a strange parent-child relationship. Enter the process name as your answer. Answer format: _.exe
```powershell
Get-WinEvent -Path C:\Logs\StrangePPID\* -FilterXPath "*[System[EventID=1]]" |
  ForEach-Object {
    $x = [xml]$_.ToXml(); $d = @{}
    $x.Event.EventData.Data | ForEach-Object { $d[$_.Name] = $_.'#text' }
    [pscustomobject]@{
      Heure     = $_.TimeCreated
      Parent    = $d.ParentImage
      Enfant    = $d.Image
      CommandLine = $d.CommandLine
    }
  } | Format-Table -AutoSize
```

```powershell
PS C:\Logs\StrangePPID> Get-WinEvent -Path C:\Logs\StrangePPID\* -FilterXPath "*[System[EventID=1]]" |
>>   ForEach-Object {
>>     $x = [xml]$_.ToXml(); $d = @{}
>>     $x.Event.EventData.Data | ForEach-Object { $d[$_.Name] = $_.'#text' }
>>     [pscustomobject]@{
>>       Heure     = $_.TimeCreated
>>       Parent    = $d.ParentImage
>>       Enfant    = $d.Image
>>       CommandLine = $d.CommandLine
>>     }
>>   } | Format-Table -AutoSize

Heure                Parent                           Enfant                           CommandLine
-----                ------                           ------                           -----------
4/27/2022 7:18:06 PM C:\Windows\System32\cmd.exe      C:\Windows\System32\whoami.exe   whoami
4/27/2022 7:18:06 PM C:\Windows\System32\cmd.exe      C:\Windows\System32\conhost.exe  \??\C:\Windows\system32\conhost.exe 0xffffffff -ForceV1
4/27/2022 7:18:06 PM C:\Windows\System32\WerFault.exe C:\Windows\System32\cmd.exe      cmd.exe /c whoami
4/27/2022 7:17:25 PM C:\Windows\explorer.exe          C:\Windows\System32\WerFault.exe "C:\\Windows\\System32\\werfault.exe"
```
WerFault.exe