
# Validation Error 1

## Structure

`ValidationError1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Error` | `String` | Required | - | String getError() | setError(String error) |
| `ErrorType` | `String` | Required | - | String getErrorType() | setErrorType(String errorType) |
| `Message` | `String` | Required | - | String getMessage() | setMessage(String message) |
| `LineStart` | `int` | Required | - | int getLineStart() | setLineStart(int lineStart) |
| `LineEnd` | `int` | Required | - | int getLineEnd() | setLineEnd(int lineEnd) |
| `ColumnStart` | `int` | Required | - | int getColumnStart() | setColumnStart(int columnStart) |
| `ColumnEnd` | `int` | Required | - | int getColumnEnd() | setColumnEnd(int columnEnd) |

## Example (as JSON)

```json
{
  "error": "INVALID_PROPERTY",
  "error_type": "JSON_SCHEMA_ERROR",
  "message": "The property \"initial-text\" cannot be specified at \"$root/screens/0/layout/children/2/children/0\".",
  "line_start": 46,
  "line_end": 46,
  "column_start": 17,
  "column_end": 30
}
```

