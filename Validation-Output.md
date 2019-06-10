## Responses

After data is posted to the `validate` endpoint, one will expect a JSON response.

### HTTP Code: 200 - OK

#### Description

The response will be a JSON object with the following items:
  - `tables` - a list of `table` JSON objects
  - `valid` - boolean to indicates whether the data is valid or not

#### Definitions
  - `table` - a JSON object with the following items:
    - `headers` - empty `[]`, as this is irrelevant
    - `whole_table_errors` - This is empty `[]`, as this is irrelevant for now
    - `rows` - a list of `row` JSON objects
    - `valid_row_count` - an integer indicates the number of valid rows in the data
    - `invalid_row_count` - an integer indicates the number of invalid rows in the data


  - `row` -  a JSON object that indicates the errors each row has:
    - `row_number` - a number to indicate the row.  Since data will be coming in as an array, each object in the array will be considered as a row.  Please note that `row_number` starts at **0**.
    - `errors` - a list of `error` JSON objects for this row
    - `data` - a dictionary of key (field name) / value (data for that field) pairs


  - `error` - a JSON object that indicates the details of an error
    - `severity` - severity of this error, right now `Error` or `Warning`
    - `code` - error code.  See [Error Codes](#error-codes) for details
    - `message` - error message that describe what the error is
    - `fields` - a list of all the field names that are associated with this error.  It is like an error path to indicate which piece of data triggered an error.

#### Example Value

```json
placeholder
```

#### Error Codes

Error codes are based on the recommended Python JSON Schema Validator: https://github.com/Julian/jsonschema.

##### JSON Schema Validator

JSON Schema validator comes with its own set of error codes. The error code is the "validator" being used by the recommended [Python JSONSchema Validation](https://github.com/Julian/jsonschema) running the data against the [specified schema in this project](https://github.com/18F/usdot-jpo-ode-workzone-data-exchange/blob/master/schema.json). The [validation keywords](https://json-schema.org/draft-07/json-schema-validation.html#rfc.section.6) will be used as the error code.


### HTTP Code: 400 - Bad Request

#### Description

The response will be a JSON object to indicate the error.


#### Example Value

i.e. This is to indicate incorrect JSON format when media type is JSON.

```json
{
    "detail": "JSON parse error - Expecting value: line 1 column 1 (char 0)"
}
```