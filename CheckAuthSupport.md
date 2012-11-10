### CheckAuthSupport
`CheckAuthSupport ( string $auth_type )`

Tries to determine if the requested authentication type is supported. Not very reliable

###### Parameters
`$auth_type` - Authentication type. Supported types are basic and digest


###### Return Value
**Boolean**

Returns TRUE if requested type is supported. Returns FALSE otherwise

###### Usage Examples
```php
<?php
if ($rets->CheckAuthSupport("digest")) {
        echo "Digest is supported";
}
```

###### Related To
[Connect](Connect)
