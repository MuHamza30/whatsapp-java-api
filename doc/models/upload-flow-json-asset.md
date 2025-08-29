
# Upload Flow JSON Asset

## Structure

`UploadFlowJSONAsset`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Success` | `boolean` | Required | - | boolean getSuccess() | setSuccess(boolean success) |
| `ValidationErrors` | [`List<ValidationError1>`](../../doc/models/validation-error-1.md) | Required | - | List<ValidationError1> getValidationErrors() | setValidationErrors(List<ValidationError1> validationErrors) |

## Example (as JSON)

```json
{
  "success": true,
  "validation_errors": [
    {
      "error": "INVALID_PROPERTY",
      "error_type": "JSON_SCHEMA_ERROR",
      "message": "The property \"initial-text\" cannot be specified at \"$root/screens/0/layout/children/2/children/0\".",
      "line_start": 46,
      "line_end": 46,
      "column_start": 17,
      "column_end": 30
    }
  ]
}
```

