### GetMetadataResources
`GetMetadataResources ( )`

Gets information about the available RETS Resources

###### Parameters
**None**

###### Return Value
**Array**

Each array item represents a single Resource. Returns `FALSE` if request for information failed.

###### Usage Examples
```php
<?php
$resources = $rets->GetMetadataResources();
foreach ($resources as $resource) {
        echo "+ Resource {$resource['ResourceID']} described as " . $resource['Description'] . "\n";
}
```
```
+ Resource Property described as "Property Database"
+ Resource Agent described as "Agent Database"
```

###### Related To
[GetMetadataTypes](GetMetadataTypes), [GetMetadataClasses](GetMetadataClasses), [GetMetadataTable](GetMetadataTable)
