# Sysmon

## On Windows


https://docs.microsoft.com/en-us/sysinternals/downloads/sysmon

```shell
sysmon.exe -c sysmonconfig-export.xml
```


sysmonconfig-export.xml
```
	<RuleGroup name="" groupRelation="or">
		<ImageLoad onmatch="exclude">
			<!--NOTE: Using "include" with no rules means nothing in this section will be logged-->
		</ImageLoad>
	</RuleGroup>
```

Pour voir ces événements, naviguez vers l'Observateur d'événements et accédez à « Applications and Services » -> « Microsoft » -> « Windows » -> « Sysmon ». 