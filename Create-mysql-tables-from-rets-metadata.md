##### Purpose

To take the field formats advertised by a RETS server and create a MySQL table according to those definitions.


##### Example

```php
<?php
// gets resource information.  need this for the KeyField
$rets_resource_info = $rets->GetMetadataInfo();

$resource = "Property";
$class = "RES";
// or set through a loop

// pull field format information for this class
$rets_metadata = $rets->GetMetadata($resource, $class);

$table_name = "rets_".strtolower($resource)."_".strtolower($class);
// i.e. rets_property_res

$sql = create_table_sql_from_metadata($table_name, $rets_metadata, $rets_resource_info[$resource]['KeyField']);
mysql_query($sql);
```

###### The Code

```php
<?php
function create_table_sql_from_metadata($table_name, $rets_metadata, $key_field, $field_prefix = "") {

        $sql_query = "CREATE TABLE {$table_name} (\n";

        foreach ($rets_metadata as $field) {

                $field['SystemName'] = "`{$field_prefix}{$field['SystemName']}`";

                $cleaned_comment = addslashes($field['LongName']);

                $sql_make = "{$field['SystemName']} ";

                if ($field['Interpretation'] == "LookupMulti") {
                        $sql_make .= "TEXT";
                }
                elseif ($field['Interpretation'] == "Lookup") {
                        $sql_make .= "VARCHAR(50)";
                }
                elseif ($field['DataType'] == "Int" || $field['DataType'] == "Small" || $field['DataType'] == "Tiny") {
                        $sql_make .= "INT({$field['MaximumLength']})";
                }
                elseif ($field['DataType'] == "Long") {
                        $sql_make .= "BIGINT({$field['MaximumLength']})";
                }
                elseif ($field['DataType'] == "DateTime") {
                        $sql_make .= "DATETIME default '0000-00-00 00:00:00' not null";
                }
                elseif ($field['DataType'] == "Character" && $field['MaximumLength'] <= 255) {
                        $sql_make .= "VARCHAR({$field['MaximumLength']})";
                }
                elseif ($field['DataType'] == "Character" && $field['MaximumLength'] > 255) {
                        $sql_make .= "TEXT";
                }
                elseif ($field['DataType'] == "Decimal") {
                        $pre_point = ($field['MaximumLength'] - $field['Precision']);
                        $post_point = !empty($field['Precision']) ? $field['Precision'] : 0;
                        $sql_make .= "DECIMAL({$field['MaximumLength']},{$post_point})";
                }
                elseif ($field['DataType'] == "Boolean") {
                        $sql_make .= "CHAR(1)";
                }
                elseif ($field['DataType'] == "Date") {
                        $sql_make .= "DATE default '0000-00-00' not null";
                }
                elseif ($field['DataType'] == "Time") {
                        $sql_make .= "TIME default '00:00:00' not null";
                }
                else {
                        $sql_make .= "VARCHAR(255)";
                }

                $sql_make .= " COMMENT '{$cleaned_comment}'";
                $sql_make .= ",\n";

                $sql_query .= $sql_make;
        }

        $sql_query .= "PRIMARY KEY(`{$field_prefix}{$key_field}`) )";

        return $sql_query;

}
```


##### Other Notes
* The above code uses MySQL's COMMENT feature. This allows you to have a short description that goes along with each field which in this case gets filled in with the most user-friendly (usually) description of the field available from the RETS server. This is very handy when viewed through applications such as phpMyAdmin which will include the field name and the value of COMMENT when viewing a table to make referencing field values easier. To access those COMMENT values directly in SQL, use "SHOW FULL FIELDS FROM $table_name"