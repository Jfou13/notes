# ldapsearch

```shell
ldapsearch -x -H ldap://10.129.234.71 -s base -b "" namingContexts defaultNamingContext
ldapsearch -x -H ldap://10.129.234.71 -b "DC=baby,DC=vl" '(&(objectClass=user)(!(objectClass=computer)))' sAMAccountName | grep sAMAccountName:
```