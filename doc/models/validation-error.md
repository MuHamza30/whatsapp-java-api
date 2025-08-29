
# Validation Error

## Structure

`ValidationError`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Error` | `String` | Optional | - | String getError() | setError(String error) |
| `ErrorType` | `String` | Optional | - | String getErrorType() | setErrorType(String errorType) |
| `Message` | `String` | Optional | - | String getMessage() | setMessage(String message) |
| `LineStart` | `Integer` | Optional | - | Integer getLineStart() | setLineStart(Integer lineStart) |
| `LineEnd` | `Integer` | Optional | - | Integer getLineEnd() | setLineEnd(Integer lineEnd) |
| `ColumnStart` | `Integer` | Optional | - | Integer getColumnStart() | setColumnStart(Integer columnStart) |
| `ColumnEnd` | `Integer` | Optional | - | Integer getColumnEnd() | setColumnEnd(Integer columnEnd) |

## Example (as JSON)

```json
{
  "error": "error2",
  "error_type": "error_type6",
  "message": "message8",
  "line_start": 62,
  "line_end": 94
}
```

