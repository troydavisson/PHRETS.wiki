> *_Note_*: This page documents capabilities available in the older 1.x version.  Please see this repository's README file for the new 2.x version documentation.


### NumRows
`NumRows ( [ string $pointer_id ] )`

Returns number of records included in response from previous [SearchQuery()](SearchQuery). Note the difference between [TotalRecordsFound()](TotalRecordsFound)

###### Parameters
`$pointer_id` - The returned value from [SearchQuery()](SearchQuery). If not given, defaults to last SearchQuery() pointer


###### Return Value
**Integer**

Represents number of records returned in the last SearchQuery() response.

##### Changelog
1.0rc2 - Made $pointer_id a parameter that can be passed

###### Usage Examples
```php
<?php
if ($rets->NumRows() > 1000) {
        echo "More than 1,000 rows returned in last response.\n";
}
```

###### Related To
[SearchQuery](SearchQuery), [IsMaxrowsReached](IsMaxrowsReached), [TotalRecordsFound](TotalRecordsFound)
