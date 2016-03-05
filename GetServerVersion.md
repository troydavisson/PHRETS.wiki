> *_Note_*: This page documents capabilities available in the older 1.x version.  Please see this repository's README file for the new 2.x version documentation.


### GetServerVersion
`GetServerVersion ( )`

Returns version of RETS server is advertising

###### Parameters
**None**

###### Return Value
**String**

Returns HTTP 'RETS-Version' header value


###### Usage Examples
```php
<?php
$rets_version = $rets->GetServerVersion();
echo "+ RETS version: {$rets_version}\n";
```
```
+ RETS version: RETS/1.5
```

###### Related To
[GetServerInformation](GetServerInformation), [GetServerSoftware](GetServerSoftware)
