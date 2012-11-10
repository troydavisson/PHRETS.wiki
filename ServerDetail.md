### ServerDetail
`ServerDetail ( string $name )`

Returns value advertised by server's login response

###### Parameters
`$name` - Name of value you'd like back

###### Return Value
**String**

Returns the requested value from the server's login response


###### Usage Examples
```php
<?php
echo "+ Member: ". $rets->ServerDetail("MemberName") ."\n";
echo "+ Timeout: ". $rets->ServerDetail("TimeoutSeconds") ."\n";
echo "+ MetadataVersion: ". $rets->ServerDetail("MetadataVersion") ."\n";
```
```
+ Member: Joe Schmoe
+ Timeout: 1800
+ MetadataVersion: 1.00.00001
```

###### Related To
[GetServerInformation](GetServerInformation), [GetServerSoftware](GetServerSoftware), [GetServerVersion](GetServerVersion)
