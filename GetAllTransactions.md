> *_Note_*: This page documents capabilities available in the older 1.x version.  Please see this repository's README file for the new 2.x version documentation.


### GetAllTransactions
`GetAllTransactions ( )`

Returns the list of available RETS capabilities

###### Parameters
**None**

###### Return Value
**Array**

List of detected RETS capabilities from Login response

###### Usage Examples
```php
<?php
$capabilities = $rets->GetAllTransactions();
foreach ($capabilities as $service) {
        echo "+ Supports {$service}\n";
}
```
```
+ Supports Login
+ Supports Logout
+ Supports Search
+ Supports GetMetadata
+ Supports GetObject
```

###### Related To
[Connect](Connect)
