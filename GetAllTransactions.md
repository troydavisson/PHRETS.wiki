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
