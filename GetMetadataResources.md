> *_Note_*: This page documents capabilities available in the older 1.x version.  Please see this repository's README file for the new 2.x version documentation.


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
