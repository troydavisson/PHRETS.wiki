> *_Note_*: This page documents capabilities available in the older 1.x version.  Please see this repository's README file for the new 2.x version documentation.


### FreeResult
`FreeResult ( string $pointer_id )`

Removes the referenced [SearchQuery()](SearchQuery)'s recordset from memory

###### Parameters
`$pointer_id` - The returned value from [SearchQuery()](SearchQuery)

###### Return Value
**Boolean**

Returns TRUE if valid pointer is provided. Returns FALSE otherwise

###### Usage Examples
See [SearchQuery()](SearchQuery) examples

###### Related To
[SearchQuery](SearchQuery), [FetchRow](FetchRow)
