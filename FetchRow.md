> *_Note_*: This page documents capabilities available in the older 1.x version.  Please see this repository's README file for the new 2.x version documentation.

### FetchRow
`FetchRow ( string $pointer_id )`

Returns a row from the referenced [SearchQuery()](SearchQuery)

###### Parameters
`$pointer_id` - The returned value from [SearchQuery()](SearchQuery)

###### Return Value
**Array**

Returns an array representing one record from the referenced SearchQuery(). Array keys are field names. Array values are field values. Returns FALSE if no more rows to return

###### Usage Examples
See [SearchQuery()](SearchQuery) examples

###### Related To
[SearchQuery](SearchQuery), [FreeResult](FreeResult)
