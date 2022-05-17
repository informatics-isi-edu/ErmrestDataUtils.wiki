The following is a sample table, with bare minimum requirement for schema JSON file.

```json
{
    "schema_name": "SCHEMA_NAME",
    "tables": {
         "TABLE_NAME": {
             "kind": "table",
             "table_name": "TABLE_NAME",
             "schema_name": "SCHEMA_NAME",
             "keys": [
                 {"unique_columns": ["ID_COLUMN"]}
             ],
             "foreign_keys": [],
             "column_definitions": [
                 {
                     "name": "ID_COLUMN",
                     "type": {
                         "typename": "TYPE"
                    }
                 }
             ]
         }      
    }
}
```
> `table_name` is the only extra required property for creating schemas using this tool. All the other properties are exactly the same as what ERMrest expects/requires. 

For more information about what these properties mean, please refer to [this document](https://github.com/informatics-isi-edu/ermrestjs/wiki/ERMrest-101).