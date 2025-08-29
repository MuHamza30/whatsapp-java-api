
# Failed Flow

## Structure

`FailedFlow`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `SourceName` | `String` | Required | - | String getSourceName() | setSourceName(String sourceName) |
| `ErrorCode` | `String` | Required | - | String getErrorCode() | setErrorCode(String errorCode) |
| `ErrorMessage` | `String` | Required | - | String getErrorMessage() | setErrorMessage(String errorMessage) |

## Example (as JSON)

```json
{
  "source_name": "leadgen",
  "error_code": "4233041",
  "error_message": "Flows Migration Error: Flow name not found in source WABA."
}
```

