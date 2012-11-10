### GetServerSoftware
`GetServerSoftware ( )`

Returns back the 'Server' HTTP header

###### Parameters
**None**

###### Return Value
**String**

Returns HTTP 'Server' header value


###### Usage Examples
```php
<?php
$server_software = $rets->GetServerSoftware();
echo "+ Server Technology: {$server_software}\n";
```
```
+ Server Technology: Apache-Coyote/1.1
```

###### Related To
[GetServerInformation](GetServerInformation), [GetServerVersion](GetServerVersion)
